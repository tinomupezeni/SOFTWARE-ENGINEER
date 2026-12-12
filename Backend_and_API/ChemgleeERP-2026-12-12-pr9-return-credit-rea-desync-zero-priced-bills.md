# REA Shadow Ledger Permanently Desyncs from Payables on Returns of Zero-Priced Bill Lines

**Date:** 2026-12-12
**Project:** ChemgleeERP
**Environment:** Development (pre-merge code review, PR #9)
**Severity:** High
**Status:** Resolved

## Summary
`return_to_supplier` (`backend/apps/purchasing/services/returns.py`) skips the vendor credit note (and its compensating `return_credit` REA correction event) for a bill line billed at exactly $0, since there is no vendor claim to credit — but it still counted that line's stale `rea_cleared_value` in `rea_total`, which is subtracted from `order.rea_purchase_value`. With no correction ever firing for that bill, the REA shadow ledger permanently diverged from payables while the GL stayed balanced.

## Symptoms
- `GET /api/v1/reporting/integrity-checks` fails with `REA: vendor claims = payables + received-not-billed` showing a nonzero claims figure while AP and received-not-billed are both zero.
- The GL (control accounts 2000/2010) still ties out, so the discrepancy is invisible to normal balance checks and surfaces only via the integrity endpoint or an audit.

## Environment Details
- **Related Components:** `backend/apps/purchasing/services/returns.py` (`return_to_supplier`)
- **Time First Observed:** 2026-12-12, during `/code-review high` of PR #9 ("Odoo comparison round 2, Chem-Glee brand UI and ZEST data")

## Investigation Steps

### 1. Initial Diagnosis
Code-review agent traced the return flow: for each bill-line slice, when `sub == ZERO` the code adds the stock-value share to `free_billed_stock` and never inserts the bill into the `bills` dict (so no credit note is ever created for it).

### 2. Root Cause Analysis
`cleared_b, rea_b = sum_money(p[3] for p in parts), sum_money(p[4] for p in parts)` summed REA value across **all** parts, including the `sub == ZERO` ones, and that `rea_b` fed `rea_total`, which is subtracted from `order.rea_purchase_value` unconditionally — regardless of whether a corresponding credit note (and its REA correction) was ever recorded.

### 3. Key Findings
- Confirmed by a reproduction: receive 100 units @ $1.00, bill all 100 at $0.00, then return 30 units for credit — the integrity check fails with a nonzero vendor-claims discrepancy while GL stays balanced.
- The bug only manifests for bill lines billed at $0 (free goods, promotional pricing, or a price correction already fully offset elsewhere).

## Root Cause
REA value from a zero-priced bill line was folded into `rea_total` unconditionally, but the mechanism that would normally cancel that exact value (a credit note's `return_credit` REA event) is structurally skipped whenever `sub == ZERO`, since `record_vendor_credit_note` has nothing to credit.

## Prevention / Rule
**Guardrail:** Any code path that adjusts a REA/claims total must only include a sub-component's value when every corresponding correction event for that sub-component is also guaranteed to fire in the same code path — never let the two tally against different conditions. A dedicated test asserting `assert_ties()` after a return involving zero-priced bill lines now guards this.

## Solution

### Immediate Fix
Tracked each zero-sub part's REA value separately (`free_rea`) and excluded it from `rea_b`/`rea_total` entirely, since no credit note or correction will ever offset it:
```python
cleared_b = sum_money(p[3] for p in parts)
rea_b = round_money(sum_money(p[4] for p in parts) - free_rea)
```

### Long-term Fix
Added `test_a_return_of_units_billed_at_zero_keeps_rea_tied_to_payables` to `backend/apps/purchasing/tests/test_returns.py`, which bills at `$0` then returns units and asserts `assert_ties()`.

## Prevention
- [x] Code changes applied
- [x] Regression test added

## Related Issues
- Reviewed and fixed as part of PR #9 (`ChemgleeERP` `experimental`, commit `8fff1d1`).

## References
- `ChemgleeERP` commit `8fff1d1` (`experimental`, merged to `main` via PR #9)

---

**Resolved By:** Claude Sonnet 5 (code review + fix)
**Time to Resolution:** ~20 minutes
