# Phase 5 (step 3): Evidence Graph grows live during a running pass

**Date:** 2026-12-23
**Project:** Frugal
**Type:** Feature build (third step of the user-proposed Scout pipeline redesign)
**Status:** Completed (step 3 of 4; step 4 deferred)

## Summary
Added atomic `fact_discovered` telemetry (finding/friction/surface) so
the Evidence Graph can show real activity as a pass runs, rather than
only reflecting post-hoc aggregate topology. A new "Live facts · this
pass" feed streams each fact as it's produced, and matching graph nodes
pulse amber for a few seconds after a fact attributed to them arrives.
Also fixed a real pre-existing bug (`probe/once` didn't tolerate a
normal non-zero exit, unlike the equivalent fix already applied to
`verify` and `igm eval` in Phase 3) found during end-to-end verification.

## Context / Trigger
Direct continuation of the Phase 5 plan: step 3 was "define and emit
`fact_discovered` events so the Evidence Graph can grow live during a
running pass," explicitly deferred at the end of steps 1 and 2. User said
"step 3" to proceed.

## Scope
**Included:**
- `prober/adversarial_runner.py::execute_arsenal_item`'s inner
  `_run_single` now emits an `on_telemetry({"kind": "fact_discovered",
  ...})` call for each `finding`/`friction`/`surface` event a tool
  produces, tagged with which sub-tool found it and which parent
  item/chain it belongs to.
- Frontend: a "Live facts · this pass" panel in `EvidenceView` (reusing
  the `toolEvents` WebSocket accumulator built in step 2 — no new
  backend delivery mechanism needed, since `fact_discovered` rides the
  same `tool_events.jsonl` file and WebSocket channel step 2 already
  wired), and a decaying amber highlight on `EvidenceGraphPanel` nodes
  that match a recent fact's tool ID.

**Excluded:**
- Updating the graph's authoritative `incident_count`/`open_count`
  numbers from live facts. Those numbers still come only from a full
  `GET /evidence/graph` refetch (triggered on the existing `incident`
  WebSocket event, unchanged from Phase 3) — a live fact only triggers a
  transient visual highlight, never a provisional count, so a reader
  never sees a number that hasn't actually landed in the ledger yet.
- Any change to `frugal probe start`'s continuous loop — same scope
  limit as step 2, since the web UI's "Run a probe pass" button only
  ever calls `probe once`.

## Method
Found that the minimal correct location for `fact_discovered` emission
was inside `_run_single`, right where `evs` (the sub-tool's raw event
list) is already computed but before it's filtered down into
findings/frictions/health_events further down — a small, localized
addition next to existing code, not new control flow. Verified the
change in complete isolation first, via direct CLI invocation
(`uv run frugal probe once --item web-recon-to-header-audit --json`)
and inspecting the resulting `tool_events.jsonl` lines, before touching
any API or frontend code — same discipline as steps 1 and 2.

End-to-end browser verification (triggering a real pass against
`hbca.tech` with Playwright, installed temporarily and removed
afterward) surfaced a real bug: a pass whose item rotation landed on a
historically flaky tool returned `422` instead of a normal result. This
was chased down rather than dismissed as test flakiness, since the
Decisions & Findings section explains.

## Decisions & Findings
- **Real bug found and fixed:** `POST /api/scout/probe/once` raised
  `422` whenever the pass itself reported `ok: false` (e.g. a timeout
  against the live target during normal rotation) — the same class of
  bug already fixed for `/verify` and `/forge/upgrades/eval` in Phase 3,
  but never applied to `/probe/once` because earlier phases' smoke tests
  had only ever exercised it with `--item` pinned to a known-good tool.
  Fixed by adding `tolerate_nonzero=True`. Full writeup:
  `SOFTWARE-ENGINEER/Backend_and_API/FRUGAL-2026-12-23-scout-probe-once-nonzero-exit-422.md`.
- During live verification, a slow step (`http_endpoint_enum` took ~20s
  against the real target on one run) initially looked like the
  `fact_discovered` wiring wasn't delivering events. Traced this by
  capturing raw WebSocket frames directly (bypassing the UI) and
  confirming the events arrived correctly once the slow step actually
  finished — real network latency, not a bug in the new telemetry path.
  Documented here rather than as a separate bug entry since nothing was
  actually wrong.
- Kept node highlighting purely visual/transient (CSS pulse, no state
  mutation to the authoritative counts) — deliberately avoiding a
  "ghost" count that could diverge from the ledger if a fact never ends
  up durably recorded (e.g. deduplicated by `incident_ledger`).

## Changes Made
- `prober/adversarial_runner.py` — `fact_discovered` telemetry emission
  in `_run_single`.
- `api/scout.py` — `tolerate_nonzero=True` added to `/probe/once`.
- `web/src/lib/types.ts` — `ToolEvent` gained `fact_type`/`summary`/
  `tool_id`/`parent_item_id` fields and the `fact_discovered` kind.
- `web/src/components/EvidenceGraph.tsx` — `Node` accepts an `active`
  flag (amber pulse ring); `EvidenceGraphPanel` accepts `activeNodeIds`.
- `web/src/views/EvidenceView.tsx` — "Live facts · this pass" panel,
  decaying `activeNodeIds` computation (4-second window, ticked via a
  1-second interval only while facts are recent enough to matter).
- `web/src/App.tsx` — `EvidenceView` now receives the same `toolEvents`
  accumulator `CockpitView` already used.

## Verification
- Direct CLI test confirmed real `fact_discovered` lines (surface and
  finding facts, correctly attributed to sub-tool vs. parent chain)
  before any API/frontend code was touched.
- Raw WebSocket frame capture (Playwright, bypassing the rendered UI)
  confirmed `fact_discovered` messages are delivered correctly over the
  existing event channel.
- Full browser screenshot of a real in-flight pass showed the "Live
  facts" panel populated with real timestamped facts and the
  corresponding graph nodes pulsing amber, consistent with the actual
  chain topology (`http_endpoint_enum` → `web-baseline-headers`). Zero
  console errors after the `probe/once` fix. Playwright installed
  temporarily and removed afterward, per the session's established
  pattern.
- `npm run build` — clean.

## Follow-ups / Deferred
- Step 4: the actual Hypothesis Engine (LLM copilot grounded in the
  Evidence Graph + "Run Test" dispatch back into the Coordinator) — the
  last step of the original Phase 5 plan.
- `frugal probe start`'s continuous loop still has no live telemetry or
  fact-discovery path to the web UI.
- `tool_events.jsonl` retention/rotation remains an open question shared
  with `probe_runs.jsonl` since Phase 1.

## References
- `SOFTWARE-ENGINEER/Backend_and_API/FRUGAL-2026-12-23-scout-probe-once-nonzero-exit-422.md`
- `SOFTWARE-ENGINEER/reports/FRUGAL-2026-12-23-phase5-step2-live-tool-telemetry.md` (step 2)
- `Project_Memory/FRUGAL/MAIN.md`

---

**Completed By:** Claude (session with tinomupezeni)
**Duration:** One session, continuing directly from Phase 5 step 2.
