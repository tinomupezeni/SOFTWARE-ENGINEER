# CI never ran the Payments tests

**Date:** 2026-12-24
**Project:** HBEC
**Environment:** GitHub Actions, `restk-solutions/HBEC`
**Severity:** High
**Status:** Resolved (PR #191, on `master` via #192, `9ea019c8b`)

## Summary
`ci.yml` had no job for `PAYMENTS/`, so a change to payments got a green tick without a test running.

## Symptoms
- PR #190 changed mostly Payments code; "CI Success" and "Deployable" passed with no Payments job

## Environment Details
- **Server/Host:** GitHub-hosted runner
- **Services Affected:** Payments
- **Related Components:** `.github/workflows/ci.yml`
- **Time First Observed:** 2026-12-24

## Investigation Steps

### 1. Initial Diagnosis
Listed the jobs that ran on PR #190.

### 2. Root Cause Analysis
Searched `ci.yml` for Payments: no match.

### 3. Key Findings
- The path filter had no entry for `PAYMENTS/`, so nothing showed as skipped either.
- `ci.yml` says every image ships Python 3.11; Payments ships 3.12.

## Root Cause
Payments was never added to the CI workflow.

## Prevention / Rule
**Guardrail:** `payments-tests` in `ci.yml`, required by both merge gates (PR #191).

A skipped or missing job reads as a pass; check that a job exists for the service being changed.

## Solution

### Immediate Fix
Ran the Payments suite locally for #189 and #190.

### Long-term Fix
PR #191 adds the job, with Postgres for the promo code race tests.

## Related Issues
- `Backend_and_API/HBEC-2026-12-24-payments-reads-expired-records-after-commit.md`

## References
- https://github.com/restk-solutions/HBEC/pull/191
