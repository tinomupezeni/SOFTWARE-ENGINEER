# FRUGAL — Memory Index

**Last updated:** 2026-12-26
**Project repo:** `/home/shadowe/Projects/Frugal`
**One-line what-it-is:** AI-driven cybersecurity defense system with recursive, tool-level self-improvement under strict separation of duties (Prober -> IGM -> IEM -> Human Approval -> Deploy Actor).

## v2 direction (accepted 2026-12-23, Phase 1 backend scaffolded)
Product is pivoting from the TUI to a **local-first web UI** (FastAPI
backend + React/TS frontend), split into two named modes:
- **Scout** — offensive probing, evidence graph, verified incident
  reporting. Wraps existing `prober/`, `arsenal/`, `reporter/`.
- **Forge** — sandboxed self-improvement (the IGM/IEM/deploy pipeline).
  Wraps existing `igm/`, `iem/`, `deploy_actor/`.
The backend API is the sole trust boundary (scope enforcement, `live.py`
writes, human-approval records) — neither the UI nor an AI agent can
bypass it. Existing CLI/TUI stays in place until the web UI reaches
parity; this is a phased addition, not a rewrite. Full rationale and
roadmap: `SOFTWARE-ENGINEER/reports/FRUGAL-2026-12-23-v2-scout-forge-web-ui-pivot.md`.

**Phase 1 backend (committed `d08fd64` on `main`):** new `api/` package —
`api/main.py` (FastAPI app, binds localhost, no auth yet — single-operator
trust model same as the CLI), `api/scout.py` (target/arsenal/scan/verify/
incidents/report/probe routes), `api/forge.py` (upgrades/approve/deploy/
rollback routes), `api/events.py` (WebSocket tailing `incidents.jsonl`),
`api/cli_bridge.py` (runs the installed `frugal` console script as a
subprocess per request and parses its `--json` output). Live-verified
against real `hbca.tech` scope/incidents/arsenal/upgrades data via
`uvicorn api.main:app`.
- **Known gotcha:** the bridge must invoke the installed `frugal` console
  script, not `python -m cli.main` — the latter produces silent empty
  stdout (a `sys.modules` double-import conflict between `cli/__init__.py`
  importing `.main` and running it as `__main__`). Documented in
  `api/cli_bridge.py`; not yet filed as a separate bug-log entry since it
  was caught and fixed before ever landing on `main`.
- Added `fastapi`/`uvicorn` as an optional `api` extra in `pyproject.toml`
  via `uv add --optional api`; `uv.lock` now tracked.
**Phase 1 gaps closed (committed `6833eeb` on `main`, 2026-12-23):**
- `api/auth.py` — single-operator API key (generated at
  `FRUGAL_CONFIG_DIR/api_token`, 0600; override via `FRUGAL_API_TOKEN`),
  required via `X-Frugal-Api-Key` on every `/api/*` route except
  `/api/health`. Wired as a router-level dependency in `api/main.py`,
  which also covers the WebSocket route.
- CORS restricted to `http://localhost*` / `http://127.0.0.1*` origins via
  `allow_origin_regex` — verified a non-localhost `Origin` preflight gets
  no `Access-Control-Allow-Origin` back.
- `api/forge.py` `/upgrades/eval` was calling `upgrades --eval ""`, which
  only worked because `cmd_upgrades` treats `""` as falsy the same as
  `None` — fixed to call `igm eval` instead (the subcommand that actually
  implements "default to oldest open request"); verified live against a
  real open `UPGRADE_REQUEST`.
- `api/scout.py` `probe once` outcomes now persist to a durable
  `reports/probe_runs.jsonl` (`adversarial_runner`'s own per-run
  `events.jsonl` lives in a temp dir and is discarded when the sandbox
  exits) with a `GET /probe/runs` history endpoint; `api/events.py`'s
  WebSocket now tails both `incidents.jsonl` and `probe_runs.jsonl`.
- Requires `uvicorn[standard]` + `websockets` (added to the `api` extra)
  for the WS route to work at all — bare `uvicorn` has no WS
  implementation installed by default.
- Still open (deferred to Phase 2+, not blocking): no per-user accounts
  (by design — single-operator tool), no rate limiting on the API itself,
  `probe_runs.jsonl` has no rotation/retention policy yet.

**Phase 2: Scout web UI scaffolded (committed `92d883c` on `main`,
2026-12-23).** New `web/` — Vite + React + TypeScript + Tailwind v4 —
with the 4 views from the product doc: Scope & target, Live cockpit,
Evidence, Incidents (with a raw-evidence slide-in drawer). All wired to
the live Phase 1 API; incidents and probe runs stream over `/api/events`
without polling.
- **Design direction** (consulted `Principal_Engineer/engineering-guides/
  12. HCI.md` section 18 dashboard IA + the `frontend-design` skill):
  dark operator-console aesthetic, not a SaaS-card kit — near-black
  blue-leaning surfaces (`#0a0d12`), hairline borders instead of card
  shadows, Space Grotesk (display) / IBM Plex Sans (UI) / IBM Plex Mono
  (all data/IDs/evidence — a deliberate legibility-as-semantics rule).
  Three status colors, each reserved for exactly one meaning rather than
  one decorative accent (the brief's own named cliché to avoid): amber
  `#e8a33d` = active/running, teal `#4fb0a8` = verified, red `#e2574c` =
  circuit-open/critical. The one deliberate motion moment is an SVG sweep
  arc (`SweepIndicator`) that only animates while a probe pass is
  actually in flight — motion as ground truth, not decoration.
- **Known gotcha, fixed before landing:** browsers cannot set a custom
  header on a WebSocket handshake, so the `X-Frugal-Api-Key` convention
  used everywhere else doesn't work for `/api/events` — it now takes the
  key as a `?key=` query param instead, checked inline in
  `api/events.py` rather than via the shared header dependency.
- **Verification:** no Chrome extension was connected in this session, so
  visual review used a one-off headless-Chromium (Playwright) screenshot
  pass against the real running API/dev-server (real `hbca.tech`
  scope/incidents/arsenal data) — Playwright was removed again afterward,
  not kept as a project dependency. That pass caught and fixed two real
  bugs: `Button` labels wrapping to two lines (missing
  `whitespace-nowrap`), and the event-stream status pill reading as a red
  "reconnecting" error on first paint before the WebSocket had ever
  connected (now a neutral "connecting" state, tracked via an
  `everConnected` ref in `useEvents`).
- Not yet done: no router (4 tabs via local state, not routes — fine at
  this scale); no auth-key persistence UX beyond localStorage; `probe
  once`'s target field doesn't yet validate against the scope allowlist
  client-side (the backend already fails closed regardless).

**Phase 3: Evidence Graph + verified-only reporting (committed `6fefac5`
on `main`, 2026-12-23).**
- `GET /api/scout/evidence/graph` — built from real data, not a mock:
  nodes are arsenal tools, edges are the actual chain steps already
  defined in `arsenal/*/chains/*.json` (e.g. `web-recon-to-header-audit`:
  `http_endpoint_enum` discovers surfaces that feed `web-baseline-
  headers`), each node annotated with how many incidents that `tool_id`
  has actually produced in the ledger and at what severity. Tools with
  findings but no defined chain show up under a separate "unchained"
  list rather than being dropped.
- **Real bug found and fixed:** `verify` and `igm eval` encode their
  *result* (still-open, rejected) in the process exit code — which the
  Phase 1 `run_cli` bridge treated as a call failure (422) for any
  non-"all clear" outcome, i.e. the common case. Added a
  `tolerate_nonzero` flag to `cli_bridge.run_cli`, applied to
  `/scout/verify(/{id})` and `/forge/upgrades/eval`. This had been latent
  since Phase 1 (only ever tested with an approved-verdict happy path).
- Incidents view: "Verify all open" bulk action with a FIXED/STILL
  OPEN/REGRESSED summary, per-incident "Verify now" in the drawer, and a
  verified-at column/badge driven by the ledger's own
  `last_verified_at` field (not a cosmetic label).
- **Second real bug found and fixed:** `useEvents` opened the WebSocket
  on mount, before the key gate — logging a 403 and wasting ~3s before
  the first real retry picked up the entered key. Now takes an `enabled`
  param gated on the key gate being satisfied.
- Verification: same headless-Chromium (Playwright) approach as Phase
  2 — installed, used to screenshot the graph panel and a live "Verify
  all open" run against the real `hbca.tech` ledger (confirmed
  `last_seen`/verified state actually changed), then removed again, not
  kept as a dependency.
- Not yet done: the graph is tool-level topology + aggregate counts, not
  a per-run trace (which specific probe pass's surfaces fed which
  specific finding) — that would need instrumenting
  `prober/adversarial_runner.py`'s chain-step loop itself, deferred as
  riskier core-runner surgery not justified yet.

**Phase 4: Forge web UI — Upgrade Queue, Candidate Diff Viewer, IEM
Scorecard, dual-gated deploy/rollback (not yet committed — see report
`FRUGAL-2026-12-23-phase4-forge-web-ui.md`).**
- Scout/Forge mode switcher in `App.tsx` (critical/red accent for Forge
  vs. signal/amber for Scout — Forge touches live tools, the color
  reinforces that it's the riskier side).
- `api/forge.py` gained five read-only routes reading straight off disk
  (no CLI listing commands exist for these): `GET /candidates`,
  `GET /candidates/{id}` (diff + verdict), `GET /verdicts`,
  `GET /verdicts/{id}`, `GET /deployments`.
- **Real bug found and fixed (before any live call):** `approve`/
  `deploy`/`rollback` CLI subcommands don't accept `--json` at all —
  `cli_bridge.run_cli()`'s default auto-append would have broken all
  three. Added `_call_text()` (`json_output=False`) for these three
  routes. Caught by testing the CLI directly via `uv run frugal <cmd>
  --json` before writing any frontend code against these endpoints.
- **Real bug found and fixed:** `cmd_approve`'s `args.by or
  getpass.getuser()` silently substitutes the server's OS username for a
  blank `--by`, since the interactive confirmation that makes this safe
  for a human is unreachable from the API's non-TTY subprocess call.
  Full writeup:
  `SOFTWARE-ENGINEER/Backend_and_API/FRUGAL-2026-12-23-forge-api-approve-blank-approver-fallback.md`.
- **Real bug found and fixed:** `get_candidate_diff` (single-candidate
  detail route) omitted the `latest_verdict` annotation that
  `list_candidates` computed, so the candidate drawer showed "no verdict"
  for already-evaluated candidates. Extracted a shared
  `_verdict_by_candidate()` helper used by both routes. Full writeup:
  `SOFTWARE-ENGINEER/Backend_and_API/FRUGAL-2026-12-23-forge-candidate-detail-missing-latest-verdict.md`.
- `_safe_id()` path-traversal guard (`^[A-Za-z0-9_-]+$`) applied to every
  candidate/verdict/deploy ID used to build a filesystem path, plus a
  `config.ROOT`-containment check on the diff endpoint's file reads.
- Frontend: `DiffView` (colored unified-diff), `IemScorecard` (per-gate
  pass/fail from the real evaluation record), `CandidateDrawer` (diff +
  scorecard + dual-gated approve/deploy — the Approve button stays
  disabled until the operator types a name, never auto-filled),
  `UpgradesView`, `DeploymentsView` (with Rollback).
- Verified via headless-Chromium screenshots (Playwright, installed
  temporarily per the established session pattern, removed afterward):
  real 31-candidate list, an already-deployed candidate's correctly
  explained empty diff, an unapproved candidate's real diff + 4-gate
  scorecard + disabled-until-named approval form, and the deployment
  ledger with working Rollback. Zero console errors.
- Not yet done: no durable audit trail for rejected/attempted approvals
  (only successful ones land in `version_ledger.jsonl`). Committed
  (`4009278` on `main`).

**Phase 5 (step 1 of a multi-step plan): Scout reskinned as a 4-stage
pipeline — not yet committed, see report
`FRUGAL-2026-12-23-phase5-scout-pipeline-reskin.md`.**
- User pasted an external design proposal for a horizontal 4-stage Scout
  pipeline (Coordinator w/ live terminal → Evidence Graph → Hypothesis
  Engine → Verified Report) with a persistent Run Bar and a single
  event bus. Assessed against the real data model before building:
  Stages 2 and 4 already had real backing data; Stage 1's live terminal
  and Stage 3's hypothesis engine both need backend work that doesn't
  exist yet (per-tool stdout streaming, per-fact events, an LLM copilot
  grounded in the graph).
- Built step 1 only: pipeline-ordered Scout tabs (Scope & target kept
  separate, then 1. Coordinator / 2. Evidence graph / 3. Hypotheses / 4.
  Report), a new persistent `RunBar` (target, scope-lock, circuit
  breaker, pass count, idle/in-flight), and an **honest placeholder**
  for Stage 3 that explains what's missing and shows the one real
  related dataset (open friction signals) under its actual name rather
  than fabricating AI-hypothesis data.
- **Real bug found and fixed:** `GET /api/scout/probe/status` had passed
  through the CLI's `{"state": {...}}` wrapper unflattened since Phase
  1 — every consumer expected the fields at the top level, so
  `pass_count`/`circuit_open`/`last_target` silently showed `—`
  everywhere, masked by `?? "—"` fallbacks. Caught by putting the new
  `RunBar` next to the existing `CockpitView` panel and comparing their
  numbers. Fixed by flattening `state` in the route. Full writeup:
  `SOFTWARE-ENGINEER/Backend_and_API/FRUGAL-2026-12-23-scout-probe-status-nested-state-shape.md`.
- Committed (`96e16d6` on `main`).

**Phase 5 (step 2 of 4): live per-tool telemetry — Tool Lanes + Live
Terminal — not yet committed, see report
`FRUGAL-2026-12-23-phase5-step2-live-tool-telemetry.md`.**
- Replaced step 1's "not wired yet" Coordinator note with real live
  telemetry. Turned out `prober/adversarial_runner.py` and
  `orchestrator/probe_loop.py` already had `on_event`/`on_step`/
  `on_telemetry` callback hooks at exactly the right points (tool start,
  tool done, health) — only used by the Textual TUI's live mode, never
  wired up by the CLI's one-shot `probe once` command the web API
  drives. So the "riskier core-runner surgery" flagged as deferred in
  Phase 3 and Phase 5 step 1 turned out not to be runner surgery at all
  — just CLI-layer wiring of hooks that already existed.
- New `config.TOOL_EVENTS_FILE` (`reports/tool_events.jsonl`),
  `cli/commands_probe.py::_make_tool_event_emitters()` appends each
  `on_event`/`on_telemetry` call to it tagged with a per-pass `run_id`,
  `GET /api/scout/probe/tool-events` for scrollback, and the existing
  `api/events.py` WebSocket tailer extended to stream this file live
  the same way it already streams incidents/probe-runs.
- Frontend: `ToolCoordinator` component (Tool Lanes strip derived from
  `tool_start`/`tool_done` events + a scrolling monospace Live Terminal
  from `log` events), fed by a new `toolEvents` accumulator in
  `App.tsx` kept separate from the single-slot `lastIncident` state
  (a pass can emit many tool events in quick succession that a
  single-value slot would drop).
- Verified live: ran a real pass against `hbca.tech` through the
  browser UI and screenshotted it mid-flight — the Tool Lane and
  terminal pane showed real, non-fabricated per-tool progress and
  timing. Zero console errors.
- Committed (`27197d8` on `main`).

**Phase 5 (step 3 of 4): Evidence Graph grows live during a running
pass — not yet committed, see report
`FRUGAL-2026-12-23-phase5-step3-live-evidence-facts.md`.**
- `prober/adversarial_runner.py::execute_arsenal_item`'s `_run_single`
  now emits an `on_telemetry({"kind": "fact_discovered", ...})` call for
  each `finding`/`friction`/`surface` event a sub-tool produces, riding
  the same `tool_events.jsonl` file and WebSocket channel step 2 already
  built — no new delivery mechanism needed.
- Frontend: a "Live facts · this pass" panel in `EvidenceView`, and a
  decaying amber pulse on `EvidenceGraphPanel` nodes matching a recent
  fact's tool ID (purely visual — the graph's authoritative
  incident/open counts still only come from a full refetch on the
  `incident` WS event, never from an unconfirmed live fact, so no number
  shown can diverge from the ledger).
- **Real bug found and fixed:** `POST /api/scout/probe/once` raised 422
  whenever a pass reported `ok: false` (e.g. a timeout against the live
  target during normal item rotation) — the same exit-code-is-a-result
  class of bug already fixed for `/verify` and `/forge/upgrades/eval` in
  Phase 3, never applied to `/probe/once` because earlier phases'
  smoke tests always pinned a known-good `--item`. Fixed with
  `tolerate_nonzero=True`. Full writeup:
  `SOFTWARE-ENGINEER/Backend_and_API/FRUGAL-2026-12-23-scout-probe-once-nonzero-exit-422.md`.
- Verified via direct CLI test, raw WebSocket frame capture (bypassing
  the UI), and a full browser screenshot of a real in-flight pass
  against `hbca.tech` showing genuine facts and matching node pulses.
- Committed (`b042676` on `main`).

**Phase 5 (mockup-inspired addition, between steps 3 and 4): elapsed-pass
timer + real fact-count tab badges — not yet committed, see report
`FRUGAL-2026-12-23-phase5-runbar-elapsed-and-tab-badges.md`.**
- User shared a Gemini-generated mockup of the same pipeline concept and
  asked to adopt its design. Compared every element against what Phase 5
  steps 1-3 already matched, and explicitly declined to copy the
  mockup's fabricated elements (CPU%, network rps, Docker container ID,
  a numeric progress bar, placeholder CVE/log text) since none of that
  is tracked by Frugal's runner and inventing it would break the
  project's running practice of only ever showing real backend fields.
- Built the two elements that had real backing data: an `elapsed MM:SS`
  timer in the Run Bar (client-side wall clock since the pass started,
  honestly presented as such), and real fact-count badges on the
  Evidence/Hypotheses/Report tabs (open incidents, open friction
  signals, verified-incident count — all from existing endpoints, no
  new aggregate route).
- User then clarified they wanted the mockup's actual layout/design
  adopted wholesale, not just those two data points — see follow-up
  report `FRUGAL-2026-12-23-phase5-mockup-layout-adoption.md`: pipeline
  stepper restyled as chevron-linked stages with an accent bar, Run Bar
  gained a copy-target control/lock icon/"circuit breaker: nominal"
  text, Tool Lanes became per-tool cards (status, live duration, real
  facts-emitted count, indeterminate progress bar), Live Terminal
  gained the "stdout/stderr — tool @ target" subheader + line count +
  outcome-colorized log lines. A Kill switch button is now present but
  disabled with a tooltip explaining cancellation isn't wired — CPU%,
  network rps, Docker container ID, and a real numeric progress percent
  remain excluded (not tracked by the runner).
- Not yet done (deferred, explicit next step if the user continues): the
  actual Hypothesis Engine with an LLM copilot + dispatch-back-to-
  Coordinator round trip (step 4, the last step of the original plan);
  `frugal probe start`'s continuous loop still has no live telemetry
  path; `tool_events.jsonl` has no rotation (same open question as
  `probe_runs.jsonl` since Phase 1); a Kill Switch/Pause control.

**Coordinator rebuild (user-proposed hardened execution-engine design,
3-step plan) — step 1 committed (`127c781` on `main`), see report
`FRUGAL-2026-12-23-coordinator-step1-real-stdout-streaming.md`:**
- User pasted a design doc for a typed, containerized "Tool Coordinator"
  (5-stage lifecycle, unified `tool_lifecycle`/`tool_stdout`/
  `fact_discovered`/`circuit_breaker` event schema, per-tool normalizer
  adapters). Checked it against the real code first: fail-closed scope
  gating, the CLOSED/OPEN/cooldown circuit breaker, and
  `sandbox/runner.py`'s hardened `docker run` flags (`--cap-drop=ALL
  --read-only --pids-limit --cpus --memory --tmpfs --network=none`
  unless scope-approved) already matched the proposal closely. The one
  real gap, and what step 1 fixed: nothing actually streamed — the
  "Live Terminal" only ever showed synthetic status strings, because
  `sandbox/runner.py` used a blocking `subprocess.run(capture_output=True)`
  and the outer `adversarial_runner.py` subprocess call did too.
- **Step 1 (done):** `sandbox/runner.py::run_docker_tool` and
  `run_python_in_sandbox` gained an `on_line` callback (`Popen` + one
  daemon thread per stdout/stderr stream) tailing output live;
  `adversarial_runner.py` got an equivalent `_run_subprocess_streaming`
  for the outer tool-wrapper hop (arsenal tools run as a two-hop chain:
  adversarial_runner spawns a Python wrapper script, which itself calls
  `run_docker_tool` — both hops needed streaming, not just one). Threaded
  through `execute_arsenal_item`/`_run_single`/both default executors/
  `run_probe_pass`/the CLI's tool-event emitters, same pattern as the
  existing `on_event`/`on_step`/`on_telemetry` callbacks. The 4
  docker-backed tool wrappers (nuclei, gitleaks, semgrep, trivy) now
  forward their container's raw lines to their own stdout immediately.
  New `tool_stdout` event kind (tagged by `tool_id`) rides the same
  `tool_events.jsonl`/WebSocket channel Phase 5 steps 2-3 built. Verified
  via a direct CLI pass (genuine `web-headers-tls` banner/ALERT lines in
  `tool_events.jsonl`, not just synthetic markers), full test suite (98
  passed, no regressions — existing executor test fakes already accepted
  `**kwargs`), and a browser screenshot showing real tool stdout live in
  the Coordinator's terminal.
- **Step 2 (done, `aca2b43` on `main`):** a working Kill Switch. Frugal
  only ever runs one pass at a time by design, so no per-task run_id
  tracking was needed — `api/cli_bridge.py::run_cli_killable` launches
  `probe once` via `Popen(start_new_session=True)` and tracks it in a
  single module-level slot; `kill_active_pass()` SIGTERMs (then
  SIGKILLs) the whole process group AND separately `docker rm -f`s
  every `frugal-sbx-*` container, since killing the local process tree
  does not by itself stop a container already handed to the Docker
  daemon. New `POST /api/scout/probe/kill`; RunBar's Kill switch is now
  enabled while a pass is active. Verified with an isolated kill test
  against a deliberately long-running process (confirmed actually
  terminated, not just marked) and a real browser pass+kill showing
  "Pass stopped via kill switch." in Pass history.
- **Step 3 (done, `3765f60` on `main`):** `raw_ref` on finding-type
  `fact_discovered` events — `tool_events.jsonl#run=<id>&tool=<id>&line=<n>`,
  computed from each finding's position within the tool's own stdout
  (same order step 1's streaming wrote it), threaded via a new `run_id`
  param through `execute_arsenal_item`/`run_probe_pass`. Verified
  directly: a real "Missing HSTS header" finding's raw_ref pointed at
  the exact `ALERT: [missing_hsts] ...` line it was parsed from.
  Friction/surface/probe-type facts correctly carry no raw_ref (not
  line-derived). The proposal's other step-3 ask — a formal
  manifest.yaml + parse_line() adapter seam per tool — was checked
  against the code and found to already exist in equivalent form
  (typed `arsenal/registry.py` + `tools/registry.py` + the shared
  "ALERT: ..." stdout convention every wrapper already follows); left
  as-is rather than restructured to match different nomenclature with
  no functional gap behind it. See
  `FRUGAL-2026-12-23-coordinator-step2-3-killswitch-and-rawref.md`.
  Full test suite (98 passed) confirmed after both steps.

**Stage 3 Hypotheses round trip, hygiene pass & JSONL log rotation (committed `738c9a4` on `main`, 2026-12-25):**
- See report `SOFTWARE-ENGINEER/reports/FRUGAL-2026-12-25-stage3-hypotheses-hygiene-and-log-rotation.md`, `SOFTWARE-ENGINEER/reports/FRUGAL-2026-12-25-scout-tools-catalog-and-continuous-hunt.md`, `SOFTWARE-ENGINEER/reports/FRUGAL-2026-12-25-multi-system-concurrent-hunting-and-target-dropdown.md`, `SOFTWARE-ENGINEER/reports/FRUGAL-2026-12-25-offensive-web-tools-expansion.md`.
- **Stage 3 (`ai/hypotheses.py`, `api/scout.py`, `web/src/views/HypothesesView.tsx`, `web/src/App.tsx`):**
  - `GET /api/scout/hypotheses`, `POST /api/scout/hypotheses/generate` (reads compact Evidence Graph context packet + calls `ai.agent_bridge.invoke_local_agent`, validates JSON schema and rejects hallucinated `item_id`s against `arsenal_registry.list_arsenal()`), and `POST /api/scout/hypotheses/{id}/run` (fail-closed `scope.validate_target(..., scope_path=config.SCOPE_FILE)` for network targets and repo-root containment for local paths before invoking `run_cli_killable`).
  - `HypothesesView.tsx` now displays the context packet (with JSON inspector), agent selector (`auto` + installed local CLIs), proposed hypothesis cards with `evidence_refs` + `probe_spec`, and **Dispatch to Coordinator** (jumps straight to Stage 1's live terminal).
  - Stage 3 tab badge now tracks generated hypotheses count; `CockpitView` displays `externalError` and respects global `passActive`.
- **Hygiene pass:**
  - Moved root mockup images into `Docs/assets/` and gitignored runtime `candidates/CAND-LLM-*/`, `candidates/CAND-UPG-*/`, `candidates/FINDING-PROBE-*.md`, `candidates/UPGRADE_REQUEST-*.json`, and `lab/openvas/`. Removed stray `frugal-sbx-*` container.
  - Fixed all 4 `oxlint` React Compiler warnings (`useEvents.ts`, `RunBar.tsx`, `ToolTerminal.tsx`, `EvidenceView.tsx`); `npm run lint` is now 0 warnings / 0 errors.
  - Added `pytest` markers (`docker`, `live`) in `pyproject.toml` with default `addopts = "-m 'not docker and not live'"`; quarantined 6 Docker-spawning tests across `test_iem_hardening.py`, `test_orchestrator_feedback.py`, and `test_upgrade_igm_iem.py`. Replaced fixed `0.45s` sleeps in `test_textual_tui.py` with bounded polling.
- **JSONL log rotation (`reporter/jsonl_log.py`, `config.py`, `cli/commands_probe.py`, `api/scout.py`, `api/events.py`):**
  - Added `append_jsonl_rotated` (thread lock + cross-process `fcntl.flock`, size-based backup rotation) and bounded `tail_jsonl` (reads tail bytes only, `.1` fallback for filtered lookups).
  - Hardened `api/events.py::_TailState` to binary mode with inode + byte-offset tracking so WebSocket streaming continues cleanly across file rotation without stalling or dropping lines.

**Scout Cyber Tools catalog & Continuous White-Hat Hunt Mode (2026-12-25):**
- See report `SOFTWARE-ENGINEER/reports/FRUGAL-2026-12-25-scout-tools-catalog-and-continuous-hunt.md`.
- `api/hunt.py` (`HuntController`) + `api/scout.py` (`GET /api/scout/tools`, `GET /api/scout/hunt/status`, `POST /api/scout/hunt/start`, `POST /api/scout/hunt/stop`, `POST /api/scout/probe/reset-breaker`, 409 overlap guards on single-pass routes) + `api/cli_bridge.py::is_pass_running()`.
- `web/src/views/ToolsView.tsx` surfaces all 8 registered tools (with real Docker image readiness + copyable `docker pull` commands) and all 5 active offensive arsenal modules with **Fire in Coordinator**.
- `CockpitView.tsx` upgraded with **Offensive Mission Control** (continuous hunt target/arsenal/interval controls, Start/Stop hunt, Run 1 pass, inline breaker reset) and **Arsenal Rotation & Quick-Fire**. `RunBar.tsx` displays live `HUNTING · pass #N` countdowns, breaker reset, and Kill Switch wired to stop active hunts + containers.
- Verified: `102 passed, 6 deselected` pytest, `oxlint` `0 warnings / 0 errors`, live Vite/uvicorn proxy returned 6/8 ready tools (`semgrep` and `nuclei` images not yet pulled) and 5 arsenal modules. Note: run `uvicorn --reload` with `--timeout-graceful-shutdown 2` so reloads don't hang on open `/api/events` WebSockets.

**Multi-system concurrent hunting & authorized target dropdown (2026-12-25):**
- See report `SOFTWARE-ENGINEER/reports/FRUGAL-2026-12-25-multi-system-concurrent-hunting-and-target-dropdown.md`.
- `reporter/incident_ledger.py`: cross-process `fcntl.flock` + thread lock + atomic `os.replace` writes across all mutation paths.
- `api/cli_bridge.py`: multi-slot `_active_procs` keyed by `slot_key` with targeted `kill_active_pass(slot_key)` and global kill + container sweep when `slot_key=None`.
- `api/hunt.py` + `api/scout.py`: `HuntController` supports concurrent hunts (`MAX_CONCURRENT_HUNTS=6`, isolated `probe_state_<slug>_<hash>.json` per target, fail-closed batch validation, `all_targets`/`targets`, per-target `stop`/`reset-breaker` and 409 overlap guards).
- `CockpitView.tsx` upgraded with authorized target `<select>` dropdown (`All authorized systems`, each allowlisted target, `Custom`), multi-system live hunt rows with per-target Stop/Reset; `ToolTerminal.tsx` keys lanes by `host::item_id` with host labels in multi-target view; `RunBar.tsx` shows `HUNTING · N systems · M passes`.
- Verified live with simultaneous hunts on `https://hbca.tech` and `https://student.hbca.tech`; `probe_runs.jsonl` compacted from ~10.7 KB/line to ~680 B/line.

**Offensive web tools expansion (`katana`, `ffuf`, `testssl`, `naabu`, `zap`) (2026-12-25):**
- See report `SOFTWARE-ENGINEER/reports/FRUGAL-2026-12-25-offensive-web-tools-expansion.md`.
- Registered 5 new Docker-backed URL tools in `tools/registry.py` (**13 tools total**, **9 Docker**), exported single-source `DOCKER_TOOL_IMAGES` (used by `api/scout.py` and `orchestrator/probe_loop.py`).
- Added 6 new arsenal profiles (including deeper `web-nuclei-exposures-and-cves`, ready immediately!) + `web-katana-to-nuclei` chain (**12 arsenal modules total**).
- Added `_parse_surface_lines()` in `prober/adversarial_runner.py`, chain step missing-image skip in `orchestrator/probe_loop.py`, and UI target-type (`url` vs `path`) arsenal filtering in `CockpitView.tsx` / `ToolsView.tsx`.
- Verified: **113 passed, 6 deselected** pytest, `oxlint` `0 warnings / 0 errors`, live API returned 13 tools (7 ready) & 12 arsenal modules.

**Local codebase & GitHub repo scope + HBEC live scan (2026-12-25, `93afd3a` on `main`):**
- See report `SOFTWARE-ENGINEER/reports/FRUGAL-2026-12-25-local-codebase-and-github-repo-scope.md` and bug log `SOFTWARE-ENGINEER/Backend_and_API/FRUGAL-2026-12-25-trivy-bridge-network-scope-blocked.md`.
- Added `allowlisted_paths` / `allowlisted_repos` and `validate_path()` to `scope.py`, CLI flags (`--add-path`, `--add-repo`, etc.), API routes (`GET /api/scout/codebases/local`, `GET /api/scout/github/repos`, `POST /api/scout/github/clone` via `gh` CLI), and UI panels in `ScopeView.tsx`, grouped dropdown in `CockpitView.tsx`, and enabled codebase buttons in `ToolsView.tsx`.
- Added `repo-gitleaks-secrets`, `repo-trivy-vuln-misconfig`, `repo-semgrep-sast` arsenal profiles (**15 arsenal modules total**). Fixed `tools/trivy/scan.py` to run offline (`network_mode="none"`, `--skip-db-update`, `--offline-scan`).
- Verified live: **117 passed, 6 deselected**, `oxlint` 0 warnings/0 errors, `gh` returned 50 repos, and `repo-secret-and-sast-sweep` scanned `/home/shadowe/Projects/HBEC` (`ok: True`, 3 incidents — noted `cleaning_venv/` wasn't skipped by exact `.venv`/`venv` filter).

**`design-like-damien` skill install & web UI redesign (2026-12-25, `1b1d70c` on `main`):**
- See report `SOFTWARE-ENGINEER/reports/FRUGAL-2026-12-25-design-like-damien-web-redesign.md`.
- Installed `/home/shadowe/.agents/skills/design-like-damien/SKILL.md` globally from `SOFTWARE-ENGINEER/References/skills/skills/design-like-damien.skill.md`.
- Rebuilt `web/` component-first using Damien Ghader / Creme Digital standards: neutral near-black palette (`#09090b`/`#111113`/`#18181b`, `rgba(255,255,255,0.08)` borders), 2 typefaces (`Geist` + `Geist Mono`), thin-stroke inline icon library (`Icons.tsx`), `PageHeader`/`MetricCard`/`SelectInput` atoms in `ui.tsx`, fixed `244px` left sidebar with mobile drawer + sticky translucent `RunBar`, and updated all Scout & Forge views while keeping every API contract and live WebSocket invariant intact.
- Verified: `npm run lint` (`0 warnings and 0 errors`), `npm run build` (`758ms`), HTTP `200` on `http://127.0.0.1:5173/` with clean Vite HMR.

**Coordinator cyber-tool severity bar graph (2026-12-25, `724dc00` on `main`):**
- See report `SOFTWARE-ENGINEER/reports/FRUGAL-2026-12-25-coordinator-severity-bar-graph.md`.
- Replaced the Stage 1 Coordinator's default raw terminal panel with a live stacked vertical bar graph ranked by weighted severity score (`Critical 4×`, `High 3×`, `Medium 2×`, `Low 1×`, `Info 0.5×`) across real open incidents and live tool lanes (`CockpitView.tsx`, `ToolTerminal.tsx`, `Icons.tsx`).
- Kept the real-time `stdout/stderr` viewer accessible behind a `Severity graph` | `Raw stream` segmented toggle, plus `All targets` | `<host>` filtering and click-to-drill-down incident list per tool.
- Verified: `npm run lint` (`0 warnings and 0 errors`), `npm run build` (`1.13s`), HTTP `200` on `http://127.0.0.1:5173/`.

## What this project is
Frugal actively probes authorized targets (gated by fail-closed `scope.json`) and defensive security tools, generates candidate improvements via isolated LLM agents (IGM), evaluates them deterministically against hash-sealed benchmarks inside `--network=none` Docker sandboxes (IEM), and deploys approved upgrades only after explicit human sign-off (`ADR-005`) to gitignored `live.py` / `arsenal/live/` siblings (`ADR-008`). Core pipeline and operator UI (`./frugal` btop-style curses TUI + `--repl` interactive REPL + subcommands) are stdlib-only Python, with Docker-backed external scanners and an isolated Docker lab for Suricata and Wazuh.

## Current state
- **Decluttered Findings-First Interactive TUI + Action-First CLI (committed 2026-12-21 on `main`):** Bare `frugal` launches directly into a clean, transparent findings-first Textual TUI (`s` verified scan, `v` single/all verify, `f` toggle suppressed soft-404 false positives, `Enter` detail modal with `[v] Verify now` & `[c] Copy`, `r` live `security_report.md`, `p` auto loop, `a` opt-in local AI interpreter, `/target <url>`, `/igm` on demand with zero default IGM clutter), while keeping headless `frugal scan <url>`, `frugal verify <INC-id> | --all`, `frugal report <url> [--json]`, `frugal doctor`, and `frugal igm status | eval` intact for CI/scripting. `prober/verifier.py` (and `http_endpoint_enum.py`) fingerprints randomized soft-404 baselines (`/<uuid>-frugal-check`), verifies structural signatures for `/.env`, `/.git/HEAD`, `/swagger.json`, `/admin`, redacts secrets before persistence/display, and deduplicates `reporter/incident_ledger.py` by `(target, rule_id, severity)` with `affected_paths` lists.
- **Global Packaged Frugal V1.4 (`uv tool` / `pipx`), High-Res Braille TUI & Resilient CB (committed 2026-12-21, `461d293` / `077ef79` on `main`):** Installed globally via `pyproject.toml` (`frugal = cli.main:app`) + `install.sh` + `frugal doctor` (verifies Python, XDG dirs `~/.config/frugal` & `~/.local/share/frugal`, Docker, live `/sandbox/out` write under `--cap-drop=ALL --read-only --user uid:gid`, `UPG-SAFETY-001` 21/21 SHA-256 hashes, optional `nuclei` image, and local AI CLIs); opt-in local-CLI AI Interpreter (`a` / `/ai`); `btop`-style 7-row continuous Bresenham Braille latency graph; clipboard copy (`c`/`C`/`y`); execution health decoupled from CB state with `OPEN -> HALF-OPEN -> CLOSED` recovery & exponential backoff; continuous agent-ready `reports/<domain>/security_report.md`.
  - **UI surfaces (`./frugal`):** Real-time 4-pane Textual TUI (`cli/tui/textual_app.py`, `cli/tui/textual_state.py`, `cli/tui/textual_app.tcss` — rolling 60s real latency oscilloscope, indeterminate spinner for executing tools, lifecycle-driven avatar, incident ledger + live evidence footer + detail modal, 4-gate IGM pipeline + deploy/orchestrator status, scrollable `RichLog` + `e`/`/errors` traceback modal + `reports/tui_errors.log`) launched via project-local `.venv` (gitignored); automatic fallback to stdlib `curses` TUI (`./frugal --curses`, `cli/tui/app.py`), line-oriented REPL (`./frugal --repl`, `cli/repl/`), and scriptable subcommands (`status`, `target`, `incidents`, `arsenal`, `probe`, `upgrades`, `scan`, `fix`, `approve`, `deploy`, `rollback`, `providers`, `matrix`, `report`).
  - **Safety & sandbox:** Fail-closed `scope.py` (`scope.json` gitignored, `scope.example.json` tracked), `sandbox/runner.py` (`--network=none`, `--cap-drop=ALL`, `--read-only`), `benchmarks/protected/UPG-SAFETY-001-scope-and-rate-policy.json` hash-sealed in `manifest.json`.
  - **Arsenal & continuous loop:** `arsenal/registry.py` (`arsenal/default/` + gitignored `arsenal/live/`), `orchestrator/probe_loop.py`, `prober/adversarial_runner.py`, `reporter/incident_ledger.py`, `igm/generate_upgrade.py`, `scenario_harness/run_upgrade_eval.py`.
- **Native tools (4):** `auth-log-analyzer` (SSH + HBEC OTel JSONL, live routing fixed 2026-12-03), `secret-scanner`, `sast-rules`, `web-headers-tls`.
- **Docker-backed external tools (13):** web/URL — `nuclei`, `katana`, `ffuf`, `testssl`, `naabu`, `zap`; codebase — `gitleaks`, `trivy`, `semgrep`, plus (new 2026-12-26) `grype` (dependency CVEs, 2nd DB vs trivy), `checkov` (IaC misconfig: Terraform/K8s/Dockerfile/CFN/Helm/GH-Actions), `hadolint` (Dockerfile lint), `trufflehog` (secrets, `--no-verification` under network=none). All executed via hardened `tools/docker_runner.py`. **17 tools total** (4 native + 13 Docker).
- **Lab IDS:** Suricata (proven) and Wazuh full stack on `mywealth-vm` (proven, with open `FINDING-002` for distributed SSH correlation gap). OpenVAS remains deferred (`ADR-007`).

## Map
- `architecture/` — component boundaries and separation-of-duties contract (see repo `ARCHITECTURE.md` and `Docs/IGM-IEM-SPEC.md`).
- `decisions/` — standing ADRs (`ADR-001`..`ADR-008` in repo `Docs/DECISIONS_LOG.md`).
- `implementation/` — tool registry, Docker runner, and multi-CLI IGM isolation notes.

## Known gaps / don't trust this for
- **Fixed 2026-12-26 (working tree, not yet committed):** nuclei startup, hunt `max_passes`, test isolation, virtualenv exclusions. See `SOFTWARE-ENGINEER/Backend_and_API/FRUGAL-2026-12-26-*.md`.
- **Nuclei coverage (fixed 2026-12-26, committed `3798b84`):** corpus split into `config.NUCLEI_SHARD_COUNT`=300 stride shards (~48 templates each) by `tools/nuclei/update_templates.py`; `orchestrator/probe_loop.py` advances a `nuclei_shard_cursor` only on nuclei passes so a continuous hunt sweeps everything across ~300 passes at unchanged per-pass load. Report: `SOFTWARE-ENGINEER/reports/FRUGAL-2026-12-26-nuclei-template-sharding.md`. Verified live: a shard pass against `https://hbca.tech` completes non-destructively in ~25s.
- **Running the web UI locally:** backend `uvicorn api.main:app --host 127.0.0.1 --port 8787 --timeout-graceful-shutdown 2`; frontend `web/ -> vite --port 5273` (5173 is taken by another project on this host). Vite proxies `/api` -> 8787. Paste the key from `~/.config/frugal/api_token` into the UI field. Codebase paths already in scope: hbcaClassroom, MARITCHO, ProbitasCo, HBEC, UNESCO, plus Frugal self-audit.
- **trivy & gitleaks on large repos (fixed 2026-12-26, committed `c47f56a`):** sandbox `build_docker_command` takes an optional `cap_add`; both add back `DAC_READ_SEARCH` so root can read 0600 files under `--cap-drop=ALL` (trivy's abort cause). gitleaks ships `tools/gitleaks/frugal-gitleaks.toml` (default rules + vendored-tree excludes) + `--max-target-megabytes 5`; trivy `--skip-dirs` extended. Local-path scans no longer hit the scope `max_duration_s` clamp (no remote victim); repo-scan profiles budget 240s. HBEC: trivy ~60-75s/43 incidents, gitleaks ~70-145s/20+ secrets. Bug: `FRUGAL-2026-12-26-trivy-gitleaks-cannot-finish-hbec.md`.
- **Codebase-tool expansion + honest sandbox readiness (2026-12-26):** 4 new Docker codebase tools (grype/checkov/hadolint/trufflehog) each with a `tools/<id>/scan.py` wrapper (`CAP_ADD=("DAC_READ_SEARCH",)`, `network=none`, `ALERT:` lines) + an `arsenal/default/profiles/repo-*.json` + long-timeout dispatch. **grype needs a one-time DB bootstrap:** `python tools/grype/update_db.py` seeds the `frugal-grype-cache` volume (operator step, uses network; scans then offline). The **tool-readiness badge is now honest**: `sandbox/runner.py::smoke_test()` actually RUNS each image under the hardened contract; `/api/scout/tools` carries `smoke_status` (`native`/`verified`/`failed`/`present`/`unavailable`), opt-in via `?smoke=true` or `POST /tools/{id}/smoke` (cached 15 min). "present" (pulled, unverified) is no longer called "ready". Report: `reports/FRUGAL-2026-12-26-codebase-vuln-tools-and-sandbox-smoke-readiness.md`; bug: `Backend_and_API/FRUGAL-2026-12-26-tool-readiness-badge-image-presence-only.md`. **Image gotchas (fixed):** hadolint image has NO entrypoint (argv must lead with `hadolint`); grype entrypoint IS `/grype` (don't `--entrypoint grype`). Verified end-to-end on a fixture (grype→Django CVEs, checkov→SG/S3/Dockerfile, hadolint→8 issues, trufflehog→planted key+AWS) and ok=True through the real pipeline on hbcaClassroom.
- **Still open:** nuclei covers only part of each profile *per pass* — now mitigated by 300-shard rotation (full sweep ≈300 passes); see `FRUGAL-2026-12-26-nuclei-time-budget-covers-fraction.md`.
- Nuclei templates live in the `frugal-nuclei-templates` volume; install or refresh with `python tools/nuclei/update_templates.py`.
- Tool readiness is now a tri-state (`smoke_status`): "present" = image pulled, "verified" = actually ran under the hardened sandbox (via `smoke_test`), "failed"/"unavailable"/"native". A pulled-but-broken image is no longer badged "ready" (fixed 2026-12-26).
- Tests run against temporary runtime paths set in `tests/conftest.py`; new code must take paths from `config`.
- Repo `README.md` is stale: it describes the V1 CLI and does not cover `api/` or `web/`.
- `semgrep` Docker wrapper has unit-tested JSON/JSONL parsers and hardened runner wiring, but its container image has not yet been pulled locally on this host (`gitleaks`, `trivy`, and `nuclei` are now pulled locally — `projectdiscovery/nuclei:latest` pulled 2026-12-25).
- Separation of duties is currently enforced by script boundaries and files, not PostgreSQL DB roles yet.

## Related
- Bug/issue log entries: `SOFTWARE-ENGINEER/Backend_and_API/FRUGAL-2026-12-03-auth-log-analyzer-ssh-routing.md`, `SOFTWARE-ENGINEER/Frontend_and_UI/FRUGAL-2026-12-21-tui-autocomplete-scrolling-and-concurrency-fixes.md`, `SOFTWARE-ENGINEER/DevOps_and_Infrastructure/FRUGAL-2026-12-21-sandbox-cap-drop-uid-permission-error.md`, `SOFTWARE-ENGINEER/Backend_and_API/FRUGAL-2026-12-21-nuclei-60s-timeout-and-unbounded-sweep.md`, `SOFTWARE-ENGINEER/Backend_and_API/FRUGAL-2026-12-21-cb-health-zero-and-permanent-stall.md`, `SOFTWARE-ENGINEER/Backend_and_API/FRUGAL-2026-12-21-cb-infinite-cooldown-loop.md`, `SOFTWARE-ENGINEER/Frontend_and_UI/FRUGAL-2026-12-21-undefined-frugal-tui-color-constants.md`, `SOFTWARE-ENGINEER/Backend_and_API/FRUGAL-2026-12-23-forge-api-approve-blank-approver-fallback.md`, `SOFTWARE-ENGINEER/Backend_and_API/FRUGAL-2026-12-23-forge-candidate-detail-missing-latest-verdict.md`, `SOFTWARE-ENGINEER/Backend_and_API/FRUGAL-2026-12-25-scout-target-set-unrecognized-json-flag.md`, `SOFTWARE-ENGINEER/Frontend_and_UI/FRUGAL-2026-12-25-scout-ws-tool-event-refetch-storm.md`, `SOFTWARE-ENGINEER/Backend_and_API/FRUGAL-2026-12-25-trivy-bridge-network-scope-blocked.md`
- Reports: `SOFTWARE-ENGINEER/reports/FRUGAL-2026-12-03-docker-tools-and-spin-test.md`, `SOFTWARE-ENGINEER/reports/FRUGAL-2026-12-21-textual-realtime-tui.md`, `SOFTWARE-ENGINEER/reports/FRUGAL-2026-12-21-live-only-tui-backend-wiring.md`, `SOFTWARE-ENGINEER/reports/FRUGAL-2026-12-21-nuclei-bounds-agent-reports-and-status-widget.md`, `SOFTWARE-ENGINEER/reports/FRUGAL-2026-12-21-braille-graph-cb-recovery-and-global-packaging.md`, `SOFTWARE-ENGINEER/reports/FRUGAL-2026-12-21-missing-image-clipboard-and-braille-graph-polish.md`, `SOFTWARE-ENGINEER/reports/FRUGAL-2026-12-21-opt-in-local-cli-ai-interpreter.md`, `SOFTWARE-ENGINEER/reports/FRUGAL-2026-12-21-action-first-cli-and-true-positive-verifier.md`, `SOFTWARE-ENGINEER/reports/FRUGAL-2026-12-21-decluttered-findings-first-tui.md`, `SOFTWARE-ENGINEER/reports/FRUGAL-2026-12-23-v2-scout-forge-web-ui-pivot.md`, `SOFTWARE-ENGINEER/reports/FRUGAL-2026-12-23-phase4-forge-web-ui.md`, `SOFTWARE-ENGINEER/reports/FRUGAL-2026-12-25-stage3-hypotheses-hygiene-and-log-rotation.md`, `SOFTWARE-ENGINEER/reports/FRUGAL-2026-12-25-scout-tools-catalog-and-continuous-hunt.md`, `SOFTWARE-ENGINEER/reports/FRUGAL-2026-12-25-multi-system-concurrent-hunting-and-target-dropdown.md`, `SOFTWARE-ENGINEER/reports/FRUGAL-2026-12-25-offensive-web-tools-expansion.md`, `SOFTWARE-ENGINEER/reports/FRUGAL-2026-12-25-local-codebase-and-github-repo-scope.md`, `SOFTWARE-ENGINEER/reports/FRUGAL-2026-12-25-design-like-damien-web-redesign.md`, `SOFTWARE-ENGINEER/reports/FRUGAL-2026-12-25-coordinator-severity-bar-graph.md`
