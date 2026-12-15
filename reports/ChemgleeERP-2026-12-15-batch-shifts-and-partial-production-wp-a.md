# ChemgleeERP WP-A: batch shift tracking (day/night/overnight) and partial production output

**Date:** 2026-12-15
**Project:** ChemgleeERP
**Type:** Scope verification (no fix needed)
**Status:** Completed

## Summary
Fourth task of the ChemgleeERP ProjectFlow WP-A backlog. Unlike the three tasks before it, this one needed no
code or demo-data change at all: both halves of the task were already fully built, tested, and — on inspection —
already genuinely exercised by the existing demo data.

## Context / Trigger
Continuing the user's "work through the ChemgleeERP ProjectFlow backlog sequentially with TDD" request; WP-A's
fourth task per its stated order.

## Scope
Verify that shift tracking (day/night/overnight, ADR 0022 §7) and partial production output are both built, tested,
and exercised by the demo seed; close any gap found, the same way the three prior WP-A tasks did.

## Method
1. Confirmed shift tracking's domain/service/API layers are complete and thoroughly tested
   (`apps/manufacturing/domain/rules.py::shift_for`/`shift_window`, `services/shifts.py::install_default_shifts`/
   `resolve_shift`, and `apps/manufacturing/tests/test_batches_shifts_packing.py`'s shift tests, including a
   Hypothesis property test for the midnight-crossing production-date rule).
2. Confirmed partial production output was already closed out in the ADR 0015 task two tasks ago (the
   `STOCK:FG-FLP20` MO that stays `"progress"` with `produced_quantity=18` of 30, and
   `_partial_fulfilment_flows_exist`'s assertion on it) — nothing further needed here.
3. For shifts, wrote a test first (`_shifts_are_exercised`, asserting `/manufacturing/batches?shift=OVERNIGHT`
   returns at least one row) expecting it to fail, the same TDD pattern as the three prior tasks.
4. It did not fail. Investigated with a throwaway debug test reading `ProductionBatch` rows directly: `MO-0001`
   (the very first scheduled batch, `SO1`'s dishwashing-liquid MO) already carries `shift=OVERNIGHT`.

## Decisions & Findings
- The demo's simulated clock (`demo/clock.py::Clock.at`) is forward-only: a step scheduled at or before the
  previous moment is bumped forward by a minute. Across six weeks of closely-packed scheduling, this drift
  already pushes at least one production batch's actual recorded time past 22:00, so the OVERNIGHT shift (and its
  "production date = the date the shift started" rule) is already exercised by real, organically-produced data —
  not by any deliberate staging, and not something this task needed to add.
- Rather than leave this as an unverified accident (liable to silently regress if some earlier step's schedule
  ever tightened), added a regression test locking it in.
- No production bug was found this time — the one difference from the three prior WP-A tasks, each of which
  surfaced a real latent issue while closing a genuine demo-tracking gap.

## Changes Made
- `backend/demo/tests/test_seed_demo.py`: `_shifts_are_exercised()`, asserting a batch exists on OVERNIGHT via the
  API's own `shift` filter.
- Commit `865007a` on `experimental` (rebased once more onto concurrent upstream ADR 0109-0111 work, pushed as `0de8f04`).

## Verification
- `cd backend && lint-imports` — 29/29 kept.
- `cd backend && pytest -q` — full suite green, including `verification/`.
- `cd frontend && npm run typecheck && npm run lint` — clean (no frontend files touched).
- TDD: wrote `_shifts_are_exercised` expecting red; it was green on the first run, so investigated directly against
  the database to confirm the assertion was true for the right reason (a real OVERNIGHT batch, not a filtering
  bug in the test) before accepting the green result.

## Follow-ups / Deferred
- None. Both halves of this task — shift tracking and partial production — are complete, tested, and exercised.

## References
- ADR `0022-lots-phase-2-partial-fulfilment-packaging-shifts-and-the-manufacturing-ledger.md`, §7 (shifts).
- Prior tasks in this series: lots phase 2, partial fulfilment (ADR 0015 — where partial production was actually
  closed out), packaging/packing (ADR 0022 §8).

---

**Completed By:** Claude (session with user)
**Duration:** short — verification only, one small test addition, two rebases onto concurrent upstream work
