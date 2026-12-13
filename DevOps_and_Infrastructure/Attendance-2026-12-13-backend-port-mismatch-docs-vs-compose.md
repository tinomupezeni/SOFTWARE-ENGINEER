# Backend port mismatch: README/docs said :8000, docker-compose + mobile app actually use :8010

**Date:** 2026-12-13
**Project:** Attendance (Verified Attendance Platform)
**Environment:** Development
**Severity:** Low
**Status:** Resolved

## Summary
`docker-compose.yml` maps the backend container's port 8000 to host port
8010 (`"8010:8000"`), and the Flutter mobile app's hardcoded base URL
(`mobile/lib/services/api_service.dart`) already targets `:8010` — but
`README.md`'s quick-start `curl` commands, and the HikVision integration
doc added earlier this session, pointed at `localhost:8000`. Anyone
following the README's own quick-start after a fresh `docker compose up`
would get connection-refused.

## Symptoms
- `curl http://localhost:8000/health` after `docker compose up -d --build`
  fails to connect, despite the backend container being healthy.
- Discovered while wiring the admin dashboard to the live API: picking a
  `VITE_API_BASE_URL` default required knowing which port was actually
  authoritative, and the two sources in the repo (README vs.
  docker-compose+mobile) disagreed.

## Environment Details
- **Server/Host:** Local Docker Compose dev environment
- **Services Affected:** `backend` (FastAPI), consumers of its
  documented URL (admin dashboard setup instructions, HikVision terminal
  setup instructions)
- **Related Components:** `docker-compose.yml`, `README.md`,
  `docs/integrations/hikvision-fingerprint-terminals.md`,
  `mobile/lib/services/api_service.dart`
- **Time First Observed:** 2026-12-13, while wiring `admin/` to the
  backend

## Investigation Steps

### 1. Initial Diagnosis
Needed to pick a default API base URL for the new frontend's
`VITE_API_BASE_URL`. Checked the README's own quick-start instructions
first, which said `:8000`.

### 2. Root Cause Analysis
Cross-checked every place in the repo that names a backend port:

```bash
grep -rn "8010\|localhost:8000" --include="*.md" --include="*.yml" --include="*.sh" .
```

### 3. Key Findings
- `docker-compose.yml:32`: `"8010:8000"` (host:container).
- `mobile/lib/services/api_service.dart:5`: hardcoded
  `http://192.168.60.227:8010` — the mobile app was already built
  against the correct host-mapped port.
- `README.md:21-22`: `curl http://localhost:8000/...` — wrong, this is
  the *container's* internal port, not reachable directly from the host
  under this compose file.

## Root Cause
`docker-compose.yml` remaps the backend to a non-default host port
(8010, presumably to avoid colliding with other projects' services on
this machine that also default to 8000), and the mobile app was updated
to match at some point, but the README's quick-start block and later
documentation (this session's HikVision integration doc) were written
against the container's internal port instead of the host-mapped one.

## Prevention / Rule
**Guardrail:** Define the backend's host-mapped port once, as a single
source — e.g. a `.env` value (`BACKEND_HOST_PORT=8010`) referenced by
`docker-compose.yml`'s port mapping *and* interpolated into README/doc
code samples via a documented placeholder, or at minimum a single
"Ports" table in the README that every other doc links to instead of
hardcoding a port number inline.

This closes the gap because the root cause was the port being spelled
out as a literal in three independent places (compose file, README,
mobile app) with no mechanism keeping them in sync — a single named
source removes the chance for two of the three to drift silently again.

## Solution

### Immediate Fix
Corrected `README.md`'s two `curl` commands and the HikVision doc's
`curl -X POST` example to `localhost:8010`, and generalized the
HikVision doc's terminal-configuration placeholder from a hardcoded
`:8000` to `<backend-port>` with a note on how to resolve it per
deployment.

```bash
sed -i 's#curl http://localhost:8000/health#curl http://localhost:8010/health#; ...' README.md
```

### Long-term Fix
Adopt the single-source guardrail above (env-driven port, or a linked
"Ports" table) so a future port change can't silently desync docs again.
Not implemented this session — flagged as a follow-up rather than
expanding scope beyond the dashboard-wiring task in progress.

## Prevention
- [ ] Configuration changes needed — introduce a single named port
      source (see guardrail above)
- [ ] Monitoring/alerts to add — n/a
- [x] Documentation to update — done this session (README, HikVision doc)
- [ ] Code changes required — n/a

## Related Issues
- Found while completing `Attendance-2026-12-13-admin-dashboard-live-wiring`
  (report, `reports/`)

## References
- `docker-compose.yml`
- `mobile/lib/services/api_service.dart`
- `README.md`
- `docs/integrations/hikvision-fingerprint-terminals.md`

---

**Resolved By:** Claude Sonnet 5
**Time to Resolution:** Minutes (doc-only fix)
