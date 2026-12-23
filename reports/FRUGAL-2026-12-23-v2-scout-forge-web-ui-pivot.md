# Frugal v2: Pivot from TUI to Local-First Web UI, Split into Scout + Forge

**Date:** 2026-12-23
**Project:** Frugal
**Type:** Architecture Decision / Scope Decision
**Status:** Completed (decision + Phase 1 scaffolding started)

## Summary
Accepted a product-direction pivot for Frugal v2: move the primary operator
interface from the existing Textual/curses TUI to a local-first web UI
(FastAPI backend + React/TS frontend), and split the product into two
explicit modes — **Scout** (offensive probing, evidence graph, incident
reporting — wraps the existing `prober`/`arsenal`/`reporter` stack) and
**Forge** (sandboxed self-improvement — wraps the existing
`igm`/`iem`/`deploy_actor` stack). The backend API becomes the single
trust boundary; neither the web UI nor any AI agent can write `live.py`,
bypass `scope.py`, or mark an upgrade approved.

## Context / Trigger
User supplied a pasted product document (market analysis of the 2026
autonomous-pentesting landscape — XBOW, Horizon3 NodeZero, Pentera,
Strix, CAI, PentAGI, etc. — and reference to OWASP APTS v0.1.0) arguing
that a TUI breaks down once evidence needs multi-tool graphs, diffing,
and side-by-side upgrade review, and proposing Scout/Forge as a clean
split of Frugal's existing architecture. User explicitly accepted this as
plan and asked to proceed with (a) logging the decision and (b) starting
Phase 1 (decouple core into `scout/`/`forge/`, thin FastAPI wrapper with
WebSocket event streaming).

Note: the market-landscape claims in the source document (competitor
specifics, OWASP APTS v0.1.0 requirement count, pricing figures) were not
independently verified by the assistant before this report — they are
recorded here as the stated rationale for the pivot, not as confirmed
facts.

## Scope
Included: accepting the architectural direction; starting the
backend decoupling (Scout/Forge namespace split, FastAPI wrapper).
Excluded from this session: building the React/TS frontend itself,
WebSocket event streaming wiring, SQLite/JSONL run-artifact schema design
— these are later Phase 1/2 items tracked as follow-ups below.

This pivot does not throw away the existing TUI work (Textual app,
Braille graph, CB recovery, etc., all logged in prior reports/memory as
of 2026-12-21) — that code remains as the current operator surface until
the new web UI reaches parity, per the phased roadmap.

## Method
Accepted the user's product document as the plan without re-deriving it,
per explicit instruction. Cross-checked the proposed Scout/Forge split
against the actual current repo layout (`prober/`, `arsenal/`,
`reporter/` -> Scout; `igm/`, `iem/`, `deploy_actor/` -> Forge;
`scope.py` as the shared trust-boundary gate) to confirm the split maps
cleanly onto existing code rather than requiring a rewrite.

## Decisions & Findings
- Operator surface moves from TUI to local web UI (FastAPI + React/TS),
  phased in behind the existing CLI/TUI, not a hard cutover.
- Product splits into two named modes: **Scout** (offense/evidence/report)
  and **Forge** (evolution/evaluation/deploy), mirroring the existing
  module boundaries almost 1:1.
- Trust boundary is reaffirmed and tightened: the backend API, not the UI
  or any AI agent, is the sole place that can touch `scope.py` enforcement,
  write `live.py`, or record a human-approval record — same invariant the
  CLI already enforced, just restated as a backend contract ahead of a
  multi-surface (web + CLI) client model.
- Storage choice for the web UI: SQLite + JSONL per-run artifacts first;
  Postgres role separation deferred (this matches the project's existing
  documented limitation that separation of duties is enforced by
  script/file boundaries, not DB grants).
- Explicit non-goals carried forward: no unattended autonomous
  exploitation of third-party targets, no OpenVAS feed bloat, no required
  cloud/SaaS backend.

## Changes Made
- This report.
- `Project_Memory/FRUGAL/MAIN.md` updated with the v2 direction (see repo
  memory file).
- Phase 1 backend scaffolding: `scout/` and `forge/` package split and a
  thin FastAPI wrapper exposing the existing CLI-backed functionality —
  see commit(s) on `main` from this session for exact file list.

## Verification
Not yet run against a live target through the new API surface — this
session covers the decision plus initial scaffolding only. Phase 1 is not
complete until every existing CLI command (`target`, `arsenal`, `probe`,
`incidents`, `upgrades`, `approve`, `deploy`, `rollback`) has an
equivalent FastAPI route proven against the same checks the CLI already
passes (fail-closed scope, integrity gate, human-approval gate).

## Follow-ups / Deferred
- Finish Phase 1: WebSocket event streaming of `events.jsonl` / live probe
  heartbeats; per-probe structured JSONL artifacts so the UI never scrapes
  terminal text.
- Phase 2: Scout web UI (Targets & Scope, Live Run Cockpit, Evidence
  Explorer, Incident Report Viewer), on-demand AI copilot panel wired to
  local coding agents.
- Phase 3: Evidence Graph multi-tool chaining; verified-only reporting
  (deterministic replay before `Confirmed`).
- Phase 4: Forge web UI (Upgrade Queue, Candidate Diff Viewer, IEM
  Scorecard, dual-gated deploy/rollback controls).
- Independently verify the market-landscape claims in the source document
  if they ever become load-bearing for a specific technical decision
  (e.g. before citing OWASP APTS v0.1.0 requirements as a compliance
  target).

## References
- Prior reports: `FRUGAL-2026-11-17-v1-architecture-and-igm-iem-scoping.md`,
  `FRUGAL-2026-11-17-v1-deploy-actor-human-approval-gate.md`,
  `FRUGAL-2026-12-21-decluttered-findings-first-tui.md` (the TUI direction
  this pivot moves away from as primary operator surface).
- `Project_Memory/FRUGAL/MAIN.md`.
- Repo: `ARCHITECTURE.md`, `Docs/Research V1.md`, `Docs/DECISIONS_LOG.md`,
  `Docs/IGM-IEM-SPEC.md`.

---

**Completed By:** tinomupezeni (via Claude Sonnet 5)
**Duration:** single session
