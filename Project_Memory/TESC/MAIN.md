# TESC / ScalarEye — Memory Index

**Last updated:** 2026-12-25  
**Project repo:** `/home/shadowe/Projects/TESC`  
**One-line what-it-is:** National-scale higher education sector management system for Zimbabwe (ZCHPC), providing institution-scoped operations and national superadmin analytics across universities, polytechnics, and colleges.

Read this file first, every session, before touching the codebase. It should be enough to understand what the project is and why it's built the way it is without reading source. If something here is stale or wrong, fix it in the same session you notice — don't leave it for later.

## What this project is
TESC (product name **ScalarEye**) is a national-scale tertiary education record-keeping and analytics platform for Zimbabwe (ZCHPC). It replaces fragmented paper/Excel institutional record-keeping with a single system of record for students, staff, academic structures, programs, graduates, scholarships, placements, and innovation hubs. It features a single Django REST API serving two separate React frontends: one for institution administrators (`inst/`) with strict institution-scoped data isolation, and one for national superadmins (`frontend/`) for system-wide cross-institutional analytics and administration.

## Current state
- **Production & Staging (Blue-Green on `tesc-prod`):** All four public domains route through CloudPanel TLS termination to `http://10.50.200.35:80` (`tesc-main-nginx-1`). Blue-green stateless app pairs (`backend-{blue,green}`, `celery-worker-{blue,green}`, `frontend-client-v2-{blue,green}`, `frontend-admin-v2-{blue,green}`) share singleton `db`, `redis`, and `nginx` on `tesc-prod` (`10.50.200.35`), built directly on `tesc-prod` (no longer staging-VM tarball SFTP). Active color serves `tesc.zchpc.ac.zw` and `tesc-inst.zchpc.ac.zw`; inactive color serves `tesc-staging.zchpc.ac.zw` and `tesc-inst-staging.zchpc.ac.zw`.
- **`tesc-staging` VM (`10.50.1.37`):** Retired to backup-only + staged HA DB cluster member (Patroni `pg-staging` + `etcd` + HAProxy, paired with `erp-vm` `10.50.14.12` as 3rd etcd arbiter and `tesc-prod` `10.50.200.35` when healthy).
- **Live Health (verified 2026-12-25):** All 4 public HTTPS endpoints return `200`, JS/CSS assets `200`, `/api/academic/institutions/` `200` (`30` institutions), `tesc-main-db-1` healthy (`118,251` students, `0` pending migrations), Redis `PONG`, Celery processing tasks. Nightly backup cron (`0 2 * * * backup_to_staging.sh`) verified active: 8 consecutive `147M` dumps on `tesc-staging` (`10.50.1.37:/home/user/tesc_backups/`, `2026-12-18`–`2026-12-25`), today's SHA-256 matches prod byte-for-byte (`f126b107...0d85c071`). Pre-medallion backups saved on `tesc-prod`: `backups/tesc_db_pre_medallion_20261225_195335.{dump,sql}` (`625` TOC entries) + `.env.pre-medallion-20261225_195335` (`0600`).
- **Open Critical/High Findings (2026-12-25 audit):**
  - **Critical:** Active cryptominer (`PID 815`, `/var/tmp/8a2b94b4/2961d3ad`) + persistent crontab on `tesc-staging` (`10.50.1.37`), root disk at `87%`. See `DevOps_and_Infrastructure/TESC-2026-12-25-staging-vm-cryptominer-compromise.md`.
  - **High:** After the Dec 7 dual-daemon switch to snap Docker on `tesc-prod`, live containers reverted to Nov 11 builds (`blue`=`fb2ad45`, `green`=`4b2edec`) even though `/home/user/Documents/TESC-main` is at `c92dae1` (`.sha_blue=c92dae1`, `.sha_green=9a6636d`), `tesc-ha-db`/`tesc-etcd` are missing on `tesc-prod` (degrading HA to 1 Patroni node / 2 of 3 etcd), and the `RequiresMountsFor` systemd drop-in was never created. See `DevOps_and_Infrastructure/TESC-2026-12-25-prod-dual-daemon-rollback-and-ha-node-missing.md`.
  - **High:** `DEBUG=True` is set in runtime env for both `backend-blue` and `backend-green`, exposing Django's HTML 404 debug page on `/api/` and disabling `if not DEBUG:` security headers. See `DevOps_and_Infrastructure/TESC-2026-12-25-prod-django-debug-enabled.md`.
  - **Critical (Root Architectural Cause):** TESC was built and shipped as an OLTP CRUD app with bolted-on Excel importers instead of a Data Engineering Pipeline (Bronze → Silver → Gold), causing all ingestion, lineage, quarantine, encryption-indexing, and metric-drift failures below; includes a reusable 6-point cross-portfolio audit checklist. See `Architecture_and_Design/TESC-2026-12-25-system-misclassified-as-crud-instead-of-data-pipeline.md` and `Lessons/CHEAT_SHEET.md` (Lesson #10).
  - **High:** Four live analytics metric-drift bugs verified on `tesc_db` (`student_distribution` dict overwrite `-51%` to `-97.6%`, `dashboard_stats` ISEOP copy mismatch, `DropoutAnalysisView` `7.4×` overcount via `'Inactive'` + demo leak + Python Fernet decrypt on GET, `ReportEngine` missing `is_demo` exclusion). See `Backend_and_API/TESC-2026-12-25-analytics-metric-drift-and-overwrite-bugs.md`.
  - **Medium:** `62 MB` dead random-IV Fernet `national_id` indexes (`idx_scan=0`, zero DB uniqueness) and `last_analyze = NULL` on 24/25 top tables (`n_live_tup=22` on 118,251-row `academic_student`). See `Database_and_State/TESC-2026-12-25-fernet-unique-index-bloat-and-stale-pg-stats.md`.
- **Data Engineering Pipeline Spec & Live Idle-`green` Deploy (2026-12-25):** Full PostgreSQL-native Medallion architecture (Bronze → Silver → Gold) documented in `TESC/docs/data-engineering-pipeline-spec.md` and `reports/TESC-2026-12-25-medallion-pipeline-phases-0-to-4-tdd-implementation.md`; DB architecture memory in `architecture/database-architecture.md`.
  - **Deployed to idle `green` at `8dfe85c` (following `8423718`):** `NID_BLIND_INDEX_KEY` & `METRICS_SCRAPE_TOKEN` provisioned in `.env`; all **11 migrations** applied (`0` pending); non-destructive blind-index backfill completed (`Person=117,768`, `Student=116,590`, `IseopStudent=1,849`, `dropout_reason_category=497`; `Student.objects.count()=118,251` preserved; `1,793` intra-inst / `926` cross-inst shared-NID groups); **62 MB** dead Fernet indexes dropped and replaced by **non-unique** `idx_student_inst_nid_hash` (`16 MB`) + `idx_student_nid_hash` (`15 MB`).
  - **Gold Materialized Views Live:** All **8** `analytics.*` materialized views built & refreshed (`refreshed=8 failed=0`, ~2.76s, ~25 MB total); live parity verified (`total_students=117,953`, `student_distribution` sum=`117,953`, `total_dropouts=570`); `audit_trail_maintenance --stats`: `162,868` rows (`0` eligible); `celery-worker-green` consuming `analytics`, `default`, `ingestion`.
  - **Postgres-vs-SQLite drift fixed (`8dfe85c`):** See `Database_and_State/TESC-2026-12-25-gold-mart-sql-sqlite-postgres-type-drift.md`.
- **Local Repo Branch & Staging Deploy:** `feat/institutional-editorial-ui` pushed to GitHub at **`8dfe85c`** (includes Institutional Editorial UI overhaul `55331b4`, login/logo `fd0b911`, TESC branding `97a7ece`, Medallion Pipeline Phases 0–4 `8423718`, Gold SQL Postgres fix `8dfe85c`) and deployed to idle color **`green`** on `tesc-prod` (live on `https://tesc-staging.zchpc.ac.zw/` & `https://tesc-inst-staging.zchpc.ac.zw/`; `active_color=blue` untouched pending cutover approval). `.sha_green` remains untracked locally.
- **Testing:** Standalone smoke test suite (~40 scripts `smoke_test_*.py`), pytest deployment/gate checks (`tests/test_bluegreen_deployment.py`), plus Vitest suites on the frontend.
- **CI/CD:** Manual SSH/compose blue-green build-and-cutover on `tesc-prod` (`scripts/bluegreen-deploy.sh` + `scripts/bluegreen-cutover.sh`).

## Map
- `architecture/` — System topology (Django + Postgres 15 + Redis + Celery + dual React frontends), data models, and institutional isolation mechanics.
- `decisions/` — Architectural decisions: `Student` as single source of truth, `Person` shared identity, `Graduate` table synchronization, Fernet encrypted fields (`national_id`), dual auth flows.
- `implementation/` — Service layer patterns (`<app>/services/`), bulk upload pipeline (pandas + two-step approval), `InstitutionalIsolationMixin`, and frontend query caching patterns.
- `prompts/significant-tasks.md` — Prompts and tasks producing key architecture/refactoring milestones.
- `change-history/` — Architectural history including the frontend refactor phases and report studio demo institution isolation.

## Known gaps / don't trust this for
- Observability: Sentry is integrated on backend, but OpenTelemetry and Prometheus are not yet configured despite the engineering guide target.
- Automated CI/CD: Automated GitHub Actions deployments are not active; deploys are manual runbook operations via SSH/tarballs.
- Contract Testing: No automated pact/contract tests between Django DRF and React apps; rely on smoke test suite against running backend.

## Related
- Bug/issue log entries: `SOFTWARE-ENGINEER` technical-area folders with prefix `TESC-`.
- Reports: `SOFTWARE-ENGINEER/reports/` with prefix `TESC-`.
- Internal project docs: `project_docs/` in the TESC repository.
