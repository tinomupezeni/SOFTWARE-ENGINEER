# Payments crashes reading a record after its commit

**Date:** 2026-12-24
**Project:** HBEC
**Environment:** `experimental` and `master` (`df4069357`); production not checked
**Severity:** Critical
**Status:** Investigating (fixed on `experimental` by PR #190; not on `master` or deployed)

## Summary
Three payment paths read a database record after `commit()`, which raises `MissingGreenlet` in async SQLAlchemy. No Paynow payment could start.

## Symptoms
- Starting a Paynow payment: 400 "greenlet_spawn has not been called", before Paynow was contacted
- A 100% promo code: the plan was activated, then a 500, and the student backend was not told
- A status check that saw a Paynow payment paid first: saved as paid, plan not activated, later webhooks skipped it

## Environment Details
- **Server/Host:** none; found while testing locally
- **Services Affected:** Payments
- **Related Components:** `app/services/paynow.py`, `app/api/payments.py`
- **Time First Observed:** 2026-12-24

## Investigation Steps

### 1. Initial Diagnosis
Found while building the owner's follow-up jobs from PR #179.

### 2. Root Cause Analysis
Reproduced with tests that fail without the fix.

### 3. Key Findings
- `commit()` expires every attribute, and reading one again needs a query a plain attribute access cannot make.
- `resize_subscription`, `cancel_subscription` and the ZB gateway had each been fixed for this separately.
- No test started a Paynow payment through the API with the gateway code running.

## Root Cause
Attributes read after `commit()` with the default `expire_on_commit=True`.

## Prevention / Rule
**Guardrail:** `tests/test_promo_codes.py` runs initiate, webhook and status poll through the API with only the Paynow SDK faked.

Mocking the gateway method, as the older tests did, hides this whole class of fault.

## Solution

### Immediate Fix
Values are read before the commit, or the record is refreshed. The status poll now saves the payment and its plan together.

### Long-term Fix
Consider `expire_on_commit=False` for the Payments session.

## Related Issues
- `reports/HBEC-2026-12-24-owner-jobs-family-plans-and-promo-limits.md`

## References
- https://github.com/restk-solutions/HBEC/pull/190
