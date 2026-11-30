# SLVL (Solo Levelling / "THE SYSTEM") — Memory Index

**Last updated:** 2026-11-30
**Project repo:** /home/shadowe/Projects/Solo Levelling
**One-line what-it-is:** A personal life-progression platform that turns
real-world development into an RPG-like System (Solo Leveling-inspired):
deterministic XP/level/rank engine, quest system, attribute framework with
confidence-weighted recalibration, and an AI advisor that proposes but
never directly mutates progression.

Read this file first, every session, before touching the codebase. If
something here is stale or wrong, fix it in the same session you notice.

## What this project is
A Flutter (mobile) + Spring Boot (backend) + PostgreSQL/SQLite
(offline-first) application. The defining non-standard constraints: (1)
all progression math must be deterministic and derived from an immutable
XP ledger, never hand-mutated; (2) AI is advisory-only and architecturally
barred from writing progression state; (3) player attributes are modeled
with explicit confidence, not pretended precision.

## Current state
Discovery/design phase only. No code written yet. Six design documents
produced in the project repo root: PRODUCT_REQUIREMENTS.md,
SYSTEM_ARCHITECTURE.md, DOMAIN_MODEL.md, PROGRESSION_RULES.md,
IMPLEMENTATION_ROADMAP.md, TECHNICAL_DECISIONS.md. Git repo initialized,
no commits yet (pending product-owner review of the documents). M0
(foundations: repo/CI/module skeleton) is the first proposed milestone
and is NOT yet authorized to start.

## Map
- `architecture/` — see the project repo's SYSTEM_ARCHITECTURE.md for the
  full current design (modular monolith backend, clean-architecture
  Flutter client); this folder will hold durable architecture notes once
  code exists to describe.
- `decisions/` — see the project repo's TECHNICAL_DECISIONS.md (ADR-001
  through ADR-006) for the why behind modular monolith, ledger-as-truth,
  AI write-isolation, offline sync approach, attribute confidence
  modeling, and stack confirmation.
- `implementation/` — empty; populate once M0+ produces non-obvious
  mechanisms worth remembering.
- `prompts/significant-tasks.md` — record of the initial engineering
  assignment prompt (full product-vision brief) that produced the
  discovery-phase documents.
- `change-history/` — will get its first entry once M0 lands.

## Known gaps / don't trust this for
Everything numeric in PROGRESSION_RULES.md (XP curve constants, level
formula exponent, rank bands, recalibration step size) is explicitly
flagged `[NEEDS APPROVAL]` and unresolved — do not treat any number there
as final. No code exists yet, so there's nothing to "verify against code"
— it's all still at the proposal stage.

## Related
- Bug/issue log entries for this project: see `SOFTWARE-ENGINEER`
  technical-area folders, filename prefix `SLVL-`. None yet (pre-code).
- Reports: see `SOFTWARE-ENGINEER/reports/`, filename prefix `SLVL-`.
  See `reports/SLVL-2026-11-30-initial-architecture-discovery.md` for
  this discovery phase.
