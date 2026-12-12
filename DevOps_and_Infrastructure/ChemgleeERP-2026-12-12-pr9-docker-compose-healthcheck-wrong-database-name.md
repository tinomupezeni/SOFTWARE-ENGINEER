# `db` Healthcheck Probes a Database Name That Never Exists on a Plain `docker compose up`

**Date:** 2026-12-12
**Project:** ChemgleeERP
**Environment:** Development (Docker Compose)
**Severity:** High
**Status:** Resolved

## Summary
`docker-compose.yml`'s `db` service healthcheck hardcoded `pg_isready -U chemglee -d chemglee_erp`, but `POSTGRES_DB` (used by both the `db` and `backend` service environment blocks) defaults to `${CHEMGLEE_DB:-chemglee_zest}` — a different database name introduced when PR #9 switched the default demo seed to the ZEST database. With no `CHEMGLEE_DB` override, Postgres only ever creates `chemglee_zest`, so `pg_isready -d chemglee_erp` never reports ready.

## Symptoms
- `docker compose up` (no env overrides) starts `db`, but its healthcheck never passes.
- `backend` has `depends_on: db: condition: service_healthy`, so the backend container never starts; the whole local stack appears to hang.

## Environment Details
- **Related Components:** `docker-compose.yml` (`db` service healthcheck, `POSTGRES_DB`)
- **Time First Observed:** 2026-12-12, during `/code-review high` of PR #9

## Investigation Steps

### 1. Initial Diagnosis
Code-review agent cross-referenced the healthcheck's hardcoded `-d chemglee_erp` against the `POSTGRES_DB: ${CHEMGLEE_DB:-chemglee_zest}` env var a few lines above it in the same service definition.

### 2. Root Cause Analysis
The healthcheck was written against an older default database name (`chemglee_erp`) and never updated when the default was changed to `chemglee_zest` as part of this PR's "ZEST range" demo-data rework.

### 3. Key Findings
- `pg_isready -d <name>` fails for a database that was never created, even though the Postgres server itself is up and healthy for every other database.

## Root Cause
Two places in the same service block independently named "the database" and drifted out of sync when one was updated and the other wasn't.

## Prevention / Rule
**Guardrail:** A Compose healthcheck that names a specific database must reference the same env var the service uses to create it (`-d ${CHEMGLEE_DB:-chemglee_zest}`), never a literal string — so a future rename of the default can't silently break the healthcheck again.

## Solution

### Immediate Fix
```yaml
healthcheck:
  test: ["CMD-SHELL", "pg_isready -U chemglee -d ${CHEMGLEE_DB:-chemglee_zest}"]
```

### Long-term Fix
Committed directly; no test coverage exists for Compose health-checking (out of scope for the backend/frontend test suites), so this relies on the guardrail above plus manual `docker compose up` verification before release.

## Prevention
- [x] Configuration changes applied

## Related Issues
- Reviewed and fixed as part of PR #9 (`ChemgleeERP` `experimental`, commit `ec2249f`).

## References
- `ChemgleeERP` commit `ec2249f` (`experimental`, merged to `main` via PR #9)

---

**Resolved By:** Claude Sonnet 5 (code review + fix)
**Time to Resolution:** ~5 minutes
