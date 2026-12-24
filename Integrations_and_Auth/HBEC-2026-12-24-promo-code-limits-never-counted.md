# Promo code usage limits are never counted

**Date:** 2026-12-24
**Project:** HBEC
**Environment:** `experimental` and `master` (`df4069357`); production not checked
**Severity:** High
**Status:** Investigating (fixed on `experimental` by PR #190; not on `master` or deployed)

## Summary
Admin lets a code be limited, but nothing increased `usedCount`, so a limited code worked for everyone. A 100% code activates a plan without payment.

## Symptoms
- A code with a limit of 1 could be used by any number of users
- An invalid code was ignored and the full price charged without a word

## Environment Details
- **Server/Host:** none; found while testing locally
- **Services Affected:** Payments, Admin, student payment page
- **Related Components:** `PAYMENTS/app/services/promo_codes.py`, `PromoCodesEditor.tsx`, `PaymentPage.tsx`
- **Time First Observed:** 2026-12-24

## Investigation Steps

### 1. Initial Diagnosis
Found while building the owner's follow-up jobs from PR #179.

### 2. Root Cause Analysis
Reproduced with tests that fail without the fix.

### 3. Key Findings
- The count lived in Admin's settings, which Payments only reads.
- New codes started active at 100%.

## Root Cause
The check was written against a counter that no code maintained.

## Prevention / Rule
**Guardrail:** `tests/test_promo_codes_postgres.py`: 12 simultaneous users cannot pass the limit. It needs `PROMO_TEST_DATABASE_URL`.

SQLite allows one writer at a time, so only Postgres can show the race. Without the lock, 3 of its 4 tests fail.

## Solution

### Immediate Fix
Payments records each use in `promo_redemptions`, with a unique index per user and code and a lock per code.

### Long-term Fix
Give CI a Postgres for the Payments tests.

## Related Issues
- `reports/HBEC-2026-12-24-owner-jobs-family-plans-and-promo-limits.md`

## References
- https://github.com/restk-solutions/HBEC/pull/190
