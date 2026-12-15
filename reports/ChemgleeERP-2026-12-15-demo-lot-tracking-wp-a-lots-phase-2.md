# ChemgleeERP WP-A: lots phase 2 (ADR 0014) — closed the demo-tracking gap

**Date:** 2026-12-15
**Project:** ChemgleeERP
**Type:** Scope verification + small feature completion
**Status:** Completed

## Summary
The user asked to work through the ChemgleeERP backlog from ProjectFlow sequentially with TDD, starting with
WP-A's "Implement lots phase 2: expiry, FEFO picking, and recall genealogy (ADR 0014)". Investigation found that
almost everything ADR 0014 phase 2 and the later recall ADRs (0061, 0062) call for was already built and tested on
`experimental` (FEFO allocation, expiry enforcement, genealogy trace, quarantine/recall-check, a frontend recall
banner and contact log). The one real, still-open gap was that **the demo seed itself never created a single
lot** — both products ADR 0014 names as the project's lot-tracking example (`RM-LABSA`, `FG-BLC25`) stayed
`tracking="none"` through `seed_demo`, so the project's own demo data could never exercise or demonstrate the
recall question it was built to answer. Closed that gap with a TDD regression test and a small, surgical set of
demo-flow changes; found and fixed one unrelated pre-existing test bug while verifying.

## Context / Trigger
User request: "let's work on ChemgleeERP's pending ProjectFlow tasks sequentially with test cases for QA, following
TDD." WP-A was chosen as the starting work package; its first task is the lots-phase-2 ADR 0014 item.

## Scope
**Included:** verifying what ADR 0014's phase-2 acceptance criteria actually still needed, and closing the real gap
(demo lot tracking) with a failing-first test.
**Excluded, deliberately:**
- A dedicated frontend "Lots" list/trace page — investigated and genuinely still missing (zero lot-aware UI
  anywhere in `frontend/src/modules/inventory` or `modules/pos`), but out of scope for this pass since the
  backend genealogy, quarantine and recall-contact UI (ADR 0061/0062) already cover the actual recall workflow;
  a plain lot browser is a smaller, separable follow-up.
- Building a new "recall report" surface in `apps/reporting` — not needed: ADR 0061/0062 already deliver this
  (recall check, recall banner, contact log, `notifications.recall_open`), discovered only after the initial
  exploration (done against a stale local `main`, 217 commits behind `experimental`).

## Method
1. Read `Project_Memory/ChemgleeERP/MAIN.md` and ADR 0014 first (per the global and project CLAUDE.md rules).
2. Ran the full backend suite on local `main` to see real current state before assuming anything in the backlog
   was actually still TODO (ProjectFlow's own status can drift from the code).
3. Found the codebase already implements FEFO, expiry, genealogy trace and purchasing/sales/pos/manufacturing lot
   plumbing — all tested. Traced the one real remaining ADR 0014 phase-2 item ("demo tracking: seed_demo creates
   lots") by grepping `demo/*.py` for "lot" (zero hits).
4. **Critical correction:** discovered local `main` was 217 commits behind `origin/experimental` only after
   starting to design the fix — switched to `experimental` (per the project's own branching rule: work happens on
   `experimental`, not `main`) and re-verified the gap still existed there (it did; the recall UI work on
   `experimental` is a different ADR, 0061/0062, not demo seeding).
5. Wrote a failing test first (`demo/tests/test_seed_demo.py::_lots_trace_a_real_recall`), confirmed red, then
   implemented the minimal fix, confirmed green, then ran the full backend suite plus frontend
   typecheck/lint/build before committing.

## Decisions & Findings
- Used the existing, already-tested `assign_legacy_lot` migration path (ADR 0014's own documented approach for
  bringing existing stock under lot tracking) rather than inventing a new one — opening balances for `RM-LABSA`
  and `FG-BLC25` become each product's `LEGACY-<sku>` lot.
- The one manufacturing batch of `FG-BLC25` in the demo timeline runs *before* the new LABSA receipt (day 9 vs.
  day 13), so by FEFO it draws from the `LEGACY-RM-LABSA` lot, not the newly-received dated lot. This is still a
  fully valid recall trace (the question "who got product made from this LABSA lot" is answerable for the LEGACY
  lot too), so no reordering of the demo timeline was needed.
- Found, while running the full suite to verify, an unrelated pre-existing bug: a test helper function assumed it
  was the only test ever calling `effectiveness()` after `plant` fixture setup, which broke once a sibling test
  installed shifts first. Logged and fixed separately (own commit) — see the bug-log entry below.

## Changes Made
- `backend/demo/master.py`: `assign_opening_lots()`, called from `install_master_data` after
  `post_opening_balances`; imports `assign_legacy_lot`.
- `backend/demo/flows.py`: `produce()` and `schedule_mo()` take an optional output-lot payload; new `receive_po()`
  helper that names a lot (and expiry) per line when the sku requires it; wired the one `FG-BLC25` MO and the PO2
  `RM-LABSA` receipt to use them.
- `backend/demo/tests/test_seed_demo.py`: `_lots_trace_a_real_recall()` — asserts both products are
  `tracking="lot"`, the fresh bleach batch's lot traces upstream to a LABSA lot and downstream to a customer or
  the till.
- `backend/verification/test_business_cycle.py`: the oracle's own MO-produce and PO-receive calls for the
  now-lot-tracked products updated to pass a lot.
- `backend/apps/manufacturing/tests/test_effectiveness.py`: unrelated pre-existing bug fix (see bug log).
- Commits on `experimental`: `7e84a5c` (feature), `64a95d4` (bug fix), both pushed immediately.

## Verification
- `cd backend && lint-imports` — 29/29 kept.
- `cd backend && pytest -q` — full suite green on `experimental` (no `-k`, no skips beyond the pre-existing
  Hypothesis `s`-marked ones), both before isolating the fixes and after, run twice for consistency.
- `cd frontend && npm run typecheck && npm run lint` — clean (no frontend files touched this pass).
- TDD was followed in the strict sense for the one behaviour actually implemented: the new assertion was written
  and confirmed failing (`tracking == 'none'`) before any production code changed, then confirmed passing after.

## Follow-ups / Deferred
- A dedicated Inventory → Lots list/detail page in the frontend (list lots, filter by status/expiry, show the
  genealogy tree) — currently zero lot-aware UI exists outside the already-built recall banner/contact log. Not
  started this session; flagged for the next WP-A pass if the user wants it.
- POS frontend has no lot awareness at all (backend already supports it via FEFO default). Low priority given FEFO
  already picks correctly without operator input.
- `Project_Memory/ChemgleeERP/MAIN.md` and ADR 0014's own status line ("Phase 2 ... pending") should be updated to
  reflect that phase 2 is now complete in substance (tracked separately below).

## References
- ADR `0014-lots-and-batch-traceability.md`, ADR 0061/0062 (recall check, recall contact log).
- Bug log: `Backend_and_API/ChemgleeERP-2026-12-15-test-effectiveness-helper-reuse-bug.md`.
- `Project_Memory/ChemgleeERP/MAIN.md` (updated alongside this report).

---

**Completed By:** Claude (session with user)
**Duration:** ~1 session (backend investigation, TDD fix, full-suite verification twice — once per branch state)
