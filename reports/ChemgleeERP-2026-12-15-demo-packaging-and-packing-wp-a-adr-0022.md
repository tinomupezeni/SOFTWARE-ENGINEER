# ChemgleeERP WP-A: unit-to-case packaging and bulk filling/packing flows (ADR 0022)

**Date:** 2026-12-15
**Project:** ChemgleeERP
**Type:** Scope verification + small feature completion
**Status:** Completed

## Summary
Third task of the ChemgleeERP ProjectFlow WP-A backlog, same pattern as the two before it: packaging (bottle →
case → pallet unit conversions) and packing BoMs (bulk + bottles/caps/cartons → packed units, run as an MO through
WIP on a dedicated PACK work centre) were already fully built and unit-tested
(`apps/inventory/tests/test_packaging.py`, the packing case inside
`apps/manufacturing/tests/test_batches_shifts_packing.py`). The real gap, again, was the demo: every finished good
was sold loose by the drum; nothing anywhere in six weeks of simulated history ever defined a packaging or ran a
packing MO. Closing that gap with TDD surfaced a real, previously latent bug in how the demo seeds unit-of-measure
categories.

## Context / Trigger
Continuing the user's "work through the ChemgleeERP ProjectFlow backlog sequentially with TDD" request; WP-A's
third task per its stated order (packaging, after lots and partial fulfilment).

## Scope
**Included:** verifying ADR 0022's packaging/packing state in the code, then adding a self-contained demo scenario
exercising both, with a failing-first test.
**Excluded:** no restructuring of the three existing finished goods' formulas (they still mix and fill in a single
step) — introducing a genuine bulk/pack split for them would touch every existing MO/test/history entry that
references them. Instead, a new, additive retail line was introduced that needs the split naturally.

## Method
1. Read ADR 0022 and grepped `apps/inventory`/`apps/manufacturing` test suites for packaging/packing coverage —
   found it thorough (`test_bottle_case_pallet_convert_exactly`, `test_packing_bulk_into_cases_through_wip`,
   Hypothesis properties for exact case/pallet breakdown).
2. Grepped `demo/catalogue.py` and `demo/flows.py` for `packaging`/`PACK`/`CS12`/`PAL` — only the `PACK` work
   centre's name existed; nothing used packaging or a `kind="packing"` BoM anywhere.
3. Considered splitting an existing finished good (e.g. `FG-DWL25`) into bulk + pack stages, but this would touch
   every existing MO, batch and sales flow that already references it across six weeks of story — too invasive for
   a demo-tracking fix. Instead added a new, self-contained retail SKU.
4. Wrote a failing test first (`demo/tests/test_seed_demo.py::_packaging_and_packing_are_exercised`): asserts a
   product has a `CS12` case packaging, an approved `kind="packing"` BoM, and a packing MO that actually produced
   cases. Confirmed red.
5. Added `BK-DWL` (bulk dishwashing liquid, same chemistry as `FG-DWL25` scaled per litre, a normal `kind="production"`
   BoM) and `FG-DWL750` (750 mL retail bottles, a `CS12` case packaging, a `kind="packing"` BoM consuming bulk +
   bottle + cap + carton). Defined the packaging and BoM on day 1 (BoM approved by a second person — the GM — per
   ADR 0039's maker-checker rule); ran one batch of bulk and one packing MO on day 36.
6. Ran the full backend suite including `verification/` — this caught the real bug below, same as the ADR 0015 task.

## Decisions & Findings
- `install_demo_master_data` (used for every existing finished-good BoM) always installs `kind="production"`; a
  `kind="packing"` BoM has no such shortcut, so `Flow.packing_bom` defines and approves it directly over the
  manufacturing HTTP API, mirroring how `Flow.receive_partial` etc. already call the API directly for things the
  bulk installer doesn't support.
- **Real bug found:** `unit_for_code()` silently creates any never-seen unit code as a non-convertible
  `category="other"` row. The demo never called the idempotent, public `install_standard_units()`, so whether
  `pc`/`kg`/`L` ended up with their real categories depended on migration timing rather than being guaranteed —
  invisible until the first packaging definition in the demo's history (this task's `FG-DWL750`). Fixed in its own
  commit, ahead of the packaging feature commit. Filed separately — see the bug log.
- Concurrent work landed on `experimental` from other sessions during this task (ADR 0102–0109: documents craft,
  home dashboard, win-rate statistics, a project-guard hook). Rebased cleanly twice, re-ran the full suite plus the
  targeted sales/demo/verification tests after each rebase before pushing — no conflicts, no regressions from
  either side.

## Changes Made
- `backend/demo/master.py`: call `install_standard_units()` before creating any product (bug fix, own commit).
- `backend/demo/catalogue.py`: `RM-BOT750`, `RM-CAP38`, `RM-CTN12` (packaging raw materials), `BK-DWL` (bulk,
  production BoM scaled per litre from `FG-DWL25`'s formula), `FG-DWL750` (750 mL retail bottles); `PACKAGINGS` and
  `PACKING_BOMS` tables; opening stock for the new raw materials.
- `backend/demo/flows.py`: `define_packaging`, `packing_bom` helpers; `make_to_stock` gained an optional `uom`
  param (for ordering a packing MO in cases); day-1 setup calls; day-36 bulk-production + packing-MO flow.
- `backend/demo/tests/test_seed_demo.py`: `_packaging_and_packing_are_exercised()`.
- Commits on `experimental`: `799211c` (units bug fix), `b88f5a5` (the packaging/packing demo feature, after two
  rebases onto concurrent upstream work).

## Verification
- `cd backend && lint-imports` — 29/29 kept.
- `cd backend && pytest -q` — full suite green on `experimental`, including `verification/` (the independent
  oracle), re-run after each of two rebases onto concurrently-pushed upstream commits.
- `cd frontend && npm run typecheck && npm run lint` — clean (no frontend files touched).
- TDD: `_packaging_and_packing_are_exercised` written and confirmed red before the demo-flow change; iterated
  through two real response-shape mistakes in the test itself (the packaging row's field is `uom` not `code`, and
  its `quantity` serializes as `"12.000"` not `"12"`) before landing on the real, pre-existing `uom_not_convertible`
  bug, which was unrelated to the test and required the `install_standard_units()` fix.

## Follow-ups / Deferred
- The existing three finished goods (`FG-DWL25`, `FG-FLP20`, `FG-BLC25`) still mix and fill in one step rather than
  a genuine bulk/pack split — left as-is; only the new `BK-DWL`/`FG-DWL750` line demonstrates the two-stage flow.
  Splitting the existing ones would be a larger, separate piece of work (touches every MO/test/history entry that
  references them) if ever wanted.
- No pallet-level (`PAL`) packaging was added to the demo — only `CS12`. `test_bottle_case_pallet_convert_exactly`
  already covers pallet-of-cases conversion at the unit level; the demo didn't need both tiers to prove the feature
  is exercised.

## References
- ADR `0022-lots-phase-2-partial-fulfilment-packaging-shifts-and-the-manufacturing-ledger.md`.
- Bug log: `Backend_and_API/ChemgleeERP-2026-12-15-demo-units-seeded-as-non-convertible-other-category.md`.
- Prior tasks in this series: `reports/ChemgleeERP-2026-12-15-demo-lot-tracking-wp-a-lots-phase-2.md`,
  `reports/ChemgleeERP-2026-12-15-demo-partial-fulfilment-wp-a-adr-0015.md`.

---

**Completed By:** Claude (session with user)
**Duration:** ~1 session segment (code verification, TDD demo-flow change, two rebases onto concurrent upstream
work, full-suite re-runs, bug investigation and fix)
