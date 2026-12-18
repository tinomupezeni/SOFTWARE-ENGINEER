# Dashboard auth used `?key=<api-key>` in the URL, leaking it into every access log line

**Date:** 2026-12-18
**Project:** FaultMesh
**Environment:** Development
**Severity:** High
**Status:** Resolved

## Summary
FaultMesh's dashboard (`/dashboard/`, `/dashboard/issues/{id}`) authenticated
every page via a plain `?key=<api-key>` query parameter. The same API key
that authorizes ingestion and the read API was carried in the URL —
meaning it landed in the server's own access logs, any reverse proxy's
access logs, browser history, and the `Referer` header of any outbound
link clicked from a dashboard page. This was a self-acknowledged gap: the
dashboard module's own docstring already flagged it ("Fine for local/dev
— replace before exposing beyond localhost").

## Symptoms
- No live incident — caught while working through FaultMesh's planned
  hardening list (dashboard auth was explicitly named as the next piece
  after the JS SDK and desktop-alerts work).
- Would have manifested as: the project's live API key sitting in plaintext
  in any log aggregator, reverse proxy, or browser history the moment the
  dashboard was exposed on a real host.

## Environment Details
- **Server/Host:** FaultMesh dashboard (FastAPI), `src/faultmesh/dashboard.py`
- **Services Affected:** `/dashboard/*` routes only — ingestion
  (`/v1/events`) and the JSON read API (`/v1/issues*`) already used a
  header (`X-API-Key`), not a query param, and were unaffected.
- **Related Components:** `src/faultmesh/templates/*.html` (every link
  threaded `?key={{ key }}` through the page)
- **Time First Observed:** 2026-12-18, planned hardening pass

## Investigation Steps

### 1. Initial Diagnosis
Read `dashboard.py`'s own docstring, which already named the exact gap:
temporary `?key=` auth, acceptable for local/dev only.

### 2. Root Cause Analysis
Confirmed the API key traveled in the URL on every page load and every
internal link (`issues.html`, `base.html` nav) rather than in a header or
cookie — the simplest possible auth to stand up first, never revisited.

### 3. Key Findings
- No session concept existed at all; `project_from_key` re-validated the
  raw API key against the DB/env mapping on every single request.
- The fix needed to preserve the one property that matters for a
  dashboard (a human browsing without re-entering credentials every click)
  while removing the key from anywhere a log line or `Referer` header
  could capture it.

## Root Cause
The dashboard's v0.1 auth was built as the fastest thing that worked
(reuse the exact same key-lookup as ingestion), with the security
trade-off already known and explicitly deferred rather than accidental.

## Prevention / Rule
**Guardrail:** `tests/test_read.py::test_dashboard_pages` now asserts
`"?key=" not in page.text` on the rendered issues page — a regression
that reintroduces the key into a URL/link fails CI directly, rather than
relying on someone noticing it in a log file later.

This closes the gap permanently because the test checks the actual
rendered HTML a browser receives, not just the auth dependency in
isolation — it would catch either the auth mechanism regressing *or* a
template accidentally re-adding `?key=` to a link.

## Solution

### Immediate Fix
Added `src/faultmesh/dashboard_auth.py`: a signed JWT (HS256, via the
already-required `python-jose`) session token carrying one claim
(`project`), with a configurable expiry (`session_max_age_seconds`,
default 7 days). `POST /dashboard/login` validates an API key the same
way ingestion does, then sets it as an httponly, `samesite=lax` cookie
(`fm_session`); `POST /dashboard/logout` clears it. Every dashboard route
now depends on `current_project` (reads/verifies the cookie) instead of
`project_from_key` (re-validated the raw key). All `?key=` references
removed from `base.html`/`issues.html`.

### Long-term Fix
`settings.secret_key` (signs the cookie) and `settings.cookie_secure`
(whether the cookie requires HTTPS) are both env-overridable — the
README now explicitly calls out that `SECRET_KEY` must be set to a real
random value and `COOKIE_SECURE` left at its `true` default before this
is exposed beyond localhost; `docker-compose.yml`'s local dev config
explicitly sets `COOKIE_SECURE=false` (plain http://) with a comment
warning not to do that in a real deployment.

## Prevention
- [x] Configuration changes needed — `secret_key`, `session_max_age_seconds`,
      `cookie_secure` settings added
- [x] Monitoring/alerts to add — not applicable (no deployment yet)
- [x] Documentation to update — README's "Dashboard" section rewritten
- [x] Code changes required — `dashboard.py`, new `dashboard_auth.py`,
      templates, `config.py`

## Related Issues
- Companion work from the previous session:
  `FAULTMESH-2026-12-17-ingestion-api-missing-cors.md` (same hardening
  pass, different gap).

## References
- `src/faultmesh/dashboard.py`, `src/faultmesh/dashboard_auth.py`,
  `src/faultmesh/config.py`, `tests/test_dashboard_auth.py`,
  `tests/test_read.py`

---

**Resolved By:** Claude (session work with tinomupezeni)
**Time to Resolution:** Same session as discovery
