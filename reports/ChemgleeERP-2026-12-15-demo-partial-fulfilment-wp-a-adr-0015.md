# ChemgleeERP WP-A: partial deliveries, receipts and production (ADR 0015) — closed the demo-tracking gap

**Date:** 2026-12-15
**Project:** ChemgleeERP
**Type:** Scope verification + small feature completion
**Status:** Completed

## Summary
Second task of the ChemgleeERP ProjectFlow backlog, following the same pattern as the lots-phase-2 task before it:
ADR 0015 (partial deliveries, receipts, invoicing and production) was already fully implemented and unit-tested in
`apps/sales`, `apps/purchasing` and `apps/manufacturing` — FEFO-aware partial delivery, three-way receipt matching
with backorders, partial production batches, and "cents always close" N-part-equals-one-part tests all exist. The
one real gap, again, was the demo seed itself: in six weeks of simulated history, every delivery, receipt and
production batch had always been all-or-nothing. Closing that gap with TDD immediately surfaced a real, previously
invisible production bug in the sales-performance dashboard figure.

## Context / Trigger
Continuing the user's "work through the ChemgleeERP ProjectFlow backlog sequentially with TDD" request; this is
WP-A's second task per its stated order (partial fulfilment, after lots).

## Scope
**Included:** verifying ADR 0015's actual state in the code, then adding the one missing demo scenario per type
(sales, purchasing, manufacturing) with a failing-first test.
**Excluded:** no production code changes were planned going in — the one production fix (see bug log) was
discovered as a direct consequence of exercising the new scenario, not a separate initiative.

## Method
1. Read ADR 0015 and grepped `apps/sales`, `apps/purchasing`, `apps/manufacturing` test suites for existing partial/
   backorder/cents-tie coverage — found it extensive (`test_n_part_flow_equals_one_part_flow_in_the_gl_to_the_cent`,
   `test_n_part_receipts_equal_one_receipt_in_the_gl_to_the_cent`, waiting-delivery/backorder tests, etc.).
2. Grepped `demo/flows.py` for `backorder`/`partial` — zero hits beyond an unrelated POS short-cash case. Confirmed
   none of the seed's existing sales orders, purchase orders or manufacturing orders are ever left partially
   fulfilled.
3. Wrote a failing test first (`demo/tests/test_seed_demo.py::_partial_fulfilment_flows_exist`): asserts a sales
   order stays `partially_delivered`/`partially_invoiced`, a receipt has `backorder=True`, and a manufacturing order
   is `progress` with `produced_quantity > 0`. Confirmed red.
4. Implemented the minimal demo-flow additions (one new sales order, one new purchase order, one new manufacturing
   order — none touching any existing order, to avoid disturbing other assertions/timelines). Confirmed green.
5. Ran the full backend suite including `verification/` (the independent oracle) — this is what caught the real bug
   below; the demo-level integrity check alone would not have.

## Decisions & Findings
- Deliberately added **new** documents (SO9, PO7, a second FG-FLP20 MO) rather than splitting an existing order's
  delivery/invoice into two calls, after the first attempt (splitting SO3) risked disturbing `pay_invoice("SO3", ...)`
  at day 35, which assumes a single invoice per order. New, self-contained documents are safer to reason about and
  leave every existing assertion untouched.
- The new sales order (SO9) is **left** partially delivered/invoiced at the end of the run (no second delivery), on
  purpose — a scenario that resolves itself by the end of the seed wouldn't be observable by `_every_screen_has_data`
  or the oracle, which both inspect only the final state.
- **Real bug found:** `sales_performance()`'s backward-compatible `invoiced` figure summed `order.total` instead of
  the actual invoiced amount, overstating it by the uninvoiced remainder's value on SO9. This had been latent since
  ADR 0015 was built — it required an order invoiced for less than its total to ever be wrong, and no such order
  existed anywhere in the codebase (seed or tests) until this session. Filed and fixed separately — see the bug log.

## Changes Made
- `backend/demo/flows.py`: `deliver_partial()`, `receive_partial()` helpers; `produce()` gained `good_quantity`/
  `close` params. New SO9 (Meikles, FG-DWL25, 5 of 7 delivered and invoiced), PO7 (RM-SALT, 60 of 100 received,
  backorder), and a second `FG-FLP20` MO (18 of 30 produced, `close=False`).
- `backend/demo/tests/test_seed_demo.py`: `_partial_fulfilment_flows_exist()`.
- `backend/apps/sales/selectors/orders.py`: fixed `sales_performance()`'s `invoiced` figure (see bug log).
- `backend/apps/sales/tests/test_figures.py`: regression test for the fix.
- Commits on `experimental`: `9d70ee2` (bug fix, committed and pushed first so it stands alone), `599b8f7`
  (the demo feature that found it).

## Verification
- `cd backend && lint-imports` — 29/29 kept.
- `cd backend && pytest -q` — full suite green on `experimental`, including `verification/` (the independent
  oracle), run to completion after the fix.
- `cd frontend && npm run typecheck && npm run lint` — clean (no frontend files touched).
- TDD: `_partial_fulfilment_flows_exist` written and confirmed red before the demo-flow change; the sales-figures
  regression test added as part of the fix, confirmed it reproduces the oracle's $69.30 discrepancy conceptually
  (3-of-4-delivered-and-invoiced order) and passes after the fix.

## Follow-ups / Deferred
- None specific to this task. The broader frontend-lots-UI follow-up from the previous task (WP-A lots phase 2)
  still stands, unrelated to this one.

## References
- ADR `0015-partial-fulfilment.md`.
- Bug log: `Backend_and_API/ChemgleeERP-2026-12-15-sales-performance-invoiced-overstated-on-partial-invoice.md`.
- Prior task in this series: `reports/ChemgleeERP-2026-12-15-demo-lot-tracking-wp-a-lots-phase-2.md`.

---

**Completed By:** Claude (session with user)
**Duration:** ~1 session segment (code verification, TDD demo-flow change, full-suite run, bug investigation and fix)
