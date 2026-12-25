# TESC Medallion Data Engineering Pipeline — Phases 0–4 TDD Implementation

**Date:** 2026-12-25
**Project:** TESC (ScalarEye)
**Type:** Architecture Implementation / Refactor
**Status:** Completed (Locally TDD-verified; pending commit, `NID_BLIND_INDEX_KEY` provisioning & deploy)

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
- `pipeline.test_phase4_governance`: 7/7 ok (after `perform_authentication` fix).
- `pipeline.test_gold_marts`: 8/8 ok.
- `pipeline.test_silver_api`: 9/9 ok.
- `pipeline.tests`: 15/15 ok.
- `analysis.tests` + `reports.tests`: 15/15 ok.
- Regressions (`tests.test_tenant_isolation`, `tests.test_domain_models`, `tests.test_input_validation`): 11/11 ok.
- `pytest tests/test_bluegreen_deployment.py`: 7/7 ok.
- `manage.py check`: 0 issues (0 silenced); `makemigrations --check --dry-run academic staff iseop pipeline`: no changes detected.

## Follow-ups / Deferred
- Review & commit Phases 0–4 on branch in `TESC` (do NOT commit `.sha_green`).
- Provision `NID_BLIND_INDEX_KEY` (`openssl rand -hex 32`) and optional `METRICS_SCRAPE_TOKEN` in `tesc-prod` `.env` before deploying to idle `green`.
- Post-deploy runbook on `tesc-prod`: migrate → `backfill_national_id_hashes` → `backfill_national_id_hashes --check-duplicates` → `refresh_gold_marts --ensure` → `audit_trail_maintenance --stats`.
- Planned low-traffic DB restart to tune `shared_buffers`/`work_mem`/autovacuum and execute `users_audittrail` monthly partitioning.

## References
- `/home/shadowe/Projects/TESC/docs/data-engineering-pipeline-spec.md`
- `Architecture_and_Design/TESC-2026-12-25-system-misclassified-as-crud-instead-of-data-pipeline.md`
- `Backend_and_API/TESC-2026-12-25-analytics-metric-drift-and-overwrite-bugs.md`
- `Database_and_State/TESC-2026-12-25-fernet-unique-index-bloat-and-stale-pg-stats.md`
- `reports/TESC-2026-12-25-data-engineering-pipeline-architecture-spec.md`

---

**Completed By:** Antigravity
**Duration:** 1 session (Phases 0–4 strict TDD)
