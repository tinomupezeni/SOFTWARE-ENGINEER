# TESC Data Engineering Pipeline Audit & Medallion Architecture Specification

**Date:** 2026-12-25
**Project:** TESC (ScalarEye)
**Type:** Architecture Decision / Audit
**Status:** Completed (Spec delivered; implementation pending phase approval)

## Summary
Audited TESC's end-to-end data pipeline (bulk ingestion, Fernet PII encryption, Postgres 15 schema/stats, Celery workers, reporting engines, and live `tesc_db` data quality) and produced an implementation-ready **PostgreSQL-native Medallion Pipeline (Bronze → Silver → Gold)** specification (`docs/data-engineering-pipeline-spec.md`). The audit uncovered four live metric-drift bugs (including a `-51%` to `-97.6%` dict-overwrite bug and a `7.4×` dropout overcount), **62 MB** of unused random-IV Fernet `national_id` indexes, destructive upload-audit retention, and stale Postgres planner stats (`last_analyze = NULL` on 24/25 top tables).

## Context / Trigger
User requested an inspection of TESC's data management/ingestion system to design a proper data engineering pipeline, chose **Option C** (formal end-to-end technical specification first before touching code), and asked for exact details on what the discovered metric bugs affect.

## Scope
- **Included:** Read-only code audit of `academic/services/{ingestion_service,student_services,student_counts,enrollment_history}.py`, `academic/app_views/ingestion_views.py`, `academic/models.py`, `academic/tasks.py`, `academic/signals.py`, `core/{celery,fields,settings}.py`, `core/utils/bulk_upload_audit.py`, `reports/{engine,dynamic_service,semantic,tasks}.py`, `analysis/{stats_views,views/students_views}.py`, `users/models.py`, `faculties/models.py`, `iseop/models.py`, `staff/models.py`, and read-only live queries on `tesc-main-db-1`; formal architecture spec in `TESC/docs/data-engineering-pipeline-spec.md`; two bug logs; updated `Project_Memory/TESC/architecture/database-architecture.md` and `MAIN.md`.
- **Excluded:** No production code, DB rows, indexes, containers, or `.sha_green` were modified during this specification pass.

## Method
1. Mapped all backend ingestion, task, encryption, storage, and reporting code paths against frontend callers (`frontend/src/`).
2. Executed read-only SQL checks on `tesc-main-db-1` (`pg_stat_user_tables`, `pg_stat_user_indexes`, `pg_settings`, exact row counts, data quality distributions, and true-vs-buggy metric comparisons).
3. Aligned the target architecture with `SOFTWARE-ENGINEER/Principal_Engineer/engineering-guides/6. Database Engineering.md` (Expand-and-Contract migrations, `TIMESTAMPTZ`, `JSONB`, `CREATE INDEX CONCURRENTLY`, short transactions).

## Decisions & Findings
1. **Architecture choice — PostgreSQL-native Medallion (Django + Postgres 15 + Celery + Redis):** Avoids Kafka/Spark/Airflow ops overhead for a 1–4 engineer team managing ~118K → ~1M rows while cleanly separating Bronze (immutable landing + `IngestionBatch`), Silver (declarative schemas + `national_id_hash` blind index + `IngestionQuarantineRow` + chunked 500-row set upserts), and Gold (`analytics` schema materialized views refreshed via `REFRESH MATERIALIZED VIEW CONCURRENTLY`).
2. **Gold tooling choice — Versioned SQL materialized views (`backend/analytics_sql/`) before `dbt-postgres`:** Zero new runtime dependencies or image bloat while using dbt-compatible `stg_*` → `dim_*` / `fct_*` → `mart_*` naming so promotion to `dbt-postgres` later is zero-rewrite if SQL models exceed ~15–20.
3. **Blind-index identity resolution:** 5-step Expand-and-Contract migration adding HMAC-SHA256 `national_id_hash` (`NID_BLIND_INDEX_KEY`), replacing full-table Python Fernet decryption, adding partial unique constraint `uq_student_inst_nid_hash`, adding `pipeline.E001` system check banning `unique=True`/`db_index=True` on `EncryptedTextField`, and reclaiming 62 MB of dead Fernet indexes.
4. **Live metric bugs verified:** See `Backend_and_API/TESC-2026-12-25-analytics-metric-drift-and-overwrite-bugs.md` for exact numbers (`student_distribution` `-51%` to `-97.6%`, `dashboard_stats` ISEOP copy mismatch, `DropoutAnalysisView` `7.4×` overcount + demo leak, `ReportEngine` missing `is_demo` exclusion).
5. **Live DB hygiene findings verified:** See `Database_and_State/TESC-2026-12-25-fernet-unique-index-bloat-and-stale-pg-stats.md` (`last_analyze = NULL` on 24/25 top tables; `n_live_tup = 22` on 118,251-row `academic_student`; stock `shared_buffers=128MB` / `work_mem=4MB`).

## Changes Made
- Created `/home/shadowe/Projects/TESC/docs/data-engineering-pipeline-spec.md` (uncommitted pending user review).
- Created `SOFTWARE-ENGINEER/Backend_and_API/TESC-2026-12-25-analytics-metric-drift-and-overwrite-bugs.md`.
- Created `SOFTWARE-ENGINEER/Database_and_State/TESC-2026-12-25-fernet-unique-index-bloat-and-stale-pg-stats.md`.
- Populated `SOFTWARE-ENGINEER/Project_Memory/TESC/architecture/database-architecture.md` (replacing template placeholder).
- Updated `SOFTWARE-ENGINEER/Project_Memory/TESC/MAIN.md` (updated idle `green` UI SHA note from `55331b4` to `97a7ece` and linked new spec + 2 open findings).

## Verification
- Verified exact row counts and live impact figures directly via read-only `psql` queries on `tesc-main-db-1`.
- Verified frontend callers via `grep` across `frontend/src/` and `inst/src/`.
- Verified no production code, DB state, or containers were altered.

## Follow-ups / Deferred
- **Phase 0 (1–2 days):** Fix the 4 metric bugs, run `ANALYZE VERBOSE;`, tune Postgres memory/autovacuum settings, remove dead `academic/tasks.py::process_student_csv_upload`.
- **Phase 1 (3–5 days):** `national_id_hash` blind-index Expand-and-Contract + drop 62 MB dead Fernet indexes + `dropout_reason_category` + Bronze `backend/pipeline/` models.
- **Phase 2 (1–2 weeks):** Unified async Silver pipeline + Celery `ingestion` queue + singleton `celery-beat` + inline Quarantine Resolver UI.
- **Phase 3 (1–2 weeks):** Gold `analytics` schema materialized views + report/analysis unification + Patroni `:5001` read-replica router.
- **Phase 4 (1 week):** HQ Submission Compliance & DQ Scorecard + anomaly gates + Prometheus metrics + monthly `users_audittrail` partitioning.

## References
- `/home/shadowe/Projects/TESC/docs/data-engineering-pipeline-spec.md`
- `Backend_and_API/TESC-2026-12-25-analytics-metric-drift-and-overwrite-bugs.md`
- `Database_and_State/TESC-2026-12-25-fernet-unique-index-bloat-and-stale-pg-stats.md`
- `Project_Memory/TESC/architecture/database-architecture.md`
- `Principal_Engineer/engineering-guides/6. Database Engineering.md`

---

**Completed By:** Antigravity
**Duration:** 1 session
