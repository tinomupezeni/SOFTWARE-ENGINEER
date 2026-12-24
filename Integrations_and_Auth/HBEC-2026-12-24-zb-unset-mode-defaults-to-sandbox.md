# ZB defaults to its sandbox when no gateway mode is saved

**Date:** 2026-12-24
**Project:** HBEC
**Environment:** Pre-production (release PR #187, `experimental`)
**Severity:** High
**Status:** Resolved (PR #188, merged to `master` 2026-12-24 as `df4069357`; not yet deployed)

## Summary
With `zbMode` unset, Payments used ZB's sandbox both to start a payment and to confirm a paid webhook. A sandbox confirmation then activated a real plan.

## Symptoms
- None in production. In a test, a sandbox-confirmed webhook activated a subscription with no mode saved.

## Environment Details
- **Server/Host:** none; found in review, before deploy
- **Services Affected:** Payments
- **Related Components:** `PAYMENTS/app/api/payments.py`, `PAYMENTS/app/services/zb.py`
- **Time First Observed:** 2026-12-24, second review of PR #187

## Investigation Steps

### 1. Initial Diagnosis
Read the release code against guide 24 (Code Review).

### 2. Root Cause Analysis
Wrote regression tests and confirmed they failed before the fix.

### 3. Key Findings
- `require_sandbox_mode` already treated an unset mode as closed; these two calls did not.
- This release makes an unset mode explicit: the Admin form is now blank until someone chooses.
- Exploiting it also needs ZB enabled and keys its sandbox accepts.

## Root Cause
`config.get("zbMode", "sandbox")` failed open.

## Prevention / Rule
**Guardrail:** `TestZbModeMustBeChosen` in `PAYMENTS/tests/test_zb_security.py`: unset, blank and unknown modes must start and confirm nothing.

It covers both places that choose a ZB endpoint.

## Solution

### Immediate Fix
Both calls now refuse any mode except `production` or `sandbox`.

### Long-term Fix
None needed beyond the tests.

## Related Issues
- None

## References
- https://github.com/Rest-creator/HBEC/pull/187
- https://github.com/Rest-creator/HBEC/pull/188
