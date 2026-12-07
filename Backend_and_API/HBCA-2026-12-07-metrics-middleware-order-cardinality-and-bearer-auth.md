# `MetricsMiddleware` Registered Inside `CORSMiddleware`, Unbounded Method Label DoS, and Loose Bearer Parsing

**Date:** 2026-12-07
**Project:** HBCA
**Environment:** Development / Pre-merge (PR #16 / PR #13 `experimental`)
**Severity:** High
**Status:** Resolved

## Summary
PR #16 (`/metrics` observability) contained three defects: `MetricsMiddleware` was registered before `CORSMiddleware` (so it was not outermost and missed CORS preflights/overhead), raw HTTP methods were used directly as Prometheus labels (allowing unauthenticated cardinality DoS), and `/metrics` used `removeprefix("Bearer ")` which accepted raw tokens without the `Bearer ` prefix while rejecting lowercase `bearer `.

## Symptoms
- `OPTIONS` preflights never appeared in `hbca_http_requests_total` or `hbca_http_request_duration_seconds`.
- Arbitrary HTTP method strings (e.g., `curl -X RAND0001`) allocated unbounded Prometheus time series in process memory.
- `Authorization: <token>` (without `Bearer `) was accepted; RFC 9110 `Authorization: bearer <token>` was rejected with 401.

## Environment Details
- **Server/Host:** HBCA Backend (FastAPI / Starlette / Prometheus)
- **Services Affected:** `backend` (`app/main.py`, `app/metrics.py`)
- **Related Components:** `MetricsMiddleware`, `CORSMiddleware`, `GET /metrics`
- **Time First Observed:** 2026-12-07 (Principal Engineer code review of PR #16)

## Investigation Steps

### 1. Initial Diagnosis
Reviewed `git show 423ffb5` against `24. Code Review.md` (observability cardinality and auth boundaries).

### 2. Root Cause Analysis
Inspected `backend/app/main.py:131-149` and `backend/app/metrics.py:138-161`.

### 3. Key Findings
- Starlette's `app.add_middleware()` wraps LIFO; registering `MetricsMiddleware` at line 134 before `CORSMiddleware` at line 137 put `CORSMiddleware` outermost.
- `method = scope.get("method", "")` was passed raw to `HTTP_REQUESTS.labels(...)` and `HTTP_DURATION.labels(...)`.
- `(authorization or "").removeprefix("Bearer ")` silently returned the raw string when `"Bearer "` was missing.

## Root Cause
Middleware LIFO ordering oversight, missing label allowlist on untrusted HTTP method strings, and `str.removeprefix` used for HTTP auth scheme parsing.

## Prevention / Rule
**Guardrail:** Every Prometheus label derived from an external request (`method`, `route`, `status`) must be mapped through a finite allowlist (with `"OTHER"`/`"unmatched"` fallback), and HTTP `Authorization` headers must always be parsed via `scheme, _, creds = header.partition(" ")` with `scheme.lower() == "bearer"`, never `str.removeprefix`.

Both rules eliminate unbounded cardinality and auth-scheme bypasses by construction.

## Solution

### Immediate Fix
In commit `0ba1b6c` on `experimental`:
- Moved `app.add_middleware(MetricsMiddleware)` after `CORSMiddleware` in `backend/app/main.py`.
- Added `_KNOWN_METHODS` allowlist (`GET/POST/PUT/PATCH/DELETE/HEAD/OPTIONS` -> `"OTHER"`) in `backend/app/metrics.py`.
- Parsed `Authorization` scheme with `partition(" ")` and `scheme.lower() != "bearer"` in `backend/app/metrics.py`.

### Long-term Fix
Add negative integration tests for unknown HTTP methods (`OTHER` label) and missing/lowercase `Bearer` scheme on `/metrics`.

## Prevention
- [x] Code changes required (`backend/app/main.py`, `backend/app/metrics.py` in `0ba1b6c`)
- [ ] Add integration test assertions for `OPTIONS` metric capture and `OTHER` method bucketing

## Related Issues
- Report: `reports/HBCA-2026-12-07-pr13-and-pr15-23-code-review.md`

## References
- `restk-solutions/hbcaClassroom` PR #16, PR #13, commit `0ba1b6c`

---

**Resolved By:** Antigravity (code review)
**Time to Resolution:** ~15 minutes
