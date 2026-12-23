# Coordinator rebuild steps 2 & 3: a real Kill switch, and findings traced to their source line

**Date:** 2026-12-23
**Project:** Frugal
**Type:** Backend engineering — runner/API change
**Status:** Completed (steps 2 and 3 of the 3-step plan; see
`FRUGAL-2026-12-23-coordinator-step1-real-stdout-streaming.md` for step 1
and the original gap assessment against the user's design doc)

## Step 2 — a working Kill Switch

### Problem
The Coordinator UI's Kill switch button (added when adopting the
mockup's layout) was disabled with a tooltip explaining pass
cancellation wasn't wired: `api/cli_bridge.py::run_cli` ran `frugal
probe once` via a blocking `subprocess.run`, with no way for the API
server to reach into and stop it, and no tracking of any Docker
containers the pass might spawn.

### Changes
- `api/cli_bridge.py`: new `run_cli_killable()` launches the CLI via
  `Popen(start_new_session=True)` instead of `subprocess.run`, so the
  whole process group (not just the top PID) can be killed cleanly.
  Tracks the one in-flight pass in a single module-level slot — Frugal
  only ever runs one pass at a time by design (the UI disables "Run
  pass" while one is active), so no run_id disambiguation is needed.
  `kill_active_pass()` sends SIGTERM, escalates to SIGKILL after a
  3-second grace period, and — separately and unconditionally —
  `docker rm -f`s every container matching the `frugal-sbx-*` name
  prefix `sandbox/runner.py` already gives every sandbox container.
  This second step matters: killing the CLI's local process tree does
  **not** stop a container already handed off to the Docker daemon,
  since `docker run` without `-d` is just a client process attached to
  a server-side container — the container has to be told to stop
  directly. A new `CliKilled` exception lets the route report a clean
  "stopped" outcome instead of a confusing nonzero-exit error.
- `api/scout.py`: `POST /scout/probe/once` now uses
  `run_cli_killable`; new `POST /scout/probe/kill` stops the active
  pass (a harmless no-op container sweep if nothing is running).
- `web/src/components/RunBar.tsx`: Kill switch is now enabled while a
  pass is in flight and calls the new endpoint.
- `web/src/views/CockpitView.tsx`: a killed outcome is surfaced as
  "Pass stopped via kill switch." rather than treated as an error.

### Verification
- Isolated unit-level test: `run_cli_killable` launched against a
  deliberately long-running shell command (`sleep 10`), killed after
  1.5s via `kill_active_pass()` from a second thread — confirmed
  `CliKilled` fired and the process was actually terminated, not just
  marked as such.
- Real browser test: triggered a pass through the UI and clicked Kill
  switch; Pass history recorded "Pass stopped via kill switch." for the
  run that was genuinely in flight when the click landed.
- Full test suite (98 tests) unaffected — these are new code paths
  (`run_cli_killable`, `kill_active_pass`), not changes to the existing
  `run_cli`/executor signatures.

## Step 3 — `raw_ref`: findings traced to their exact source line

### Problem
`fact_discovered` events (added in Phase 5 step 3) told the operator
*that* a finding, friction signal, or surface was discovered, and by
which tool, but never pointed at the actual raw tool output it came
from — an operator had to trust the summary text rather than being
able to verify it against the tool's own words.

### Changes
- `prober/adversarial_runner.py::_parse_alert_lines` now records each
  finding's 1-based line position within the tool's own stdout — the
  same order step 1's `on_line` streaming already wrote those lines to
  `tool_events.jsonl`, so the position lines up exactly.
- `_run_single` builds `raw_ref` as
  `tool_events.jsonl#run=<run_id>&tool=<tool_id>&line=<n>` on each
  finding's `fact_discovered` event. `run_id` threads through
  `execute_arsenal_item` → `run_probe_pass` → `cmd_probe_once` the same
  way `on_line` was threaded in step 1 (closure capture inside
  `_run_single`, no extra plumbing needed there).
- Friction and surface facts (not derived from a parsed line) and
  probe-type facts (structured JSON events, not stdout-parsed)
  correctly carry no `raw_ref` rather than a fabricated one — only
  findings with a real matching source line get one.
- `web/src/views/EvidenceView.tsx`: the "Live facts" panel now shows
  `@line N` next to each finding, with the full `raw_ref` string in a
  hover title, so a live finding is traceable rather than an opaque
  claim.

### Scope note — the normalizer-adapter half of this step
The original design doc also asked for a formal
`manifest.yaml` + `parse_line(raw_line) -> dict | None` adapter
pattern per tool, framed as the seam for adding a new tool cleanly.
Checked this against the real code: `arsenal/registry.py` already
provides typed profiles/probes/chains, `tools/registry.py` already
resolves a tool's executable, and every tool wrapper already follows
one shared convention (print `ALERT: [rule] message` to stdout; a
single tool-agnostic `_parse_alert_lines` greps for it) — functionally
the same seam the proposal describes, just not expressed as a
`parse_line()` function per tool. Left as-is rather than restructured
to match different nomenclature with no functional gap behind it;
flagged here rather than silently dropped, matching the project's
practice of not reporting partial scope as if it were complete.

### Verification
- Direct CLI test: ran `frugal probe once --item
  web-recon-to-header-audit` against the real `hbca.tech` target and
  confirmed by hand that a "Missing HSTS header" finding's `raw_ref`
  pointed at line 3 of that tool's recorded `tool_stdout` events — and
  that line 3 was, in fact, the exact `ALERT: [missing_hsts] ...` line
  the finding was parsed from.
- Full test suite (98 tests) — no regressions.

## References
- `FRUGAL-2026-12-23-coordinator-step1-real-stdout-streaming.md` (step 1
  and the original gap assessment against the user's design doc)
- `Project_Memory/FRUGAL/MAIN.md`

---

**Completed By:** Claude (session with tinomupezeni)
**Duration:** Continuation of the same session as step 1.
