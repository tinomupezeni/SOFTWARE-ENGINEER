# Django `DisallowedHost` on Docker-internal `backend:8000` in WhatsApp Bot Compose Stack

**Date:** 2026-12-09
**Project:** ChemgleeERP
**Environment:** Development (Docker Compose)
**Severity:** Medium
**Status:** Resolved

## Summary
When the containerized Node.js WhatsApp bot forwarded an inbound `"hi"` message to `http://backend:8000/bff/v1/whatsapp/interact`, Django rejected the request with `HTTP 400 DisallowedHost` because `config/settings/dev.py` hardcoded `ALLOWED_HOSTS = ["localhost", "127.0.0.1"]` without allowing Docker's internal service hostname `backend`.

## Symptoms
- Inbound WhatsApp messages reached `whatsapp-bot` and were forwarded to Django, but users received no ERP menu reply.
- `chemgleeerp-backend-1` logged:
  `django.core.exceptions.DisallowedHost: Invalid HTTP_HOST header: 'backend:8000'. You may need to add 'backend' to ALLOWED_HOSTS.`
- Additionally, `docker-compose.whatsapp.yml` mounted `chemglee_backend_db:/app/data` without setting `CHEMGLEE_SQLITE=/app/data/db.sqlite3`, so SQLite data lived in the ephemeral container layer.

## Environment Details
- **Server/Host:** Local Docker Compose (`docker-compose.whatsapp.yml`)
- **Services Affected:** `chemgleeerp-backend-1`, `chemgleeerp-whatsapp-bot-1`
- **Related Components:** `backend/config/settings/dev.py`, `docker-compose.whatsapp.yml`
- **Time First Observed:** 2026-12-09 11:50 UTC+2

## Investigation Steps

### 1. Initial Diagnosis
Checked `GET http://127.0.0.1:3100/health/ready` (`{"status":"ready","transport":"connected"}`) and inspected logs for both containers.

### 2. Root Cause Analysis

```bash
docker compose -f docker-compose.whatsapp.yml logs --tail=20 backend
```

### 3. Key Findings
- `POST /bff/v1/whatsapp/interact` hit Django twice (`11:50:29` and `11:55:57`) with `HTTP 400`.
- `backend/config/settings/dev.py` hardcoded `ALLOWED_HOSTS = ["localhost", "127.0.0.1"]` and did not read `DJANGO_ALLOWED_HOSTS`.
- `docker-compose.whatsapp.yml` did not pass `DJANGO_ALLOWED_HOSTS` or `CHEMGLEE_SQLITE`.

## Root Cause
Container-to-container HTTP calls over Docker Compose's bridge network send `Host: backend:8000`, which Django's `CommonMiddleware` rejects whenever `backend` is absent from `ALLOWED_HOSTS`.

## Prevention / Rule
**Guardrail:** Any `docker-compose*.yml` service that proxies or calls a Django container by Compose service name MUST pass `DJANGO_ALLOWED_HOSTS` including that service name, and verify `curl -H "Host: <service>:<port>"` returns non-400 as part of startup smoke checks.

Checking the internal `Host` header directly catches `DisallowedHost` before end-to-end traffic hits the stack, closing the gap between host-bound `localhost` checks and container-to-container traffic.

## Solution

### Immediate Fix
1. Updated `backend/config/settings/dev.py` to read `ALLOWED_HOSTS` from `DJANGO_ALLOWED_HOSTS` (defaulting to `localhost,127.0.0.1`).
2. Updated `docker-compose.whatsapp.yml` to set `DJANGO_ALLOWED_HOSTS: localhost,127.0.0.1,backend` and `CHEMGLEE_SQLITE: /app/data/db.sqlite3`.
3. Rebuilt `backend` (`--no-deps` to preserve the live Baileys WhatsApp session), re-seeded demo data, re-linked the tester phone, and verified `curl -H "Host: backend:8000"` returned `HTTP 200`.

```bash
docker compose -f docker-compose.whatsapp.yml up -d --build --no-deps backend
curl -s -o /dev/null -w "HTTP %{http_code}\n" -H "Host: backend:8000" http://127.0.0.1:8010/api/v1/identity/dev-users
```

### Long-term Fix
Committed in `ChemgleeERP` `experimental` (`a58897d`).

## Prevention
- [x] Configuration changes applied (`DJANGO_ALLOWED_HOSTS` + `CHEMGLEE_SQLITE` in `docker-compose.whatsapp.yml`)
- [x] Code changes applied (`backend/config/settings/dev.py`)

## Related Issues
- None

## References
- `ChemgleeERP` commit `a58897d` (`experimental`)

---

**Resolved By:** Antigravity
**Time to Resolution:** ~4 minutes
