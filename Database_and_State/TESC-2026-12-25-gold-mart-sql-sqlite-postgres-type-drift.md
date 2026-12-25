# Gold Mart SQLite-vs-PostgreSQL Type Drift (JSONB `COALESCE` and `ROUND(real, int)`)

**Date:** 2026-12-25
**Project:** TESC (ScalarEye)
**Environment:** Production (`tesc-prod`, `tesc-main-db-1`, idle `green`)
**Severity:** Medium
**Status:** Resolved

## Summary
On the first live PostgreSQL execution of `refresh_gold_marts --ensure --trigger deploy` inside `backend-green` (`8423718`), creating `analytics.dim_program` failed with `InvalidTextRepresentation: invalid input syntax for type json`. Auditing all 8 versioned Gold SQL models uncovered two additional PostgreSQL-only strict-typing incompatibilities (`UNION ALL` untyped `NULL` columns and `ROUND(real, integer)`) that passed SQLite-based unit tests silently.

## Symptoms
- `docker exec backend-green python manage.py refresh_gold_marts --ensure --trigger deploy` exited `1` after creating `analytics.dim_institution`:
  - `psycopg2.errors.InvalidTextRepresentation: invalid input syntax for type json`
  - `LINE 14: OR UPPER(COALESCE(p.categories, '')) LIKE '%"STEM"%'`
- In addition, `analytics_sql/{04,07,08}_*.sql` used `ROUND(CAST(... AS REAL) / CAST(... AS REAL), 2)`, which fails on PostgreSQL because Postgres only exposes `ROUND(numeric, integer)` — not `ROUND(real, integer)` or `ROUND(double precision, integer)`.
- `analytics_sql/02_dim_program.sql` and `03_fct_enrollments.sql` had untyped `NULL` literals in `UNION ALL` branches opposite `INTEGER`/`BIGINT` columns.

## Environment Details
- **Server/Host:** `tesc-prod` (`10.50.200.35`), DB container `tesc-main-db-1` (PostgreSQL 15)
- **Services Affected:** `backend-green` (`8423718` → fixed in `8dfe85c`), `pipeline.gold.GoldMartManager`
- **Related Components:** `backend/analytics_sql/{02,03,04,07,08}_*.sql`, `backend/pipeline/gold.py`, `backend/pipeline/test_gold_marts.py`
- **Time First Observed:** 2026-12-25 19:58 CAT (first idle-green deploy)

## Investigation Steps

### 1. Initial Diagnosis
Read the traceback from `task-899` (`refresh_gold_marts --ensure --trigger deploy`) and immediately inspected all 8 SQL files under `backend/analytics_sql/` plus `backend/pipeline/gold.py`.

### 2. Root Cause Analysis
Queried `information_schema.columns` on live `tesc-main-db-1` for all 16 source tables referenced by Gold marts, confirming `faculties_program.categories` is `jsonb`, `faculties_program.id` is `bigint`, and `faculties_teacherscollegeprogram.id` is `integer`.

```sql
SELECT COUNT(*) AS programs_stem
FROM faculties_program
WHERE UPPER(COALESCE(category, '')) = 'STEM'
   OR UPPER(COALESCE(CAST(categories AS TEXT), '')) LIKE '%"STEM"%';
-- Result: 732
```

Also discovered during commit prep that `.gitignore:82` (`*.sql`) silently ignored `backend/analytics_sql/*.sql`; added `!backend/analytics_sql/*.sql` before committing `8423718`.

### 3. Key Findings
- SQLite's dynamic typing silently accepts `COALESCE(json_text, '')`, untyped `NULL`s in `UNION ALL`, and `ROUND(real, 2)`.
- PostgreSQL strictly enforces JSONB literals in `COALESCE`, type resolution across `UNION ALL`, and `ROUND(numeric, int)`.
- Also verified `academic_studentinclusivity` has `0` duplicate `student_id` rows (`14,268` total = `14,268` distinct), so the `LEFT JOIN` in `03_fct_enrollments.sql` does not fan out rows.

## Root Cause
Gold SQL views were developed and verified exclusively against SQLite (`USE_SQLITE=True`), which masks PostgreSQL's strict JSONB, `UNION ALL`, and `ROUND(numeric, int)` typing rules.

## Prevention / Rule
**Guardrail:** Added `test_postgres_gold_ddl_avoids_sqlite_only_type_patterns` in `backend/pipeline/test_gold_marts.py`, which renders `GoldMartManager.postgres_ddl(spec)` for all 8 Gold specs and fails if `ROUND(CAST(... AS REAL))` or `COALESCE(p.categories, '')` appears. Long-term, run the `pipeline` test suite against a PostgreSQL 15 service container in CI so dialect drift cannot ship past tests.

The DDL lint test immediately catches the exact SQLite-only casts during local runs, and a CI Postgres job will catch all future dialect differences before deploy.

## Solution

### Immediate Fix
Committed and pushed `8dfe85c` (`fix(pipeline): use Postgres-safe JSONB text cast and NUMERIC ROUND in Gold marts`):
- Added dialect token `"num"` (`"NUMERIC"` on PostgreSQL, `"REAL"` on SQLite) in `backend/pipeline/gold.py`.
- Updated `02_dim_program.sql`: `CAST(p.categories AS TEXT)`, `CAST(NULL AS INTEGER) AS tc_program_id`, `CAST(NULL AS BIGINT) AS program_id`.
- Updated `03_fct_enrollments.sql`: typed `CAST(NULL AS TEXT) AS program_key`, `CAST(0.0 AS REAL) AS duration_years`, `CAST(NULL AS INTEGER) AS graduation_year`.
- Updated `04_mart_institution_kpis.sql`, `07_mart_cohort_completion.sql`, and `08_mart_submission_compliance.sql` to use `ROUND(CAST(... AS {num}) ..., 2)`.
- Re-ran `55/55` tests (`OK`), redeployed idle `green` at `8dfe85c`, and ran `refresh_gold_marts --ensure --trigger deploy`: **8/8 `SUCCESS`, 0 failed in 2.76s**.

```text
dim_institution: status=SUCCESS rows=30 duration_ms=9
dim_program: status=SUCCESS rows=1988 duration_ms=48
fct_enrollments: status=SUCCESS rows=118294 duration_ms=2295
mart_institution_kpis: status=SUCCESS rows=30 duration_ms=68
mart_enrollment_trends: status=SUCCESS rows=234 duration_ms=81
mart_dropout_analysis: status=SUCCESS rows=39 duration_ms=45
mart_cohort_completion: status=SUCCESS rows=3564 duration_ms=196
mart_submission_compliance: status=SUCCESS rows=0 duration_ms=18
```

### Long-term Fix
Add a PostgreSQL 15 CI job executing `manage.py test pipeline` and `refresh_gold_marts --ensure` against a real Postgres database.

## Prevention
- [x] Add `!backend/analytics_sql/*.sql` exception in `.gitignore`
- [x] Add Postgres DDL lint regression test (`backend/pipeline/test_gold_marts.py`)
- [ ] Add PostgreSQL 15 CI service container for `pipeline` / Gold mart tests

## Related Issues
- `reports/TESC-2026-12-25-medallion-pipeline-phases-0-to-4-tdd-implementation.md`
- `Database_and_State/TESC-2026-12-25-fernet-unique-index-bloat-and-stale-pg-stats.md`

## References
- `/home/shadowe/Projects/TESC/backend/pipeline/gold.py`
- `/home/shadowe/Projects/TESC/backend/analytics_sql/`
- `/home/shadowe/Projects/TESC/backend/pipeline/test_gold_marts.py`

---

**Resolved By:** Antigravity
**Time to Resolution:** ~10 minutes (diagnose, fix, test, redeploy idle `green`, verify 8/8 marts live)