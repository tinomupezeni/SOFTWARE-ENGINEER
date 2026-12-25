# Django DEBUG=True Enabled in Live Production and Staging Backends

**Date:** 2026-12-25
**Project:** TESC
**Environment:** Production & Staging (`tesc-prod`, `10.50.200.35`)
**Severity:** High
**Status:** Investigating

## Summary
Both live backend containers on `tesc-prod` (`backend-blue` serving production and `backend-green` serving staging) have `DEBUG=True` set in their runtime environment. As a result, bare `/api/` requests on both `https://tesc.zchpc.ac.zw/api/` and `https://tesc-staging.zchpc.ac.zw/api/` return Django's HTML technical 404 debug page exposing URLconf routes, and the production security-header block in `backend/core/settings.py` is bypassed.

## Symptoms
- `curl -i https://tesc.zchpc.ac.zw/api/` and `curl -i https://tesc-staging.zchpc.ac.zw/api/` return Django's full HTML debug 404 page (`<title>Page not found at /api/</title>`, debug styling and URL pattern dump).
- `docker exec backend-blue` and `docker exec backend-green` both print `DEBUG= True`.
- Unhandled 500 errors can leak full stack traces, local variables, and configuration details to unauthenticated clients.
- Production hardening under `if not DEBUG:` in `backend/core/settings.py` is disabled (`SESSION_COOKIE_SECURE`, `CSRF_COOKIE_SECURE`, `SECURE_BROWSER_XSS_FILTER`, `SECURE_CONTENT_TYPE_NOSNIFF`).

## Environment Details
- **Server/Host:** `tesc-prod` (`user-HVM-domU`, `10.50.200.35`)
- **Services Affected:** `backend-blue` (prod), `backend-green` (staging)
- **Related Components:** `/home/user/Documents/TESC-main/.env`, `backend/core/settings.py`, `docker-compose.bluegreen.yml`
- **Time First Observed:** 2026-12-25 15:22 CAT

## Investigation Steps

### 1. Initial Diagnosis
While probing `https://tesc-staging.zchpc.ac.zw/api/` and `https://tesc.zchpc.ac.zw/api/`, both returned Django's HTML debug 404 page instead of a minimal production 404 response.

### 2. Root Cause Analysis
After SSH access was restored, checked the runtime `DEBUG` environment variable directly in both colored backend containers.

```bash
curl -sS -i --max-time 10 https://tesc-staging.zchpc.ac.zw/api/ | head -n 25
curl -sS -i --max-time 10 https://tesc.zchpc.ac.zw/api/ | head -n 25
ssh tesc-prod 'docker exec backend-blue python3 -c "import os; print(\"blue DEBUG=\", os.getenv(\"DEBUG\"), \"DB_HOST=\", os.getenv(\"DB_HOST\"))"'
ssh tesc-prod 'docker exec backend-green python3 -c "import os; print(\"green DEBUG=\", os.getenv(\"DEBUG\"), \"DB_HOST=\", os.getenv(\"DB_HOST\"))"'
```

### 3. Key Findings
- `backend-blue` reports `DEBUG= True DB_HOST= db`.
- `backend-green` reports `DEBUG= True DB_HOST= db`.
- `backend/core/settings.py` defaults `DEBUG` to `'False'`, so `DEBUG=True` is being supplied explicitly via runtime `.env` loaded by `docker-compose.bluegreen.yml` (`env_file: [.env]`).
- Both `tesc.zchpc.ac.zw` and `tesc-staging.zchpc.ac.zw` are publicly accessible over HTTPS via CloudPanel, exposing the debug output externally.

## Root Cause
`DEBUG=True` is explicitly set in the runtime `.env` consumed by `backend-blue` and `backend-green` on `tesc-prod`. Neither `scripts/bluegreen-deploy.sh` nor `scripts/bluegreen-cutover.sh` checks that `DEBUG` is `False` before building or promoting a color.

## Prevention / Rule
**Guardrail:** Add a fail-closed assertion to `scripts/bluegreen-deploy.sh` and `scripts/bluegreen-cutover.sh` that inspects the target backend container's `DJANGO_DEBUG` / `settings.DEBUG` value and refuses deployment or cutover if `settings.DEBUG is True`.

An automated runtime gate in the deploy/cutover scripts guarantees a debug-enabled backend can never pass pre-cutover verification or receive public traffic regardless of `.env` drift.

## Solution

### Immediate Fix
Pending explicit user approval (no mutations performed during this audit):
1. Set `DEBUG=False` in `/home/user/Documents/TESC-main/.env` on `tesc-prod` (verifying `ALLOWED_HOSTS` covers all served domains and `CSRF_TRUSTED_ORIGINS` / cookie settings remain valid behind CloudPanel TLS termination).
2. Recreate the inactive color first, confirm `/api/` returns a non-debug 404 and real API endpoints + login work, then cut over and roll the second color.

### Long-term Fix
1. Add a `settings.DEBUG is False` assertion to `scripts/bluegreen-deploy.sh` and `scripts/bluegreen-cutover.sh`.
2. Add a watchdog check alerting if `https://tesc.zchpc.ac.zw/api/` or `https://tesc-staging.zchpc.ac.zw/api/` returns Django's debug page (`Page not found at /api/`).

## Prevention
- [ ] Set `DEBUG=False` in `tesc-prod` `.env` and roll both blue and green backends
- [ ] Verify HTTPS login/CSRF/session behavior after enabling `SESSION_COOKIE_SECURE` and `CSRF_COOKIE_SECURE` behind CloudPanel
- [ ] Add `settings.DEBUG` fail-closed check to `scripts/bluegreen-deploy.sh` and `scripts/bluegreen-cutover.sh`

## Related Issues
- `DevOps_and_Infrastructure/TESC-2026-11-07-health-check-contract-drift.md`

## References
- `backend/core/settings.py` (lines 53-77)
- `docker-compose.bluegreen.yml`
- `scripts/bluegreen-deploy.sh`, `scripts/bluegreen-cutover.sh`

---

**Resolved By:** Pending user approval (discovered by Antigravity)
**Time to Resolution:** Unresolved (open)
