# TESC Medallion Data Engineering Pipeline — Phases 0–4 TDD Implementation

**Date:** 2026-12-25
**Project:** TESC (ScalarEye)
**Type:** Architecture Implementation / Refactor
**Status:** Deployed to idle `green` (`8dfe85c`) & live-verified on `tesc-prod` (`active_color=blue` untouched pending cutover approval)

## Summary
Implemented the full five-phase **PostgreSQL-native Medallion Data Engineering Pipeline (Bronze → Silver → Gold + Governance/Observability)** specified in `docs/data-engineering-pipeline-spec.md` using strict **RED → GREEN** TDD across Phases 0–4. Live non-blocking `ANALYZE VERBOSE;` was also executed on `tesc-main-db-1`, restoring accurate row estimates across all top tables.

## Context / Trigger
Following the Option C architecture audit and the root-cause realization documented in `Architecture_and_Design/TESC-2026-12-25-system-misclassified-as-crud-instead-of-data-pipeline.md`, the user directed step-by-step TDD implementation of Phases 0, 1, 2, 3, and 4.

## Scope
- **Included:** Phase 0 (metric truth + dead task removal + live `ANALYZE`), Phase 1 (blind-index privacy/identity + non-unique domain rule + Bronze `backend/pipeline/` registry + `E001`/`E002` checks), Phase 2 (Silver `last_batch` lineage + declarative `PipelineRegistry` + chunked 500-row upserts + Celery queues + 9 `/api/pipeline/` endpoints + shared media volume), Phase 3 (8 Gold SQL materialized views + `GoldMartManager` + debounced/nightly refresh + `AnalyticsReadRouter` + `/api/analysis/*` rewiring), Phase 4 (anomaly gates + weighted 0–100 DQ Scorecard + compliance/progression APIs + Prometheus metrics + audit-trail partitioning/archival CLI).
- **Excluded:** No deployment to `tesc-prod`, no edits to `.sha_green`, no Postgres restart (`shared_buffers`/`work_mem` tuning pending planned window), and no destructive edits to live `tesc_db` data.

## Decisions & Findings
1. **Standing Domain Rule — `national_id_hash` MUST stay NON-UNIQUE:** Verified live `tesc_db` has `112,911` distinct non-empty NIDs, `1,793` intra-institution shared-NID groups (`528` different enrollment years, `12` regular+ISEOP, `1,257` same-year non-ISEOP), and `926` cross-institution shared NIDs. Backfills never delete/merge; uniqueness remains on `(institution_id, student_id)`; multi-year/cross-college matches represent legitimate progression.
2. **Real TDD catches during execution:**
   - Phase 2's 600-student bulk CSV upload achieved **`57` total SQL queries** end-to-end (`< 0.1 queries/row` vs `2,400+` per-row previously).
   - Phase 3 caught a duplicate edit block in `pipeline/views.py`.
   - Phase 4 caught DRF's global `SingleSessionJWTAuthentication` returning `401` on valid Prometheus `Bearer <METRICS_SCRAPE_TOKEN>` requests (fixed via `perform_authentication()`).
3. **Zero Fernet decryption on analytical hot paths:** `DropoutAnalysisView` now reads pre-classified `dropout_reason_category` / Gold mart `mart_dropout_analysis` with zero `MultiFernet.decrypt` calls; `StudentService` dedupe uses O(1) SQL `national_id_hash` lookup.

## Changes Made
- **Phase 0:** `analysis/stats_views.py`, `analysis/views/students_views.py`, `reports/engine.py`, `academic/tasks.py`, `analysis/tests.py`, `reports/tests.py`; live `ANALYZE VERBOSE;` on `tesc-main-db-1`.
- **Phase 1:** `core/utils/blind_index.py`, `academic/services/dropout_reasons.py`, `core/settings.py`, `academic/models.py` (+ `0035/0036/0037`), `users/models.py` (+ `0008`), `iseop/models.py` (+ `0008`), `academic/services/student_services.py`, `pipeline/{models,checks,apps,storage,admin,tests}.py`, `pipeline/migrations/0001_initial.py`, `pipeline/management/commands/backfill_national_id_hashes.py`.
- **Phase 2:** `last_batch` lineage FKs (`academic/0038`, `staff/0015`, `faculties/0014`, `iseop/0009`), `pipeline/{registry,engine,tasks,serializers,views,urls,test_silver_api}.py`, `core/urls.py`, `docker-compose.bluegreen.yml` (worker queues + shared media bind-mount + singleton `celery-beat` profile).
- **Phase 3:** `analytics_sql/01..08_*.sql`, `pipeline/{gold,gold_queries,test_gold_marts}.py`, `pipeline/migrations/0002_goldmartrefreshlog.py`, `pipeline/management/commands/refresh_gold_marts.py`, `core/db_routers.py`, Gold-wired `analysis/*` & `/api/pipeline/gold/{status,refresh,cohorts}/`.
- **Phase 4:** `pipeline/{anomalies,governance,metrics,test_phase4_governance}.py`, `pipeline/management/commands/audit_trail_maintenance.py`, `/api/pipeline/{compliance,governance/scorecards,governance/progression,metrics}/`, `compute_dq_scorecards_task` + nightly `03:00 UTC` Beat schedule.

## Verification
- `pipeline.test_phase4_governance`: 7/7 ok (after `MetricsScrapeTokenAuthentication` fix).
- `pipeline.test_gold_marts`: 8/8 → 9/9 ok (added Postgres DDL lint test).
- `pipeline.test_silver_api`: 9/9 ok.
- `pipeline.tests`: 15/15 ok.
- `analysis.tests` + `reports.tests`: 15/15 ok.
- Regressions (`tests.test_tenant_isolation`, `tests.test_domain_models`, `tests.test_input_validation`): 11/11 ok.
- `pytest tests/test_bluegreen_deployment.py`: 7/7 ok.
- `manage.py check`: 0 issues (0 silenced); `makemigrations --check --dry-run academic staff iseop pipeline`: no changes detected.

## Idle `green` Deployment & Live Verification (2026-12-25)
- **Commits pushed (`feat/institutional-editorial-ui`):** `8423718` (Phases 0–4 + `!backend/analytics_sql/*.sql` `.gitignore` exception; `.sha_green` excluded) and `8dfe85c` (Postgres JSONB cast + `NUMERIC` `ROUND` fix).
- **Pre-update backups on `tesc-prod`:**
  - `backups/tesc_db_pre_medallion_20261225_195335.dump` (`72M`, `pg_restore --list`: `625` TOC entries)
  - `backups/tesc_db_pre_medallion_20261225_195335.sql` (`147M`)
  - `.env.pre-medallion-20261225_195335` (`chmod 600`)
- **Secrets provisioned (append-only, never printed):** `NID_BLIND_INDEX_KEY`, `METRICS_SCRAPE_TOKEN` (`has_NID_KEY=True`, `has_METRICS_TOKEN=True` verified in `backend-green`).
- **Deploy & migrations:** `bluegreen-deploy.sh` passed compose-color and expand/contract gates; all 4 `green` containers healthy on `:8dfe85c`; `active_color=blue` untouched. All **11 migrations** applied (`0` pending).
- **Non-destructive blind-index backfill:** `users.Person=117,768`, `academic.Student=116,590`, `iseop.IseopStudent=1,849`, `dropout_reason_category=497` (`total updated=236,704`). `Student.objects.count() == 118,251` preserved (0 rows deleted). `--check-duplicates`: `intra_institution_duplicate_groups=1,793`, `cross_institution_duplicate_hashes=926` (exact match to pre-migration audit).
- **Dead Fernet index cleanup:** `academic_student_national_id_key` (`31 MB`) and `academic_student_national_id_60ea4415_like` (`31 MB`) dropped (`0` rows found). New **non-unique** blind indexes: `idx_student_inst_nid_hash` (`16 MB`), `idx_student_nid_hash` (`15 MB`, already `947` scans). `academic_student`: `121 MB` heap + `79 MB` indexes (`200 MB` total, heap temporarily includes MVCC dead tuples from backfill pending autovacuum); DB total: `404 MB` (including ~25 MB across 8 Gold materialized views).
- **Gold materialized views (`refresh_gold_marts --ensure --trigger deploy`):** `refreshed=8 failed=0` (~2.76s total):
  - `dim_institution`: `30` rows (`9 ms`, `32 kB`)
  - `dim_program`: `1,988` rows (`48 ms`, `392 kB`)
  - `fct_enrollments`: `118,294` rows (`2,295 ms`, `24 MB`)
  - `mart_institution_kpis`: `30` rows (`68 ms`, `72 kB`)
  - `mart_enrollment_trends`: `234` rows (`81 ms`, `64 kB`)
  - `mart_dropout_analysis`: `39` rows (`45 ms`, `32 kB`)
  - `mart_cohort_completion`: `3,564` rows (`196 ms`, `640 kB`)
  - `mart_submission_compliance`: `0` rows (`18 ms`, `16 kB`)
- **Live Gold metric parity:** `gold_dashboard_stats.total_students=117,953` (`29` real institutions), `gold_student_distribution` sums to **`117,953`** (`Polytechnic=57,051`, `Teachers College=49,455`, `Industrial Training=11,447`), `gold_dropout_total=570` (`male=301`, `female=269`).
- **Audit trail stats:** `total_rows=162,868 retention_days=365 eligible_for_archive=0`.
- **Proxy round-trip & worker checks:** `https://tesc-staging.zchpc.ac.zw/` (`200`), `https://tesc-inst-staging.zchpc.ac.zw/` (`200`), `https://tesc.zchpc.ac.zw/` (`200`, prod untouched); `celery-worker-green` ready on queues `analytics`, `default`, `ingestion`.
- **Nightly backup cron (verified active):** `0 2 * * * backup_to_staging.sh` delivers `147M` dumps to `tesc-staging` (`10.50.1.37:/home/user/tesc_backups/`); 8 consecutive nights present (`2026-12-18`–`2026-12-25`), today's SHA-256 matches prod byte-for-byte (`f126b107be9a9693d216f77641102fa649faf1ccf5e48e601bab37960d85c071`).

## Option 2: Pipeline & Governance UIs on Staging (`b7ba64a`, 2026-12-25)
- **Backend:** Added `GET/POST /api/pipeline/periods/` (`ReportingPeriodSerializer`, `ReportingPeriodListCreateView`, superuser-only POST; `pipeline` test suite **`41/41` OK**).
- **Institution Portal (`inst/`, `/dashboard/pipeline`):** Built `DataPipeline.tsx` + 6 modular components under `inst/src/components/pipeline/` + `pipeline.services.ts` (all 14 registered entities, template download, SHA-256 409 conflict w/ force reprocess, approval banner, 3s polling batch history, quarantine XLSX export & inline row resolve, DQ quality strip, compliance calendar). Linked from sidebar (`Data Pipeline`) and `Students` page (`Pipeline & Batches`). Tests: **`44/44` Vitest OK**; Vite build clean (`index-D_GCi5CV.js`).
- **HQ Portal (`frontend/`, `/pipeline`):** Built `DataPipelineGovernance.tsx` + 6 modular panels under `frontend/src/components/pipeline/` (Gold marts + refresh trigger, DQ scorecards leaderboard, Compliance matrix + New Reporting Period modal, Cohort completion explorer, Zero-PII progression/advisory tables, All batches log). Added `is_superuser` bypass in HQ sidebar & `PermissionGuard`. Tests: **`14/14` Vitest OK**; Vite build clean (`index-DaRwqxo0.js`).
- **Staging verification:** All 4 `green` containers healthy on `b7ba64a` (`active_color=blue` untouched); `0` pending migrations; `GET /api/pipeline/periods/` returns `401` (live, auth-gated); served bundles on `tesc-staging.zchpc.ac.zw` (`index-DaRwqxo0.js`) and `tesc-inst-staging.zchpc.ac.zw` (`index-D_GCi5CV.js`) verified containing the new routes and UI strings.

## Inline Institution UX Refactor (`94fa572`) & Real-File E2E Upload Verification (2026-12-25)
- **Inline refactor (`94fa572`):** Per user feedback, moved DQ grade badge, live batch status, anomaly approval banner, quarantine drawer, and Bronze→Silver bulk upload directly inside `Students`, `Programs`, `Faculties`, `Facilities`, `Placements`, `Scholarships`, `Inclusivity`, `Mobility`, `InCountryTransfers`, `Staff`, `Graduates`, and `Dashboard` (`EntityPipelineBar`, `PipelineUploadBody`, `PipelineUploadDialog`, upgraded `BulkUploadResolver` without nested dialogs). Removed standalone `Data Pipeline` from sidebar while keeping `/dashboard/pipeline` reachable via `All Batches & Compliance`. `inst/` tests: **`44/44` OK**; deployed to idle `green` (`index-B5fbltKe.js` verified live).
- **Live E2E tests against demo `ZCHPC` (`id=21`, `is_demo=True`) through `https://tesc-inst-staging.zchpc.ac.zw/api/pipeline/`:**
  1. `bulk_students_autocreate7.xlsx` (250 real Polytechnic rows → Teachers College demo): `UPLOAD 202` (`sha_match=True`, Bronze saved on shared disk) → `HIGH_QUARANTINE_RATE_ANOMALY` (`250/250`) → `AWAITING_APPROVAL` → approved → `COMPLETED_WITH_QUARANTINE` (`29 ms`) → XLSX export `200` (`24,863 bytes`) → Scorecard updated (`C`, `75.0`, `open_err=250`).
  2. Real-derived 20-row mixed `.xlsx` (15 valid + 5 injected errors mapped to `Diploma in Education (Primary) Junior`): `UPLOAD 202` → `valid=16, quarantined=4`, `HIGH_QUARANTINE_RATE_ANOMALY (20%)` → approved → **`created_rows=16` (`68 ms`)**, `last_batch_id` stamped on `16/16`, `national_id_hash` populated on `15/15` non-empty NIDs, XLSX export `200` (`5,590 bytes`), duplicate SHA-256 **`HTTP 409`**, Scorecard updated (`A`, `94.97`, `open_err=4`).
- **Surgical cleanup & baseline restoration:** Deleted all `16` test students, both batches, all quarantine rows, and all Bronze `.xlsx`/`.staged.json` files; refreshed Gold marts. Verified exact restoration: `total_students=118,251`, `total_persons=118,251`, `ZCHPC=341`, `faculties=26`, `departments=110`, `programs=11`, `batches=0`, `bronze_files=0`, `gold_total_students=117,953`, `gold_total_dropouts=570`.
- **Real findings logged:** `Backend_and_API/TESC-2026-12-25-e2e-upload-status-enum-and-error-code-findings.md` (`PENDING` vs `QUEUED` enum drift, `INVALID_STUDENT_ID` classifier precedence, blank `national_id` validation policy, and `StudentsAdapter` `Person` linkage check).

## Follow-ups / Deferred
- User review & explicit approval before running `CONFIRM_CUTOVER=yes scripts/bluegreen-cutover.sh` to promote `green` (`8dfe85c`) to production traffic.
- Planned low-traffic DB restart to tune `shared_buffers`/`work_mem`/autovacuum and execute `users_audittrail` monthly partitioning.
- Add PostgreSQL 15 CI service container so Gold SQL dialect drift is caught in CI (see `Database_and_State/TESC-2026-12-25-gold-mart-sql-sqlite-postgres-type-drift.md`).
- Address `tesc-staging` `/` disk at `87%` (`17G` free) and harden `backup_to_staging.sh` (`set -o pipefail`, min-size check, `.env` backup).

## References
- `/home/shadowe/Projects/TESC/docs/data-engineering-pipeline-spec.md`
- `Architecture_and_Design/TESC-2026-12-25-system-misclassified-as-crud-instead-of-data-pipeline.md`
- `Backend_and_API/TESC-2026-12-25-analytics-metric-drift-and-overwrite-bugs.md`
- `Database_and_State/TESC-2026-12-25-fernet-unique-index-bloat-and-stale-pg-stats.md`
- `Database_and_State/TESC-2026-12-25-gold-mart-sql-sqlite-postgres-type-drift.md`
- `reports/TESC-2026-12-25-data-engineering-pipeline-architecture-spec.md`

---

**Completed By:** Antigravity
**Duration:** 1 session (Phases 0–4 strict TDD)
