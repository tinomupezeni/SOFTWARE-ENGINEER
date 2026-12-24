# CI fails unchanged code because ruff is not pinned

**Date:** 2026-12-24
**Project:** HBEC
**Environment:** GitHub Actions, `restk-solutions/HBEC`
**Severity:** Medium
**Status:** Investigating (lines fixed in PRs #189 and #190; version pinned in PR #191, not merged)

## Summary
The first CI runs since 2026-10-05 failed at the lint step on two lines the PRs had not touched.

## Symptoms
- Student Backend: UP037, `apps/accounts/models.py:264`
- Admin Backend: UP017, `apps/system_settings/tests/test_system_errors.py:194`
- Migrations and tests were skipped, so CI said nothing about the change itself

## Environment Details
- **Server/Host:** GitHub-hosted runner
- **Services Affected:** CI for the student and Admin backends
- **Related Components:** `.github/workflows/ci.yml`, `.pre-commit-config.yaml`
- **Time First Observed:** 2026-12-24

## Investigation Steps

### 1. Initial Diagnosis
Read the failed job logs.

### 2. Root Cause Analysis
Compared how each job installs ruff.

### 3. Key Findings
- The student and Admin jobs install the latest ruff (0.17.8 that day).
- The Schools job and pre-commit pin 0.8.6, so a developer's hook passes what CI rejects.

## Root Cause
`pip install ... ruff` with no version in two CI jobs.

## Prevention / Rule
**Guardrail:** `RUFF_VERSION` in `ci.yml` (PR #191). Pre-commit still uses 0.8.6.

A new ruff release can otherwise fail any PR at any time.

## Solution

### Immediate Fix
Corrected the two lines.

### Long-term Fix
PR #191 pins 0.17.8 in the student, Admin and harness jobs.

## Related Issues
- None

## References
- https://github.com/restk-solutions/HBEC/actions/runs/51584608726
