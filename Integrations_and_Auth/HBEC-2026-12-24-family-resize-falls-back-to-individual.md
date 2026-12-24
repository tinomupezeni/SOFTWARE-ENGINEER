# A family resize falls back to Individual when plans are unreadable

**Date:** 2026-12-24
**Project:** HBEC
**Environment:** `experimental` and `master` (`df4069357`); production not checked
**Severity:** High
**Status:** Investigating (fixed on `experimental` by PR #189; not on `master` or deployed)

## Summary
When Payments could not read Admin's family plans, resizing a family moved it to Individual. The student backend also ignored a refused resize.

## Symptoms
- Families who joined from 2026-10-17 may be on Individual and undercharged
- A failed resize left no log

## Environment Details
- **Server/Host:** none; found while testing locally
- **Services Affected:** Payments, student backend
- **Related Components:** `PAYMENTS/app/api/subscriptions.py`, `apps/accounts/parent_views.py`
- **Time First Observed:** 2026-12-24

## Investigation Steps

### 1. Initial Diagnosis
Found while building the owner's follow-up jobs from PR #179.

### 2. Root Cause Analysis
Reproduced with tests that fail without the fix.

### 3. Key Findings
- `resolve_family_tier` returns Individual when nothing matches, including when there are no plans to match.
- `_resize_family_plan` never looked at the response status.

## Root Cause
A missing configuration was treated as an answer.

## Prevention / Rule
**Guardrail:** `test_resize_is_refused_when_the_family_plans_cannot_be_read` in `PAYMENTS/tests/test_resize_subscription.py`.

It holds for every way the plans can be missing.

## Solution

### Immediate Fix
Payments answers 503 and leaves the plan alone; the student backend logs the refusal.

### Long-term Fix
Run `resync_family_plans` to correct existing families, after the owner agrees.

## Related Issues
- `reports/HBEC-2026-12-24-owner-jobs-family-plans-and-promo-limits.md`

## References
- https://github.com/restk-solutions/HBEC/pull/189
