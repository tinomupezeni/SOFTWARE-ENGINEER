# TESC / ScalarEye — Database Architecture

**Last updated:** 2026-12-25  
**Engine:** PostgreSQL 15 (`tesc-main-db-1`, database `tesc_db`, `291 MB` total as of 2026-12-25)  
**Target pipeline spec:** `/home/shadowe/Projects/TESC/docs/data-engineering-pipeline-spec.md`

## Core Schema & Live Row Counts (2026-12-25)

| Table | Exact Rows | Total Size | Purpose / Key Notes |
|---|---:|---:|---|
| `academic_student` | 118,251 | 165 MB | Single source of truth for regular students (+ `2,289` ISEOP learner copies where `program_id IS NULL` and `iseop_iseopenrollment` exists). Unique `(institution_id, student_id)`. Includes `program_group_id` for Teachers Colleges (`3,703` rows have `program_id IS NULL` and `program_group_id IS NOT NULL`; `17` truly orphaned). |
| `users_person` | 118,251 | 63 MB | Shared identity table (`1:1` with `Student`, optional `1:1` with `Staff` and `CustomUser`). PII fields encrypted via `EncryptedTextField`. |
| `users_audittrail` | 162,868 | 28 MB | Append-only audit trail populated by `UniversalAuditMiddleware`. Planned for monthly range partitioning in Phase 4. |
| `academic_graduate` | 38,265 | 6.6 MB | Standalone graduation events synced back to `Student.status`/`graduation_year`/`final_grade` via `graduate_services`. |
| `academic_studentinclusivity` | 14,268 | 2.1 MB | Disability profiles (`category`). Use `student_counts.disabled_q()` for canonical counts. |
| `staff_staff` | 4,343 | 7.2 MB | Institution staff (`unique (institution_id, employee_id)`). `gender` is plain `CharField` (filterable); PII fields are Fernet-encrypted. `2` rows currently have blank `gender`. |
| `academic_industryplacement` | 4,112 | 664 kB | Attachments & apprenticeships. |
| `iseop_iseopstudent` | 2,332 | 1.2 MB | ISEOP learners (`2,324` non-demo; `8` demo). **Plaintext** `national_id` (`unique=True, null=True`). |
| `iseop_iseopenrollment` | 2,292 | 584 kB | Bridges `academic_student` copies to `IseopProgram`. |
| `faculties_program` | 1,886 | 952 kB | Programs (Poly/ITC) and Learning Areas (TC). TC top tier is `faculties_teacherscollegeprogram`. |
| `academic_studentenrollment` | 1,853 | 752 kB | Archived prior enrollments when a student re-enrolls; superseded non-terminal `Student.status` is set to `'Inactive'`. |
| `faculties_department` | 1,187 | 376 kB | Academic departments (TC: "Program" tier). |
| `academic_studentscholarship` | 991 | 224 kB | Scholarship awards. |
| `academic_facility` | 603 | 304 kB | Institutional facilities (`unique (institution_id, name)`). |
| `faculties_faculty` | 480 | 160 kB | Faculties (TC: "Department/Cluster" tier). |
| `users_bulkuploadrecord` | 59 | 216 kB | Legacy audit record. **Destructive:** deletes prior file/rows per `(institution_id, module)` on each upload. |
| `academic_institution` | 30 | 128 kB | `29` real institutions + `1` demo (`ZCHPC`, `id=21`, `is_demo=true`, `341` students). `2` real institutions currently have `0` students (`DANHIKO`, `BECSA`). |

## Encryption, Indexing & Known Quirks

- **Fernet PII (`core/fields.py::EncryptedTextField`):** Uses random-IV Fernet (`CRYPTOGRAPHY_KEYS`, multi-key rotation supported).
  - **Do NOT put `unique=True` or `db_index=True` on `EncryptedTextField`:** Identical plaintexts encrypt to different ciphertexts. Currently `academic_student_national_id_key` (`31 MB`) and `academic_student_national_id_60ea4415_like` (`31 MB`) waste `62 MB` with `idx_scan = 0`.
  - **Implemented locally (Phase 1 TDD, pending `NID_BLIND_INDEX_KEY` & deploy):** HMAC-SHA256 blind index `national_id_hash` (`core/utils/blind_index.py`) on `Student`/`Person`/`IseopStudent`, non-PII `dropout_reason_category` on `Student`, `CONCURRENTLY` migrations dropping both dead 31 MB indexes, `pipeline.E001`/`E002` Django checks, and non-destructive `backfill_national_id_hashes` command.
  - **Standing rule — `national_id_hash` MUST stay NON-UNIQUE:** Live `tesc_db` (2026-12-25) has `1,793` intra-institution shared-NID groups (`528` different enrollment years, `12` regular+ISEOP pairs, `1,257` same-year non-ISEOP) and `926` cross-institution shared NIDs (`112,911` distinct non-empty NIDs). Real learners legitimately hold multiple rows across years/courses/colleges. Uniqueness stays on `(institution_id, student_id)`; `idx_student_inst_nid_hash` is strictly non-unique and `backfill_national_id_hashes` never deletes or merges rows.
- **Postgres configuration & stats:** Currently stock defaults (`shared_buffers=128MB`, `work_mem=4MB`, `effective_cache_size=4GB`, `max_connections=100`, `autovacuum=on`); Django sets `-c jit=off`. Live `ANALYZE VERBOSE;` completed 2026-12-25 (`academic_student` `n_live_tup` restored `22` → `118,251`).
- **Tenant / Demo isolation:**
  - Postgres RLS migration exists (`academic/migrations/0002_rls_policy.py`) plus Django `RLSMiddleware` and view-level scoping.
  - National/system-wide queries **must** exclude `is_demo = True` (`ZCHPC`) unless explicitly scoped to a single `institution_id`.
- **Canonical student counting (`academic/services/student_counts.py`):**
  - Regular students = `academic_student` excluding ISEOP copy rows (`iseop_copy_q()`).
  - Total learners = `regular_students + IseopStudent`.
  - Currently enrolled = `program.duration > 0 AND enrollment_year + program.duration > current_year`.
  - True dropouts = `Dropout` + `Withdrawn` (never `'Inactive'`, which represents superseded re-enrollments).

## Migration Conventions

- Follow `Principal_Engineer/engineering-guides/6. Database Engineering.md`:
  - Expand-and-Contract for any breaking column/index/constraint change (blue/green deploys run old and new app code against the same DB).
  - Use `CREATE INDEX CONCURRENTLY` / `DROP INDEX CONCURRENTLY` in non-atomic migrations (`atomic = False`).
  - Prefer `TIMESTAMPTZ` and `JSONB`; keep transactions short and outside file/network I/O.

## Planned Medallion Pipeline (`docs/data-engineering-pipeline-spec.md`)

- **Bronze (`backend/pipeline/`):** `ReportingPeriod`, `IngestionBatch`, `IngestionQuarantineRow` + immutable `media/bronze/<inst>/<entity>/<YYYY>/<MM>/<batch_id>_<filename>` archive + SHA-256 idempotency.
- **Silver (Phase 2 TDD complete locally):** Declarative `PipelineRegistry` (`StudentsAdapter` + `IngestionModuleAdapter`), `national_id_hash` blind index (**non-unique**), `dropout_reason_category` (non-PII), `last_batch` nullable lineage FK on 10 core Silver models (`Student`, `StudentEnrollment`, `Graduate`, `IndustryPlacement`, `StudentScholarship`, `StudentInclusivity`, `Facility`, `Staff`, `Program`, `IseopStudent`), chunked 500-row Celery upserts on `ingestion` queue, and `/api/pipeline/` Quarantine Resolver API.
- **Gold (`analytics` schema, Phase 3 TDD complete locally):** 8 dbt-compatible versioned SQL models in `backend/analytics_sql/` (`dim_institution`, `dim_program`, `fct_enrollments`, `mart_institution_kpis`, `mart_enrollment_trends`, `mart_dropout_analysis`, `mart_cohort_completion`, `mart_submission_compliance`) managed by `GoldMartManager` (`REFRESH MATERIALIZED VIEW CONCURRENTLY`), `GoldMartRefreshLog`, debounced post-batch + nightly `02:30 UTC` Celery Beat refresh, and `AnalyticsReadRouter` ready for Patroni HA read-replica routing (`:5001`).
- **Governance & Maintenance (Phase 4 TDD complete locally):** Weighted 0–100 Institution DQ Scorecard (`pipeline/governance.py`, never penalizing multi-year/cross-college progressions), post-validation anomaly gates (`pipeline/anomalies.py`), Prometheus text exporter (`/api/pipeline/metrics/`), nightly `03:00 UTC` scorecard task, and `audit_trail_maintenance` command (monthly `RANGE` partitioning DDL plan + gzipped archival).

## Cross-References

- `Database_and_State/TESC-2026-12-25-fernet-unique-index-bloat-and-stale-pg-stats.md`
- `Backend_and_API/TESC-2026-12-25-analytics-metric-drift-and-overwrite-bugs.md`
- `DevOps_and_Infrastructure/TESC-2026-12-25-prod-dual-daemon-rollback-and-ha-node-missing.md`
- `reports/TESC-2026-12-25-data-engineering-pipeline-architecture-spec.md`
