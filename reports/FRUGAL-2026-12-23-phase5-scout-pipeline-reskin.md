# Phase 5 (step 1): Scout reskinned as a 4-stage pipeline (Coordinator → Evidence → Hypotheses → Report)

**Date:** 2026-12-23
**Project:** Frugal
**Type:** Feature build (first step of a user-proposed Scout redesign)
**Status:** Completed (step 1 of a multi-step plan; steps 2-4 deferred)

## Summary
The user pasted an external design proposal recommending Scout be
restructured around a horizontal 4-stage pipeline (Tools Coordinator with
a live terminal, Evidence Graph, an on-demand Hypothesis Engine, Verified
Incident Report), with a persistent Run Bar on top and a single
event-driven bus underneath. Assessed the proposal against the current
architecture before building anything, split it into four steps by how
much new backend plumbing each required, and built step 1: the pipeline-
stepper shell, a new persistent Run Bar, and an honest reskin of the two
stages that already had real backing data (Evidence Graph, Report).
Caught and fixed a two-phase-old bug (`probe/status`'s nested CLI shape)
in the process.

## Context / Trigger
User pasted a design document (written by another assistant/source)
proposing the pipeline redesign. Rather than building it wholesale, the
proposal was evaluated against Frugal's actual data model first: which
stages have real backing data today, and which require new runner-level
instrumentation that doesn't exist. User confirmed with "begin" after
that assessment and the proposed phased sequence.

## Scope
**Included (step 1):**
- A persistent `RunBar` component (target, scope-lock status, circuit
  breaker, pass count, idle/in-flight indicator) shown across all Scout
  tabs.
- Scout's tab rail restructured into the pipeline order: Scope & target
  (unchanged, kept outside the numbered pipeline since it's
  configuration, not a stage) → 1. Coordinator (renamed from "Live
  cockpit," same `CockpitView` component) → 2. Evidence graph (unchanged
  `EvidenceView`, already built in Phase 3) → 3. Hypotheses (new) → 4.
  Report (renamed from "Incidents," same `IncidentsView` component).
- A new Stage 3 (`HypothesesView`) built as an **honest placeholder**: it
  explains exactly what doesn't exist yet (per-fact event streaming from
  the Coordinator, an LLM copilot grounded in the Evidence Graph, a
  dispatch-back-to-Coordinator round trip) and shows the one real,
  related dataset that does exist — Scout's open friction-signal queue
  (the same data IGM/Forge's Upgrade Queue consumes) — labeled for what
  it actually is, not fabricated as "AI-generated hypotheses about the
  target."
- A note added to the Coordinator view stating plainly that per-tool live
  lanes and a streamed terminal (the proposal's Stage 1 centerpiece)
  aren't wired, and why (the runner persists only aggregate outcomes per
  pass, not per-tool stdout as it happens).

**Excluded (deferred to later steps, not attempted this session):**
- Runner-level live-stdout streaming (`prober/adversarial_runner.py`
  instrumentation) — the prerequisite for real "Tool Lanes" and an
  xterm.js-style terminal pane.
- `fact_discovered` atomic-event emission from arsenal tools — the
  prerequisite for the Evidence Graph to grow live, node-by-node, during
  a running pass instead of showing post-hoc aggregate topology.
- The actual Hypothesis Engine (LLM copilot grounded in the graph, with
  a "Run Test" action that dispatches a new deterministic probe) — a new
  capability, not a reskin, and explicitly deferred per the plan
  discussed with the user before starting.

## Method
Evaluated each of the proposal's four stages against what Frugal's data
model already supports before writing any code — the same
backend-first-verification approach used in Phase 4: curled
`/scout/probe/status` and `/scout/evidence/graph` directly and compared
against the TypeScript types before touching the UI. That comparison is
what caught the `probe/status` nested-shape bug (see linked bug entry) —
it had been silently wrong since Phase 1 but only became visible once a
second view (`RunBar`) rendered the same fields next to the existing
`CockpitView` panel that had been masking it with `?? "—"` fallbacks.

Where the current architecture genuinely can't back a piece of the
proposal yet (live per-tool terminal, AI-grounded hypotheses), the
decision was to say so plainly in the UI rather than fabricate
placeholder data or a non-functional-looking stub — consistent with the
project's "plot the data you have" / honest-empty-state principle
applied to UI copy, not just charts.

## Decisions & Findings
- **Real bug found and fixed:** `GET /api/scout/probe/status` returned
  the CLI's raw `{"state": {...}, "open_upgrade_requests": [...]}`
  wrapper unflattened, while `ProbeStatus` and every consumer
  (`CockpitView`, the new `RunBar`) expected `pass_count`/`circuit_open`/
  `last_target` at the top level. This had been silently wrong since
  Phase 1 (`?? "—"` fallbacks hid it). Fixed by flattening `state` in the
  route. Full writeup:
  `SOFTWARE-ENGINEER/Backend_and_API/FRUGAL-2026-12-23-scout-probe-status-nested-state-shape.md`.
- Decided not to fake Stage 3 — the proposal's Hypothesis Engine
  fundamentally needs new backend state (a "next test" queue distinct
  from IGM's "code upgrade" queue) that doesn't exist. Reusing the
  open-upgrade-requests data with honest labeling was judged better than
  either skipping the tab or building a convincing-looking fake.
- Kept `ScopeView` as its own tab outside the numbered 1-4 pipeline
  rather than folding it into the Run Bar as the proposal's "Run Bar"
  concept implied — the scope allowlist editor (add host, view CIDRs/
  rate limits) is too detailed for a bar control, and splitting it out
  keeps the Run Bar itself slim as specified.

## Changes Made
- `web/src/components/RunBar.tsx` (new).
- `web/src/views/HypothesesView.tsx` (new).
- `web/src/views/CockpitView.tsx` — added the "not wired yet" note panel.
- `web/src/App.tsx` — pipeline-ordered tab labels, `RunBar` mounted below
  the Scout tab rail, `runBarRefresh` counter bumped on `probe_run`
  WebSocket events and on manual pass completion so the bar updates
  without a full page reload.
- `api/scout.py` — `probe_status()` now flattens the CLI's `state` key.

## Verification
- `npm run build` — clean.
- Headless-Chromium (Playwright, installed temporarily per the session's
  established pattern, removed afterward) screenshots of all four Scout
  tabs plus the Run Bar, confirming: the Coordinator tile values match
  the Run Bar's values (both reading the now-fixed `probe/status`
  flattened shape); the Evidence graph panel renders real chain topology
  (confirmed a false alarm on first attempt — an 800 ms wait was too
  short for the panel's fetch, not a real bug, verified by rerunning with
  a longer wait and network-request logging); the Hypotheses tab shows
  its honest placeholder copy plus 5 real friction signals; the Report
  tab (ex-Incidents) renders unchanged and correctly. Zero console
  errors throughout. Playwright uninstalled again afterward.

## Follow-ups / Deferred
- Step 2: instrument `prober/adversarial_runner.py` to stream per-tool
  stdout/stderr as it's produced (not just the final aggregate outcome),
  which both the live terminal pane and true per-pass "Tool Lanes" depend
  on. Explicitly the riskiest remaining piece (core-runner surgery),
  deferred until the user confirms they want it.
- Step 3: define and emit `fact_discovered` atomic events so the
  Evidence Graph can grow live during a running pass.
- Step 4: the actual Hypothesis Engine (LLM copilot + "Run Test"
  dispatch-back-to-Coordinator round trip).
- Not committed to git as of this report; see commit immediately
  following in the Frugal repo.

## References
- `SOFTWARE-ENGINEER/Backend_and_API/FRUGAL-2026-12-23-scout-probe-status-nested-state-shape.md`
- `Project_Memory/FRUGAL/MAIN.md`

---

**Completed By:** Claude (session with tinomupezeni)
**Duration:** One session, continuing directly from Phase 4.
