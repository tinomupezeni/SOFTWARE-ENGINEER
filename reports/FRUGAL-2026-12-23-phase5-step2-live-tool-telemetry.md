# Phase 5 (step 2): Live per-tool telemetry — Tool Lanes + Live Terminal

**Date:** 2026-12-23
**Project:** Frugal
**Type:** Feature build (second step of the user-proposed Scout pipeline redesign)
**Status:** Completed (step 2 of 4; steps 3-4 deferred)

## Summary
Replaced Stage 1 (Coordinator)'s "not wired yet" placeholder — added in
Phase 5 step 1 — with real live per-tool telemetry: a Tool Lanes strip
showing each tool's running/done/error state with elapsed time and
finding count, and a scrolling monospace terminal pane streaming each
tool's human-readable progress lines, both driven by genuinely new
per-tool events rather than the pass-level aggregate outcome the UI had
access to before.

## Context / Trigger
Direct continuation of the Phase 5 plan agreed with the user: step 1
(pipeline shell + honest reskin) was explicitly followed by step 2
("instrument the runner to stream per-tool output"), which this report
covers. User said "continue" to proceed past step 1's "not yet wired"
honesty notes.

## Scope
**Included:**
- A durable, appendable per-pass event log (`reports/tool_events.jsonl`)
  that `frugal probe once` writes to in real time as the pass executes,
  using callback hooks (`on_event`, `on_telemetry`) that already existed
  in `prober/adversarial_runner.py` and `orchestrator/probe_loop.py` but
  were never wired up by the CLI's one-shot `probe once` command (only
  the TUI's live mode used them).
- A new `GET /api/scout/probe/tool-events` REST endpoint for scrollback
  (loading events for an already-started or completed run), and
  extending the existing WebSocket tailer (`api/events.py`) to stream
  new lines from this file the same way it already streams
  `incidents.jsonl` and `probe_runs.jsonl`.
- Frontend: a `ToolCoordinator` component (Tool Lanes + Live Terminal)
  replacing the Phase 5 step 1 honesty note in `CockpitView`, fed by a
  new `toolEvents` accumulator in `App.tsx` that collects `tool_event`
  WebSocket messages (separately from the single-slot `lastIncident`
  state used for incident/probe-run events, since a single pass can
  legitimately emit many tool events in quick succession that a
  single-value "last event" slot would drop).

**Excluded:**
- `frugal probe start` (the continuous background loop) was not wired
  with the same telemetry — only `probe once`, which is what the web
  UI's "Run a probe pass" button actually calls. Continuous-loop
  telemetry would need a different delivery mechanism (the loop runs as
  a detached background process, not a single blocking API-triggered
  subprocess) and wasn't part of this step's scope.
- A dedicated `run_id`-based filter for concurrent passes. Frugal is a
  single-operator local tool and passes run sequentially, so the
  frontend simply accumulates whatever `tool_event` messages arrive
  during a session rather than strictly filtering by the run ID the
  pass returns — accepted as correct for the actual usage pattern, not
  generalized for a concurrent-passes case that doesn't occur here.
- Log rotation/retention for `tool_events.jsonl` — it's append-only with
  no cap, matching the existing precedent set by `probe_runs.jsonl`
  (Phase 1). Noted as a shared follow-up, not reintroduced as new scope
  here.

## Method
Read `prober/adversarial_runner.py::execute_arsenal_item` and
`orchestrator/probe_loop.py::run_probe_pass` before writing anything —
both already accepted `on_event: Callable[[str], None]`, `on_step`, and
`on_telemetry: Callable[[dict], None]` parameters and already called them
at exactly the right points (tool start, tool done, health, friction).
The gap was entirely that `cli/commands_probe.py::cmd_probe_once` (the
one-shot command path the web API drives) never passed these callbacks
in — only the Textual TUI's live-mode path did, for its own in-process
widgets. This meant the "runner surgery" originally flagged as the
riskiest deferred piece in Phase 3/5-step-1 turned out to need no change
to the runner itself at all, only to the CLI command wiring those
existing hooks to a durable file instead of to a live in-process UI
widget. Verified this understanding by running `frugal probe once --json`
directly before touching any API or frontend code and inspecting the
resulting `tool_events.jsonl` lines for real per-tool detail.

## Decisions & Findings
- The existing `on_event`/`on_telemetry` hooks produce two kinds of
  signal: human-readable text lines (`on_event`, used for the terminal
  pane) and structured `tool_start`/`tool_done`/`health` dicts
  (`on_telemetry`, used to derive Tool Lane state/elapsed/findings).
  Both are appended to the same JSONL file tagged with a shared
  `run_id`, keeping one event source for both UI elements rather than
  maintaining two parallel logs.
- `cmd_probe_once` now returns `tool_events_run_id` in its JSON outcome
  so a client can later ask `GET /probe/tool-events?run_id=<id>` for
  exactly that pass's scrollback, even though the current frontend
  doesn't yet filter by it (see Scope/Excluded).
- The HTTP request the web UI makes (`POST /scout/probe/once`) is still
  synchronous/blocking for the pass's whole duration — this step didn't
  change that. "Live" streaming works anyway because the WebSocket
  tailer polls the growing `tool_events.jsonl` file independently of
  that blocking HTTP call, on its own 1-second cycle, so the browser
  sees per-tool lines arrive while the pass is still in flight.

## Changes Made
- `config.py` — `TOOL_EVENTS_FILE` constant.
- `cli/commands_probe.py` — `_make_tool_event_emitters()`, `run_id`
  generation, wiring into `probe_loop.run_probe_pass(...)`.
- `api/scout.py` — `GET /probe/tool-events` (scrollback).
- `api/events.py` — WebSocket now also tails `tool_events.jsonl`,
  emitting `{"type": "tool_event", "data": {...}}`.
- `web/src/lib/types.ts` — `ToolEvent`, extended `WsEvent` union.
- `web/src/lib/api.ts` — `probeToolEvents()`.
- `web/src/components/ToolTerminal.tsx` (new) — `ToolCoordinator`
  component (Tool Lanes strip + scrolling Live Terminal pane, with a
  per-tool filter toggle).
- `web/src/views/CockpitView.tsx` — replaced the step 1 honesty note
  with `<ToolCoordinator events={liveToolEvents} />`; `runPass()` now
  clears the event buffer at the start of each new pass.
- `web/src/App.tsx` — new `toolEvents` accumulator (capped at 300
  entries) fed from `tool_event` WebSocket messages, passed to
  `CockpitView` alongside a clear callback.

## Verification
- Direct CLI test (`uv run frugal probe once --item web-baseline-headers
  --json`) confirmed `tool_events.jsonl` gained real, correctly ordered
  `log`/`tool_start`/`health`/`tool_done` lines for that pass before any
  API or frontend code was touched.
- `npm run build` — clean.
- Headless-Chromium (Playwright, installed temporarily per the
  session's established pattern, removed afterward) end-to-end test:
  loaded the Coordinator tab, clicked "Run pass" against the real
  `hbca.tech` target, and screenshotted mid-run. The Tool Lane for
  `web-baseline-headers` correctly showed `done`, `1.1s`, `1f`
  (1 finding), and the terminal pane showed the real timestamped
  `▶ Firing...` / `✓ ... done (1.1s) · 1 finding(s)` lines — not
  placeholder or simulated text. Zero console errors. Playwright
  uninstalled again afterward.

## Follow-ups / Deferred
- Step 3: `fact_discovered` atomic events so the Evidence Graph can grow
  live during a running pass (this step only added tool-level
  start/done/log telemetry, not atomic per-fact events distinct from a
  tool's final structured findings).
- Step 4: the actual Hypothesis Engine.
- Log rotation for `tool_events.jsonl` (shared with the existing
  unaddressed `probe_runs.jsonl` retention question from Phase 1).
- `frugal probe start`'s continuous loop still has no live telemetry
  path to the web UI.

## References
- `SOFTWARE-ENGINEER/reports/FRUGAL-2026-12-23-phase5-scout-pipeline-reskin.md` (step 1)
- `Project_Memory/FRUGAL/MAIN.md`

---

**Completed By:** Claude (session with tinomupezeni)
**Duration:** One session, continuing directly from Phase 5 step 1.
