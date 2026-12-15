# Sales-performance "invoiced" overstated by the uninvoiced remainder on a partial invoice

**Date:** 2026-12-15
**Project:** ChemgleeERP
**Environment:** Development (backend)
**Severity:** Medium
**Status:** Resolved

## Summary
`apps/sales/selectors/orders.py::sales_performance()`'s backward-compatible `row["invoiced"]` figure added the
**whole order total** to a salesperson's invoiced figure as soon as the order had any invoice at all
(`if order.invoice_id: row["invoiced"] += order.total`), instead of the actual invoiced amount. Every order the
project had ever invoiced, in the demo seed and in every test, was invoiced in one shot after full delivery, so
`order.total == the real invoiced amount` always held and masked the bug. It surfaced the moment a genuinely
partially-delivered, partially-invoiced order existed: `row["invoiced"]` was too high by exactly the value of the
still-undelivered/uninvoiced remainder.

## Symptoms
- The independent verification oracle (`verification/test_seed.py::test_seeded_six_weeks_agree_with_the_oracle_to_the_cent`)
  failed: `dashboard[grace/sales].invoiced: oracle 111894.90 != system 111964.20` and the same $69.30 gap on
  `kuda/sales`. $69.30 is exactly 2 of the 7 ordered units of FG-DWL25 (the uninvoiced remainder) at $30 × 1.155 VAT.

## Investigation Steps

### 1. Initial Diagnosis
Ran the full backend test suite (including `verification/`) while adding ADR 0015's partial-delivery/partial-invoice
demo scenario (WP-A backlog item); this was the only failure, and only after the new partially-invoiced order
existed.

### 2. Root Cause Analysis
Compared the oracle's own per-salesperson "invoiced" computation (`verification/checks.py`, sums real invoice
document totals from `w.invoices`) against the production selector. The oracle computes it correctly from the
actual invoice; the selector special-cased the deprecated "compatibility" key to just add `order.total`.

### 3. Key Findings
- The same function already computes the correct value (`invoiced_incl_vat`, from `invoices_for_origin(order.number)`)
  two lines below the buggy line — it was simply not reused for the compatibility key.
- `apps/sales/tests/test_figures.py`'s existing coverage only ever invoiced orders in full, so it never exercised
  the partial case.

## Root Cause
A backward-compatibility figure used the order's total instead of the sum of its actual invoice documents, which
is only equivalent when the order was invoiced in exactly one shot covering everything — true until ADR 0015's
partial invoicing made that assumption false.

## Prevention / Rule
**Guardrail:** any dashboard/reporting figure computed "per order" rather than "per invoice/delivery/receipt
document" is suspect wherever ADR 0015 (partial fulfilment) applies — prefer summing the actual documents (which
the partial-fulfilment code already produces) over a derived total on the order header.

## Solution

### Immediate Fix
`apps/sales/selectors/orders.py::sales_performance()`: replaced `row["invoiced"] += order.total` with a sum of
real invoice (`kind == "out"`) document totals from the same `invoices_for_origin(order.number)` loop already used
for `invoiced_incl_vat`/`credited_incl_vat` — one loop now does both.

```bash
cd backend && pytest apps/sales/tests/test_figures.py verification/test_seed.py demo/tests/test_seed_demo.py -q
cd backend && pytest -q   # full suite green
```

### Long-term Fix
None further needed; the fix reuses an existing, already-correct computation.

## Prevention
- [ ] Configuration changes needed — none
- [ ] Monitoring/alerts to add — none
- [ ] Documentation to update — none
- [x] Code changes required — done (see Immediate Fix); added
      `test_invoiced_is_the_actual_invoiced_amount_not_the_whole_order_once_partly_invoiced` regression test.

## Related Issues
Found while implementing the WP-A ADR 0015 (partial fulfilment) demo scenario — see
`reports/ChemgleeERP-2026-12-15-demo-partial-fulfilment-wp-a-adr-0015.md`.

## References
- `backend/apps/sales/selectors/orders.py`
- `backend/apps/sales/tests/test_figures.py`
- ADR 0015 (partial deliveries, receipts, invoicing and production)
- ADR 0021 (dashboards review #4, the original "invoiced" figure this one is kept compatible with)

---

**Resolved By:** Claude (session with user)
**Time to Resolution:** ~30 minutes once the oracle flagged it
