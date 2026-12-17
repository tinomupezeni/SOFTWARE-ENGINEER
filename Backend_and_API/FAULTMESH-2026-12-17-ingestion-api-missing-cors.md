# Ingestion API had no CORS support, blocking the browser collector SDK entirely

**Date:** 2026-12-17
**Project:** FaultMesh
**Environment:** Development
**Severity:** High
**Status:** Resolved

## Summary
FaultMesh's ingestion API (`POST /v1/events`) had no CORS configuration at
all. This was invisible while the only collector was the Python SDK
(server-to-server, same-origin concerns don't apply), but it silently
blocked the new browser/JS collector SDK: any site other than
`faultmesh`'s own origin would have its preflight `OPTIONS` request
rejected and never get a chance to send the real `POST`.

## Symptoms
- No symptom yet observed in production — caught while building the JS/TS
  collector SDK (`sdk/js`), before it was ever deployed to a real site.
- Would have manifested as: browser console CORS errors
  ("No 'Access-Control-Allow-Origin' header..."), 100% silent event loss
  from every browser-based site (hbca.tech, tesc.zchpc.ac.zw, etc.), with
  the SDK's own non-blocking contract masking the failure from the host
  page (by design — it never throws).

## Environment Details
- **Server/Host:** FaultMesh ingestion API (FastAPI), `src/faultmesh/main.py`
- **Services Affected:** `POST /v1/events` and any future browser-facing
  FaultMesh endpoint
- **Related Components:** `sdk/js` (new browser collector SDK)
- **Time First Observed:** 2026-12-17, while scaffolding the JS SDK

## Investigation Steps

### 1. Initial Diagnosis
Building `sdk/js/src/client.ts` to POST JSON events from a browser context
raised the question of whether the ingestion API would even accept a
cross-origin request — checked `src/faultmesh/main.py` for any
`CORSMiddleware` registration.

### 2. Root Cause Analysis
```bash
grep -rn "cors\|CORS" src/ --include="*.py"   # no hits
```
Confirmed no CORS middleware existed anywhere in the FastAPI app.

### 3. Key Findings
- The Python SDK never needed this (server-to-server requests aren't
  subject to the browser's same-origin policy), so the gap was invisible
  until a browser-based collector was attempted.
- Auth for ingestion is already a bearer-style `X-API-Key` header, not
  cookies — so allowing any origin (`*`) doesn't weaken the actual access
  control; the API key is the real gate, same as GitHub's and Stripe's
  public ingestion endpoints.

## Root Cause
CORS was simply never configured, because the only consumer in existence
(the Python SDK) never exercised the browser's preflight/CORS path.

## Prevention / Rule
**Guardrail:** `tests/test_cors.py` asserts both a preflight `OPTIONS` and
a real (even auth-rejected) request to `/v1/events` carry
`access-control-allow-origin` — this runs with no live DB required, so it
can't be skipped the way the DB-backed read tests can, and it fails CI the
moment CORS config regresses.

This closes the gap permanently because the test doesn't depend on a real
browser or a deployed site to catch a regression — it fails on `pytest`
alone, before any site integration would ever surface it as a silent data
loss.

## Solution

### Immediate Fix
Added `cors_allow_origins` (default `"*"`) to `src/faultmesh/config.py`
and registered `starlette.middleware.cors.CORSMiddleware` in
`src/faultmesh/main.py`, allowing `POST`/`GET`/`OPTIONS` and the
`x-api-key`/`content-type` headers the collector SDKs send.

```python
app.add_middleware(
    CORSMiddleware,
    allow_origins=settings.cors_origins(),
    allow_methods=["POST", "GET", "OPTIONS"],
    allow_headers=["x-api-key", "content-type"],
)
```

### Long-term Fix
None needed beyond the above — `cors_allow_origins` is already
env-overridable (comma-separated allowlist) for anyone who later wants to
restrict it to a known set of sites instead of `*`.

## Prevention
- [x] Configuration changes needed — `cors_allow_origins` setting added
- [x] Documentation to update — README's new "Collector SDK (JS/TS)"
      section notes the default-open CORS policy and why it's safe
- [ ] Monitoring/alerts to add — not yet; no deployment exists to monitor
- [x] Code changes required — `main.py` + `config.py`

## Related Issues
- Companion work: `sdk/js` — new browser/Node collector SDK (no prior
  dev-log entry needed; it's new code, not a bug).

## References
- `src/faultmesh/main.py`, `src/faultmesh/config.py`, `tests/test_cors.py`

---

**Resolved By:** Claude (session work with tinomupezeni)
**Time to Resolution:** Same session as discovery
