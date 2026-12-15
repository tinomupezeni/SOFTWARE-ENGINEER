# ChemgleeERP WP-A: manufacturing ledger report per batch and MO (final WP-A task)

**Date:** 2026-12-15
**Project:** ChemgleeERP
**Type:** Scope verification (no fix needed)
**Status:** Completed

## Summary
Fifth and final task of the ChemgleeERP ProjectFlow WP-A backlog. Like the batch-shift task before it, this needed
no code or demo-data change: the manufacturing ledger (production cost per MO and batch, tied to the general
ledger) is fully built end to end — selector, two reporting API endpoints, and a complete frontend page — and
already has real, correctly-tied data across the whole six-week demo history.

## Context / Trigger
Final task of WP-A per the user's "work through the ChemgleeERP ProjectFlow backlog sequentially with TDD" request.
WP-A (lots, partial fulfilment, packaging/packing, shifts, manufacturing ledger) is now complete.

## Scope
Verify `apps/manufacturing/selectors/ledger.py::production_ledger` / `apps/reporting/selectors/manufacturing_ledger.py`
and their API endpoints (`/reporting/manufacturing-ledger`, `/reporting/manufacturing-ledger/<number>`) are built,
tested, and exercised by the demo with real, tying data; close any gap found.

## Method
1. Confirmed the full stack exists: `apps/manufacturing/selectors/ledger.py::production_ledger` (per-MO rows,
   per-batch rows, totals), `apps/reporting/selectors/manufacturing_ledger.py` (adds the GL ties and the
   cost-of-sales split), `apps/reporting/api/views.py::ManufacturingLedgerView`/`ManufacturingLedgerDetailView`,
   and a full frontend page (`frontend/src/modules/reporting/pages/ManufacturingLedgerPage.tsx`) — plus its own
   unit test, `apps/manufacturing/tests/test_batches_shifts_packing.py::test_manufacturing_ledger_ties_to_the_gl`.
2. Noticed `demo/tests/test_seed_demo.py`'s `_every_screen_has_data` never touched this endpoint.
3. Wrote a test first (`_manufacturing_ledger_has_real_data`): the report has rows and batches, every tie holds
   (`all_tie`), and `MO-0001`'s ledger-card drill-down has batches and journal entries. Expected it to fail,
   the same TDD pattern as every WP-A task so far.
4. It passed on the first run. The report already has real production for the whole period and every GL tie
   (1210, 5300, 5310, 5000) already holds — unsurprising, since every other WP-A task's demo-flow work (lots,
   partial production, packaging) has been posting through the same MO/batch/WIP machinery this report reads.

## Decisions & Findings
- No gap, no bug. Added the regression test anyway so this screen's real-data coverage is asserted rather than
  assumed, matching the pattern set by the batch-shift task.

## Changes Made
- `backend/demo/tests/test_seed_demo.py`: `_manufacturing_ledger_has_real_data()`.
- Commit `6e24fc8` on `experimental` (rebased once more onto concurrent upstream ADR 0112-0114 work — a ruff
  linter was added upstream during this session; `ruff check` passed clean on the new test with no changes
  needed), pushed as `e65abbc`.

## Verification
- `cd backend && lint-imports` — 29/29 kept.
- `cd backend && ruff check .` — clean (ruff landed on `experimental` from a concurrent session mid-WP-A; verified
  clean against it before pushing).
- `cd backend && pytest -q` — full suite green, including `verification/`.
- `cd frontend && npm run typecheck && npm run lint` — clean.

## Follow-ups / Deferred
- None for this task.
- **WP-A is now complete** across all five ProjectFlow tasks: lots phase 2 (ADR 0014), partial fulfilment
  (ADR 0015), packaging/packing (ADR 0022 §8), batch shifts and partial production (ADR 0022 §7, and ADR 0015),
  and the manufacturing ledger (ADR 0022 §9). Of the five, three (lots, partial fulfilment, packaging) needed a
  small, additive demo-flow fix plus surfaced one genuine latent production bug each; two (shifts, manufacturing
  ledger) needed only a confirming regression test.

## References
- ADR `0022-lots-phase-2-partial-fulfilment-packaging-shifts-and-the-manufacturing-ledger.md`, §9.
- Prior WP-A tasks: lots phase 2, partial fulfilment, packaging/packing, batch shifts.

---

**Completed By:** Claude (session with user)
**Duration:** short — verification only, one small test addition, one rebase onto concurrent upstream work
