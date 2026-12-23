# Coordinator rebuild step 1: real streamed tool stdout (unified event envelope, part 1)

**Date:** 2026-12-23
**Project:** Frugal
**Type:** Backend engineering — runner/sandbox change
**Status:** Completed (step 1 of a 3-step plan)

## Context / Trigger
User pasted a design document proposing a hardened, typed "Tool Coordinator"
execution engine: a 5-stage lifecycle (preflight scope/circuit-breaker gate,
typed command spec, hardened container exec, dual-stream output capture,
teardown with breaker feedback), a unified JSONL event schema
(`tool_lifecycle` / `tool_stdout` / `fact_discovered` / `circuit_breaker`),
and per-tool normalizer adapters. Then explicitly asked to "go thru all the
steps starting with step 1."

Before building, I read the real code against the proposal (`scope.py`,
`sandbox/runner.py`, `orchestrator/probe_loop.py`, `prober/adversarial_runner.py`,
`arsenal/registry.py`) and found most of the hardening and gating already
real: fail-closed scope checks before any container network access, a
CLOSED/OPEN/cooldown circuit breaker, and `docker run` flags matching the
proposal almost exactly (`--rm --cap-drop=ALL --read-only --pids-limit
--cpus --memory --tmpfs --network=none` unless scope-approved). The
genuinely missing piece — and the one chosen as step 1 — was that nothing
actually streamed: `sandbox/runner.py` used a blocking
`subprocess.run(..., capture_output=True)`, so a tool's real output was
invisible until the whole container exited; the "Live Terminal" only ever
showed synthetic status strings (`"▶ Firing ..."`, `"✓ ... done"`), never
the tool's own stdout.

## Scope
Make tool output genuinely live, end to end, without changing any of the
hardening already in place.

## Decisions & Findings
- **Two layers needed streaming, not one.** Frugal's arsenal tools are run
  as a two-hop process chain: `adversarial_runner.py` spawns a Python
  wrapper script (e.g. `tools/nuclei/scan.py`) as its own OS subprocess,
  and that wrapper script in turn calls `sandbox.runner.run_docker_tool`
  to invoke the actual scanner inside Docker. Streaming only the outer hop
  would still leave scan.py silent until its own inner `docker run` call
  returned (for nuclei, that's its entire scan duration). Both hops needed
  a line-by-line tailing path.
- `run_docker_tool`/`run_python_in_sandbox` gained an optional `on_line`
  callback, implemented with `Popen` + one daemon thread per stream
  (stdout/stderr) rather than `subprocess.run`. When `on_line` is omitted,
  the original blocking code path runs unchanged — every existing caller
  (including the 4 existing docker-backed tool wrappers' own call sites
  before this change) is unaffected unless it opts in.
- `adversarial_runner.py` got an equivalent `_run_subprocess_streaming`
  helper for the outer hop, raising the same `subprocess.TimeoutExpired`
  shape `subprocess.run` does so no caller logic needed to change.
- `on_line` is plumbed the same way `on_event`/`on_step`/`on_telemetry`
  already were: `execute_arsenal_item` -> `_run_single` -> the executor ->
  the sandbox layer, and `run_probe_pass` -> `execute_arsenal_item`. All
  existing test fakes for these executors already accept `**kwargs`, so
  the new parameter didn't need any test changes.
- The 4 docker-backed tool wrappers (nuclei, gitleaks, semgrep, trivy) now
  forward the container's raw lines to their own stdout/stderr immediately
  via `on_line=lambda stream, line: print(...)`, instead of only printing
  a summary after `run_docker_tool` returns. Existing `_parse_alert_lines`
  parsing (which just filters for `"ALERT:"` and ignores everything else)
  is unaffected by the extra raw lines now present in-stream.
- New `tool_stdout` event kind (distinct from the existing synthetic `log`
  kind) carries these raw lines, tagged by `tool_id`, into
  `tool_events.jsonl` and over the same WebSocket channel already tailing
  that file — no new delivery mechanism needed, matching the pattern
  established in Phase 5 steps 2–3.

## Changes Made
- `sandbox/runner.py` — `on_line` param + `_run_streaming` helper on
  `run_docker_tool`; threaded through `run_python_in_sandbox`.
- `prober/adversarial_runner.py` — `_run_subprocess_streaming` helper;
  `on_line` threaded through `execute_arsenal_item`, `_run_single`,
  `_default_profile_executor`, `_default_probe_executor`.
- `orchestrator/probe_loop.py` — `on_line` threaded through
  `run_probe_pass`.
- `cli/commands_probe.py` — `_make_tool_event_emitters` now returns a
  third `on_line` callback appending `{"kind": "tool_stdout", "tool_id":
  ..., "text": ...}`; wired into `cmd_probe_once`.
- `tools/{nuclei,gitleaks,semgrep,trivy}/scan.py` — forward their inner
  `run_docker_tool` call's output live via `on_line`.
- `web/src/lib/types.ts` — `ToolEvent.kind` gains `"tool_stdout"`.
- `web/src/components/ToolTerminal.tsx` — Live Terminal now renders real
  per-tool stdout/stderr lines tagged `[tool_id]`, interleaved with the
  existing narrative lines; the per-tool filter also matches `tool_id`.

## Verification
- Direct sanity check: `run_docker_tool` against a disposable `alpine`
  container confirmed lines arrive incrementally (not all at once) via
  `on_line`.
- `uv run frugal probe once --item web-recon-to-header-audit --json`
  against the real `hbca.tech` target produced genuine `tool_stdout`
  records in `tool_events.jsonl` — `web-headers-tls`'s own banner and
  `ALERT: [missing_hsts] ...` line — not just the synthetic status
  markers.
- Full test suite: `uv run pytest tests/` — **98 passed**, no regressions
  (all existing executor test fakes already accepted `**kwargs`, so the
  new `on_line` parameter required no test changes).
- Headless-Chromium (Playwright, installed and removed per the session's
  established pattern): triggered a real pass through the browser and
  confirmed the Live Terminal rendered real tool stdout
  (`[web-headers-tls] Frugal Web Headers & TLS Auditor ...`,
  `[web-headers-tls] ALERT: [missing_hsts] ...`) live during the pass,
  with zero console errors.

## Follow-ups / Deferred (steps 2 and 3 of the plan)
- **Step 2 — per-task container identity + a working Kill Switch.**
  Containers aren't tracked individually by task_id for independent
  kill/pause today (only a random name suffix used for cleanup-on-timeout).
  This is also the prerequisite for making the Coordinator's currently
  disabled Kill switch button functional.
- **Step 3 — `raw_ref` + normalizer adapter seam.** `fact_discovered`
  events don't yet carry a pointer back to the exact source line/file
  they were derived from; and while arsenal items are already typed
  (`arsenal/registry.py`), there's no explicit one-manifest-plus-one-
  normalizer-function seam for adding a new tool the way the design
  doc describes.

## References
- `FRUGAL-2026-12-23-phase5-step2-live-tool-telemetry.md` (established the
  `tool_events.jsonl` / WebSocket delivery mechanism this step reuses)
- `FRUGAL-2026-12-23-phase5-step3-live-evidence-facts.md` (established
  `fact_discovered` events, also riding the same channel)
- `Project_Memory/FRUGAL/MAIN.md`

---

**Completed By:** Claude (session with tinomupezeni)
**Duration:** Continuation of the same session as the Phase 5 steps.
