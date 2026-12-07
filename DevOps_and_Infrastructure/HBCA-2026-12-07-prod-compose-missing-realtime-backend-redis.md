# Production Compose Missing `REALTIME_BACKEND=redis` Required by Phase 7 Startup Guard

**Date:** 2026-12-07
**Project:** HBCA
**Environment:** Production (`hbca-vps`, `ops/deploy/docker-compose.production.yml`)
**Severity:** High
**Status:** Resolved

## Summary
Phase 7 introduced `start_realtime()` in `backend/app/main.py`, which raises `RuntimeError("REALTIME_BACKEND must be 'redis' in production")` whenever `ENVIRONMENT=production` and `REALTIME_BACKEND` is left at its default (`memory`). `ops/deploy/docker-compose.production.yml` set `ENVIRONMENT: production` without setting `REALTIME_BACKEND: redis`, which would have crashed the production backend on boot after merging PR #13.

## Symptoms
- Caught during pre-deploy env parity audit before building `sha-a626bec` on `hbca-vps`.
- Without the fix, `hbca-classroom-backend-blue` would have exited immediately in FastAPI lifespan with `RuntimeError: REALTIME_BACKEND must be 'redis' in production`.

## Environment Details
- **Server/Host:** `hbca-vps` (`209.209.42.142`)
- **Services Affected:** `hbca-classroom-backend-blue` / `hbca-classroom-backend-green`
- **Related Components:** `ops/deploy/docker-compose.production.yml`, `backend/app/config.py`, `backend/app/main.py`
- **Time First Observed:** 2026-12-07 (pre-deploy parity check for Phase 7 rollout)

## Investigation Steps

### 1. Initial Diagnosis
Audited `backend/app/config.py` against `ops/deploy/docker-compose.production.yml` and `.env.production` keys on `hbca-vps` before building.

### 2. Root Cause Analysis
Read `backend/app/config.py:31-38` and `backend/app/main.py:80-92`.

### 3. Key Findings
- `Settings.realtime_backend` defaults to `"memory"`.
- `start_realtime()` raises `RuntimeError` if `environment == "production"` and `realtime_backend != "redis"`.
- `ops/deploy/docker-compose.production.yml` did not set `REALTIME_BACKEND` (nor `APP_PUBLIC_URL`).

## Root Cause
Phase 7 added a production-only startup invariant in `main.py` without updating `ops/deploy/docker-compose.production.yml` (config parity drift between dev and prod compose files).

## Prevention / Rule
**Guardrail:** Any PR that adds a new production-enforced setting or lifespan check in `app/config.py` or `app/main.py` must update `ops/deploy/docker-compose.production.yml` in the same PR and be checked against `.env.production` before deploy.

Keeping production compose in lockstep with `config.py` prevents boot-crash surprises on first production rollout.

## Solution

### Immediate Fix
Added `REALTIME_BACKEND: redis` and `APP_PUBLIC_URL: https://lms.hbca.tech` to `ops/deploy/docker-compose.production.yml` on `main` (commit `a626bec`), synced to `hbca-vps`, built and deployed `blue` (`sha-a626bec`), verified `/health/ready` (`{"ready":true,"checks":{"postgres":"ok","redis":"ok"}}`), ran all 55 Alembic migrations (`6f20bcaaae28` → `a2f7c5e91b03`), and cut over `lms.hbca.tech` from `green` → `blue`.

### Long-term Fix
Keep a CI or pre-deploy check that instantiates `Settings` with `docker-compose.production.yml`'s `ENVIRONMENT=production` env surface.

## Prevention
- [x] Code changes required (`ops/deploy/docker-compose.production.yml` in `a626bec`)

## Related Issues
- `DevOps_and_Infrastructure/HBCA-2026-12-07-github-actions-org-startup-failure-billing-lock.md`

## References
- `restk-solutions/hbcaClassroom@a626bec`

---

**Resolved By:** Antigravity
**Time to Resolution:** ~5 minutes
