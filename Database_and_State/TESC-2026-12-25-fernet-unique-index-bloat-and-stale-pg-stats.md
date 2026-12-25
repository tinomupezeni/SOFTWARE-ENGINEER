# Dead Fernet Unique Indexes (62 MB Bloat) and Stale PostgreSQL Planner Stats

**Date:** 2026-12-25
**Project:** TESC (ScalarEye)
**Environment:** Production (`tesc-prod`, `tesc-main-db-1`)
**Severity:** Medium
**Status:** Workaround Applied (ANALYZE completed 2026-12-25; Fernet 62 MB blind-index scheduled for Phase 1)

## Summary
Live inspection of `tesc-main-db-1` (`tesc_db`, `291 MB`) revealed two storage/performance defects: (1) `academic.Student.national_id` declares `EncryptedTextField(unique=True)` using random-IV Fernet, creating **62 MB** of completely unused indexes (`idx_scan = 0`, 38% of `academic_student`) while providing zero database-level duplicate protection and forcing Python full-table decryption on every student upload; and (2) **24 of the top 25 tables** have `last_analyze = NULL` and `last_autovacuum = NULL`, causing Postgres to believe `academic_student` has `22` rows instead of `118,251`.

## Symptoms
- `academic_student` total relation size is `165 MB`, of which `62 MB` is consumed by two never-scanned indexes:
  - `academic_student_national_id_key`: `31 MB`, `idx_scan = 0`
  - `academic_student_national_id_60ea4415_like`: `31 MB`, `idx_scan = 0`
- Bulk student uploads (`backend/academic/services/student_services.py:1035-1044`) fetch and decrypt **every** `national_id` in the institution into Python memory to deduplicate rows because SQL equality fails on random-IV Fernet ciphertext.
- Cross-institution duplicate detection is impossible in SQL.
- `pg_stat_user_tables` reports severely stale row estimates (`last_analyze = NULL`, `last_autovacuum = NULL` on 24/25 largest tables):
  - `academic_student`: `n_live_tup = 22` (actual: `118,251`)
  - `users_person`: `n_live_tup = 22` (actual: `118,251`)
  - `users_audittrail`: `n_live_tup = 38` (actual: `162,868`)
- `academic_institution` shows `58,219` sequential scans; Postgres runs on stock defaults (`shared_buffers = 128MB`, `work_mem = 4MB`), and `core/settings.py` disables JIT (`-c jit=off`) to work around slow short-query planning.

## Environment Details
- **Server/Host:** `tesc-prod` (`10.50.200.35`)
- **Services Affected:** `tesc-main-db-1` (PostgreSQL 15), `backend-{blue,green}`, `celery-worker-{blue,green}`
- **Related Components:** `backend/core/fields.py`, `backend/academic/models.py`, `backend/academic/services/student_services.py`
- **Time First Observed:** 2026-12-25 (pipeline audit)

## Investigation Steps

### 1. Initial Diagnosis
Queried `pg_stat_user_tables`, `pg_stat_user_indexes`, and `pg_settings` on `tesc-main-db-1` alongside exact `COUNT(*)` checks and inspected `EncryptedTextField`.

### 2. Root Cause Analysis
```sql
SELECT relname, pg_size_pretty(pg_total_relation_size(relid)) AS total_size,
       n_live_tup, n_dead_tup, last_autovacuum, last_autoanalyze, last_analyze, seq_scan, idx_scan
FROM pg_stat_user_tables
ORDER BY pg_total_relation_size(relid) DESC LIMIT 25;

SELECT indexrelname, pg_size_pretty(pg_relation_size(indexrelid)) AS idx_size, idx_scan
FROM pg_stat_user_indexes
WHERE relname = 'academic_student'
ORDER BY pg_relation_size(indexrelid) DESC;
```

### 3. Key Findings
- `EncryptedTextField.get_prep_value()` (`backend/core/fields.py:19-40`) calls `Fernet.encrypt()`, which generates a random 128-bit IV per call — identical plaintexts never yield identical ciphertexts.
- Postgres stats appear wiped/reset (likely from the Dec 7 dual-daemon switch/restart) and have not received a manual `ANALYZE` or enough write churn since to cross autovacuum's default 10–20% threshold.
- Only `users_customuser` had `last_autoanalyze = 2026-12-10 12:29` among the top 25 tables.

## Root Cause
1. Misuse of `unique=True` on a randomized-ciphertext field (`EncryptedTextField`) where uniqueness and lookup require a deterministic HMAC-SHA256 blind index column (`national_id_hash`).
2. Missing post-restart/post-restore `ANALYZE` discipline, combined with stock Postgres 15 memory settings and default autovacuum thresholds.

## Prevention / Rule
**Guardrail:** Register a Django system check (`pipeline.E001`) that fails startup and CI whenever any model field subclassing `EncryptedTextField` sets `unique=True` or `db_index=True`, paired with an automated post-restore / nightly `ANALYZE` job and a Prometheus/health check alerting when `n_live_tup` diverges from `reltuples` or `last_analyze`/`last_autoanalyze` is NULL on tables >10,000 rows.

The system check makes it impossible to reintroduce broken random-IV ciphertext indexes in any future model, and automated `ANALYZE` prevents silent planner-stat degradation after crashes, restores, or bulk loads.

## Solution

### Immediate Fix
Executed non-blocking `ANALYZE VERBOSE;` on live `tesc-main-db-1` (2026-12-25, zero downtime/restart):
```sql
ANALYZE VERBOSE;
```
Verified before/after `pg_stat_user_tables`:
- `academic_student`: `n_live_tup` `22` → **`118,251`** (`n_dead_tup=8,615`, `last_analyze=2026-12-25 17:19:14`)
- `users_person`: `22` → **`118,251`** (`n_dead_tup=17,407`, `last_analyze=2026-12-25 17:19:18`)
- `users_audittrail`: `38` → **`162,868`** (`last_analyze=2026-12-25 17:19:14`)
- `academic_graduate`: `1,783` → **`38,265`**
- `academic_studentinclusivity`: `1` → **`14,268`**
- `staff_staff`: `0` → **`4,343`**
- `iseop_iseopstudent`: `0` → **`2,332`**
- `academic_industryplacement`: `0` → **`4,112`**
- `faculties_program`: `0` → **`1,886`**
- `academic_studentenrollment`: `0` → **`1,853`**

Postgres `shared_buffers` / `work_mem` / autovacuum tuning (requires planned low-traffic DB restart) remains pending user approval.

### Long-term Fix
Execute the 5-step Expand-and-Contract `national_id_hash` blind-index migration detailed in `/home/shadowe/Projects/TESC/docs/data-engineering-pipeline-spec.md` §4.1:
1. Add nullable `national_id_hash` on `Student`, `Person`, `IseopStudent` + concurrent indexes.
2. Provision dedicated `NID_BLIND_INDEX_KEY` secret (fail-fast validated when `not DEBUG`).
3. Dual-write + chunked backfill (`2,000` rows/tx).
4. Replace Python decrypt loop with SQL lookup; add partial unique index `uq_student_inst_nid_hash`; add `pipeline.E001` system check.
5. Remove `unique=True` on `national_id` and `DROP INDEX CONCURRENTLY` both 31 MB dead indexes.

## Prevention
- [x] Run `ANALYZE VERBOSE;` on `tesc-main-db-1` (Phase 0)
- [ ] Tune Postgres memory & autovacuum settings (Phase 0, planned restart)
- [ ] Implement `national_id_hash` blind index & drop 62 MB dead indexes (Phase 1)
- [ ] Add `pipeline.E001` Django system check banning `unique=True`/`db_index=True` on `EncryptedTextField` (Phase 1)

## Related Issues
- `Backend_and_API/TESC-2026-12-25-analytics-metric-drift-and-overwrite-bugs.md`
- `DevOps_and_Infrastructure/TESC-2026-12-25-prod-dual-daemon-rollback-and-ha-node-missing.md`

## References
- `/home/shadowe/Projects/TESC/docs/data-engineering-pipeline-spec.md`
- `/home/shadowe/Projects/TESC/backend/core/fields.py`
- `/home/shadowe/Projects/TESC/backend/academic/models.py`
- `/home/shadowe/Projects/TESC/backend/academic/services/student_services.py`

---

**Resolved By:** Documented by Antigravity (pending Phase 0/1 approval)
**Time to Resolution:** Pending
