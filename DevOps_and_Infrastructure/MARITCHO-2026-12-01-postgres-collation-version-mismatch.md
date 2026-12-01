# Production Postgres Collation Version Mismatch

**Date:** 2026-12-01
**Project:** MARITCHO
**Environment:** Production (`restk-vps`)
**Severity:** Low
**Status:** Investigating (not blocking, not caused by this session's deploy)

## Summary
The production deploy (`deploy/production/deploy.sh`, image tag
`4f1530e1568a`, rolling out nationwide suburb coverage + inDrive-style
location picker) completed successfully, but both the pre-deploy backup
step and the post-migration `pgvector` check printed a Postgres warning:

```
WARNING:  database "maricho" has a collation version mismatch
DETAIL:  The database was created using collation version 2.41, but the
operating system provides version 2.36.
HINT:  Rebuild all objects in this database that use the default
collation and run ALTER DATABASE maricho REFRESH COLLATION VERSION, or
build PostgreSQL with the right library version.
```

## Symptoms
- Warning text above, printed twice during `deploy.sh` (pre-deploy
  `pg_dump` and the post-rollout `pgvector` active check), non-fatal both
  times — deploy completed and all health checks passed.

## Environment Details
- **Server/Host:** `restk-vps` production VPS
- **Services Affected:** `maricho-production-db-1`
  (`pgvector/pgvector:pg15`)
- **Related Components:** underlying OS's `glibc` collation library vs.
  the collation version recorded in the database at creation time
- **Time First Observed:** 2026-12-01, during this session's deploy — not
  necessarily new today; this is the first deploy session to have actually
  looked at `deploy.sh`'s full output closely enough to notice it.

## Investigation Steps

### 1. Initial Diagnosis
Noticed in the deploy script's own output while verifying the deploy
succeeded; not something this session went looking for.

### 2. Root Cause Analysis
Not investigated further this session — this is a host-level glibc/ICU
collation library version drift (the VPS's OS collation library was
upgraded at some point after the database was created), not anything
introduced by this session's migration or application changes.

### 3. Key Findings
- Deploy completed successfully despite the warning; it does not appear to
  currently affect correctness (collation mismatches typically only bite
  on index corruption for text columns sorted/compared under the old vs.
  new collation rules — not verified here either way).

## Root Cause
Not yet determined — needs a deliberate investigation session, not a
side-note during an unrelated feature deploy. Likely an OS-level package
update on the VPS changed glibc's collation version after the database's
template was created.

## Prevention / Rule
**Guardrail:** none yet — this needs its own investigation before a
guardrail can be chosen (e.g. whether to run `ALTER DATABASE maricho
REFRESH COLLATION VERSION` safely requires confirming no indexes depend on
the affected collation in a way that would need a `REINDEX` first).

## Solution

### Immediate Fix
None applied — flagged, not fixed, in this session.

### Long-term Fix
A future session should: confirm whether any indexes/constraints on
text columns are actually affected (check `pg_depend`/collation-sensitive
indexes), take a backup, then run `ALTER DATABASE maricho REFRESH
COLLATION VERSION` (and `REINDEX` anything affected) during a maintenance
window — not as a side effect of an unrelated feature deploy.

## Prevention
- [ ] Configuration changes needed — TBD, pending investigation
- [ ] Monitoring/alerts to add — consider alerting on this warning
      appearing in deploy logs, since right now it's easy to miss
- [x] Documentation to update — this entry
- [ ] Code changes required — none identified yet

## Related Issues
- `reports/MARITCHO-2026-12-01-nationwide-suburb-coverage.md` (the deploy
  this was noticed during; unrelated in cause)

## References
- `deploy/production/deploy.sh`
- PostgreSQL docs: collation version mismatch warnings

---

**Resolved By:** Not resolved — flagged for follow-up.
**Time to Resolution:** N/A (open).
