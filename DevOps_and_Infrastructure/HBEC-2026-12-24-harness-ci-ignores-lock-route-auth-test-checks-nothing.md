# Harness CI ignores the lock file, so the route login test checks nothing

**Date:** 2026-12-24
**Project:** HBEC
**Environment:** GitHub Actions, `restk-solutions/HBEC`
**Severity:** High
**Status:** Resolved (PR #191, on `master` via #192, `9ea019c8b`)

## Summary
CI tested the harness on FastAPI 0.168.4 while production ships 0.128.0. On the newer version the test that every route needs a login looked at no routes and passed.

## Symptoms
- `test_the_public_list_names_only_routes_that_exist` failed on `experimental`: every public route was "missing"
- `test_every_route_authenticates_or_is_listed_public` passed without checking anything

## Environment Details
- **Server/Host:** GitHub-hosted runner
- **Services Affected:** Harness CI; production itself was not affected
- **Related Components:** `ci.yml`, `AGENTIC_HARNESS/requirements.lock`, `tests/api/test_every_route_authenticates.py`
- **Time First Observed:** 2026-12-24

## Investigation Steps

### 1. Initial Diagnosis
Read the failed Harness Tests log: 1 failed, 7746 passed.

### 2. Root Cause Analysis
Compared the versions in the CI log with the lock file.

### 3. Key Findings
- A four-line app on FastAPI 0.168.4 shows no `APIRoute` in `app.routes`; included routes sit inside an `_IncludedRouter`.
- Both tests pass on the locked version.

## Root Cause
CI ran `uv pip install -e ".[dev]"`, which reads only the ranges in `pyproject.toml`. The Dockerfile installs `requirements.lock`.

## Prevention / Rule
**Guardrail:** the three harness jobs in `ci.yml` install with `-c requirements.lock` (PR #191).

CI must test the versions the image ships. A test that loops over a list should also fail when the list is empty.

## Solution

### Immediate Fix
Constrained the CI install to the lock file.

### Long-term Fix
Before upgrading FastAPI, change the test to walk included routers.

## Related Issues
- `DevOps_and_Infrastructure/HBEC-2026-12-24-ci-unpinned-ruff-fails-old-code.md`

## References
- https://github.com/restk-solutions/HBEC/pull/191
