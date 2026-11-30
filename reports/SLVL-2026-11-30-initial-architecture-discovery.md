# THE SYSTEM (SLVL) — Initial Product & Architecture Discovery

**Date:** 2026-11-30
**Project:** SLVL (Solo Levelling / "THE SYSTEM")
**Type:** Architecture Decision / Scope Decision (discovery phase)
**Status:** Completed (discovery phase only — no implementation authorized)

## Summary
Ran the structured discovery phase for a new project, THE SYSTEM: a
real-world personal-development platform with RPG progression mechanics
inspired by Solo Leveling. Produced six design documents covering product
requirements, architecture, domain model, progression rules, roadmap, and
technical decisions. No code was written; this was explicitly scoped as
discovery only, per the assignment.

## Context / Trigger
Product owner issued an initial engineering assignment brief defining
product vision, philosophy, scope, proposed stack (Flutter / Spring Boot /
PostgreSQL / SQLite), and an explicit instruction not to implement the
full application yet — instead produce PRODUCT_REQUIREMENTS.md,
SYSTEM_ARCHITECTURE.md, DOMAIN_MODEL.md, PROGRESSION_RULES.md,
IMPLEMENTATION_ROADMAP.md, and TECHNICAL_DECISIONS.md.

## Scope
Included: repository inspection (found empty, no prior code or git repo),
all six required documents, git init of the project repo, and creation of
this project's `Project_Memory/SLVL/` per the global dev-log convention.
Excluded: any implementation, any final progression-rule constants (XP
curve, level formula, rank bands — all explicitly flagged
`[NEEDS APPROVAL]` rather than invented), any AI-provider integration.

## Method
Inspected the target directory first (confirmed empty, not a git repo).
Reviewed the SOFTWARE-ENGINEER repo's own conventions (index.md, README,
project-memory template, report template) before writing anything, per
the global logging rules. Then authored the six documents directly in
the project root, treating the product vision's ten non-negotiable
principles (determinism, auditability, AI-as-advisor-only, etc.) as hard
constraints on every design choice, and explicitly separating "mechanism
decisions" (not up for debate — e.g., immutable ledger, idempotency-key
dedup) from "numeric/content decisions" (flagged for product-owner
approval — e.g., XP curve constants, achievement list).

## Decisions & Findings
Key architectural decisions, with rationale in TECHNICAL_DECISIONS.md:
- Modular monolith (not microservices) for the backend, with boundaries
  enforced by an architecture test, not just convention (ADR-001).
- XP ledger (XPTransaction) and ProgressionEvent stream as the only
  authoritative numeric state; all cached fields (Player.currentLevel,
  PlayerAttribute.currentValue) are explicitly derived (ADR-002).
- AI-advisor module structurally isolated with zero repository access to
  progression/player write paths, so "AI never mutates stats" is testable,
  not just a code-review convention (ADR-003).
- Offline sync via idempotency-key outbox/batch-ingestion, not a general
  CRDT merge framework, with multi-device conflict resolution explicitly
  deferred rather than solved prematurely (ADR-004).
- Attributes modeled with estimated/current/confidence fields rather than
  a single formula-derived number, per the product vision's explicit
  rejection of false precision (ADR-005).
- Proposed stack (Flutter/Spring Boot/PostgreSQL/SQLite) reviewed and
  confirmed with no change recommended (ADR-006).

No bugs were found or fixed in this session (pre-code discovery phase),
so no separate bug-log entry applies.

## Changes Made
Created in `/home/shadowe/Projects/Solo Levelling/`:
PRODUCT_REQUIREMENTS.md, SYSTEM_ARCHITECTURE.md, DOMAIN_MODEL.md,
PROGRESSION_RULES.md, IMPLEMENTATION_ROADMAP.md, TECHNICAL_DECISIONS.md.
Initialized git repo and staged all files (no commit made pending
product-owner review). Created
`/home/shadowe/Projects/SOFTWARE-ENGINEER/Project_Memory/SLVL/` from the
template, with `MAIN.md` filled in.

## Verification
Documentation-only deliverable; verification consists of internal
consistency checks (domain model entities match what architecture and
progression-rules documents reference; roadmap milestones map 1:1 onto
MVP boundaries in the requirements doc). No automated tests apply yet —
M0 in the roadmap is the first milestone where CI/tests exist.

## Follow-ups / Deferred
- Product owner must resolve all `[NEEDS APPROVAL]` items in
  PROGRESSION_RULES.md (XP curve constants, level formula, rank bands,
  recalibration step size, achievement/title content list) before M2+
  can be implemented with real numbers.
- Product owner must decide the open questions summarized in the
  session's final response to the user (e.g., whether direct quest
  attribute-effects are needed alongside evidence-based recalibration).
- M0 (repo/CI/module skeleton) is proposed as the first implementation
  milestone but is NOT yet authorized to start.

## References
- Project docs: `/home/shadowe/Projects/Solo Levelling/*.md`
- `Project_Memory/SLVL/MAIN.md`

---

**Completed By:** Claude (Sonnet 5)
**Duration:** Single session, discovery phase only
