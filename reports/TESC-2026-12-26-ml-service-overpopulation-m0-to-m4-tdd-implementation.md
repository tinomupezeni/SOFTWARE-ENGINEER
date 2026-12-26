# TESC Standalone Zero-PII ML Service & Overpopulation Forecasting (Phases M0–M4)

**Date:** 2026-12-26
**Project:** TESC / ScalarEye
**Type:** Architecture Decision & TDD Implementation
**Status:** Completed & Deployed to Staging (`green` + `ml-service` at `85ad990`; `active_color=blue` untouched)

## Summary
Implemented the full standalone, zero-PII ML serving architecture (`ml-service/`) and end-to-end overpopulation & capacity forecasting pipeline (`overpopulation_forecast`) across Phases M0–M4 using strict TDD. The service isolates numerical/ML dependencies outside Gunicorn, reads strictly aggregated Gold materialized views through a dedicated read-only PostgreSQL role (`tesc_ml_ro`), enforces 4-layer Zero-PII barriers, supports SHA-256-verified atomic model hot-swaps and rollbacks with zero dropped requests, caches snapshots in Django for single-query tenant-isolated reads, exposes interactive What-If planners in both HQ and Institution portals, and tracks post-intake accuracy drift with Prometheus gauges and HQ staleness/drift alerts.

## Context / Trigger
Following deployment of the PostgreSQL-native Medallion Data Engineering Pipeline (Bronze → Silver → Gold) and inline institution DQ UX (`023baf1`), TESC had clean aggregated marts capable of powering enrollment and capacity forecasting. An audit of live `tesc_db` (`117,910` non-demo regular students across `29` institutions; `25 GiB` RAM available on `tesc-prod`) showed strong readiness for overpopulation forecasting (`100%` seat capacity, `95%` facility capacity, `27/29` institutions with `>= 3` intake years), while revealing two critical guards: unreported staff (`teaching_staff_active = 0`) and ScalarEye sequential onboarding jumps (`2021–2026`). Dropout prediction was deferred to Model #2 because `16/29` colleges report `0` dropouts.

## Scope
**Included (all local, uncommitted in `TESC`):**
- **M0:** 9th Gold mart `analytics.mart_facility_capacity`, `provision_ml_role` Django management command (`tesc_ml_ro`), `ml-service/` FastAPI foundation, fail-fast secret/token startup checks, W3C JSON trace logging, `PIIGuardViolation` validators, `ModelPlugin` protocol, `<= 2.0s` read-only DB probe, and Prometheus `/metrics`.
- **M1:** Hybrid `overpopulation_forecast` model package (`schema.py`, `features.py`, `cohort_rollforward.py`, `forecasters.py`, `backtest.py`, `plugin.py`) and offline `train_cli.py` with SHA-256 bundle export.
- **M2:** Immutable `ModelRegistry` (`registry.py`) with SHA-256 checks, pre-promotion canary smoke check + latency budget, `os.fsync` + `os.replace` atomic `active.json` swaps, multi-worker mtime sync, internal `promote`/`rollback`/`predict`/`simulate` FastAPI routes, and singleton `ml-service` definition in `docker-compose.bluegreen.yml`.
- **M3:** Expand-only `CapacityForecastSnapshot` + migration `0003`, nightly `03:30` UTC Celery sync, thin zero-PII `MLServiceClient`, tenant-isolated DRF API (`GET` cached in 1 SQL query, `POST /simulate/` with `503` fallback, superuser-only `POST /sync/`), HQ **Overpopulation & What-If** tab (`frontend/`), and Institution **Capacity Outlook** card (`inst/`).
- **M4:** Expand-only `ForecastDriftEvaluation` + migration `0004`, actual-vs-predicted WAPE/sMAPE/PI80 evaluator (`pipeline/drift.py`), nightly `04:00` UTC beat task, Prometheus drift/staleness alert gauges (`pipeline/metrics.py`), superuser drift endpoints, and HQ drift/staleness banner with `"Evaluate Drift"` trigger.

**Explicitly excluded:**
- Production/staging deployment and `bluegreen-cutover.sh` (awaiting user review and explicit deploy instruction).
- Dropout/attrition risk model (`Model #2`) and graduate supply forecast (`Model #3`) — deferred until reporting coverage improves.
- Any modification of existing `national_id_hash` non-unique indexing or blank historical `national_id` handling.

## Method
- Audited live `tesc_db` schema and host capacity before writing architecture spec (`docs/ml-service-overpopulation-spec.md`).
- Delivered strictly phase-by-phase (M0 → M4) with TDD unit, integration, contract, concurrency, and Zero-PII negative tests at every gate.
- Verified Gold SQL column names verbatim against `backend/analytics_sql/*.sql` to prevent schema drift.
- Used `scikit-learn`'s `HistGradientBoostingRegressor(loss="quantile")` instead of an external `lightgbm` binary to guarantee clean wheels on Python 3.14 and `python:3.11-slim`.

## Decisions & Findings
1. **Standalone container (`ml-service`) with NO `env_file` and NO `ports`:** Keeps OLTP encryption keys (`CRYPTOGRAPHY_KEY(S)`, `NID_BLIND_INDEX_KEY`, `DJANGO_SECRET_KEY`) physically out of ML runtime and blocks public exposure (`tesc-main_main_net` internal DNS only, `mem_limit: 2g`, `cpus: 2.0`, `profiles: ["ml"]`).
2. **4-layer Zero-PII enforcement:** (1) `tesc_ml_ro` DB role grants `SELECT` strictly on 6 aggregated Gold views (`dim_institution`, `dim_program`, `mart_institution_kpis`, `mart_enrollment_trends`, `mart_cohort_completion`, `mart_facility_capacity`, excluding `fct_enrollments` and `public.*`), (2) fail-fast startup rejection of leaked OLTP secrets, (3) runtime `PIIGuardViolation` allowlist/denylist gates on views, columns, and request/artifact payloads, (4) `X-ML-Service-Token` HMAC auth + trace-only JSON logs.
3. **Hybrid two-component forecaster beats naive baseline:** Combining deterministic cohort roll-forward (Empirical Bayes shrunk retention, `pseudo_count=30`) with clipped damped-trend intake demand (`phi=0.7`, YoY clipped `[-0.30, +0.40]`) achieved **WAPE `0.0771`** (vs naive `0.1027`, `hist_gbdt_quantile` `0.1016`, `ridge_panel` `0.1079`), sMAPE `0.0884`, and PI80 coverage `79.3%` on the 29-college synthetic expanding-window backtest (`2024–2026`).
4. **Honest missing-staff guard:** Zero or missing `teaching_staff_active` never yields `0` lecturer deficit; API, snapshots, and both UIs emit `staff_data_status="MISSING"`, `projected_lecturer_deficit=null`, and explicit `"Staff data missing"` / `"Upload staff data to calculate"` labels.
5. **Single-query cached reads & tenant isolation:** `GET /api/pipeline/forecasts/overpopulation/` executes **1 SQL query** (`select_related("institution")`), ignores client `institution_id` for non-superusers, and `POST .../simulate/` forces caller `institution_id` with graceful `503 ML_SERVICE_UNAVAILABLE`.
6. **Zero-downtime multi-worker hot-swap:** `ModelRegistry` runs SHA-256 verification, deserialization, and canary smoke checks outside `RLock`, atomically swaps `active.json` via `os.fsync` + `os.replace`, and syncs across workers via `mtime_ns`.

## Changes Made
- **Spec & Docs:** `TESC/docs/ml-service-overpopulation-spec.md`.
- **Backend (`TESC/backend/`):**
  - `analytics_sql/09_mart_facility_capacity.sql`, `pipeline/gold.py`, `pipeline/management/commands/provision_ml_role.py`
  - `pipeline/models.py`, `pipeline/migrations/0003_capacityforecastsnapshot.py`, `pipeline/migrations/0004_forecastdriftevaluation.py`
  - `pipeline/ml_client.py`, `pipeline/drift.py`, `pipeline/tasks.py`, `pipeline/metrics.py`, `pipeline/serializers.py`, `pipeline/views.py`, `pipeline/urls.py`, `core/settings.py`
  - Tests: `pipeline/test_gold_marts.py`, `pipeline/test_forecasts_m3.py`, `pipeline/test_drift_m4.py`
- **Standalone ML Service (`TESC/ml-service/`):**
  - `Dockerfile`, `requirements.txt`, `app/{config,logging_utils,privacy,plugins,db,auth,metrics,registry,main,train_cli}.py`
  - `app/models/overpopulation/{schema,features,cohort_rollforward,forecasters,backtest,plugin}.py`
  - Tests: `tests/test_m0_foundation.py`, `tests/test_m1_overpopulation.py`, `tests/test_m2_registry_and_api.py`
- **Infra & Guardrails:** `docker-compose.bluegreen.yml`, `.gitignore` (`ml_models/`), `tests/test_bluegreen_deployment.py`.
- **HQ Frontend (`TESC/frontend/`):** `src/services/pipeline.services.ts`, `src/services/pipeline.services.test.ts`, `src/components/pipeline/OverpopulationForecastPanel.tsx`, `src/pages/DataPipelineGovernance.tsx`.
- **Institution Frontend (`TESC/inst/`):** `src/services/pipeline.services.ts`, `src/services/pipeline.services.test.ts`, `src/components/pipeline/CapacityOutlookCard.tsx`, `src/pages/Dashboard.tsx`.

## Verification
- **`ml-service/.venv/bin/pytest -v`:** **22 passed** (`8` M0 + `7` M1 + `7` M2, including 40 concurrent predictions across live promote+rollback with `0` errors).
- **`python3 scripts/check_compose_colors.py`:** passed.
- **`backend/.venv/bin/pytest tests/test_bluegreen_deployment.py -v`:** **8 passed** in `0.21s`.
- **`USE_SQLITE=True backend/.venv/bin/python manage.py test pipeline -v 2`:** **55 passed** in `107.13s` (including `10` Gold mart tests, `5` M3 forecast/tenant/query-budget tests, `5` M4 drift/staleness/Prometheus tests).
- **`frontend/` `npm run test && npm run build`:** **6/6 test files (16 tests) passed** + Vite build clean (`dist/assets/index-DhOpbl4b.js`).
- **`inst/` `npm run test && npm run build`:** **10/10 test files (45 tests) passed** (`AddStudentDialog` 8/8 clean on isolated rerun) + Vite build clean (`dist/assets/index-BvAd1Tvt.js`).
- **`python -m app.train_cli --synthetic-fixture`:** exited `0`, emitted SHA-256 verified bundle (`model.joblib`, `manifest.json`, `metrics.json`, `backtest_predictions.csv`).

### Live Staging Deploy & Real-Data Verification (`tesc-prod`, `85ad990`)
- **Commit & Deploy:** Committed and pushed `85ad990` to `feat/institutional-editorial-ui`; provisioned `ML_DB_USER`, `ML_DB_PASSWORD`, `ML_SERVICE_TOKEN`, `TESC_ML_MODELS_DIR` in `.env` (`0600`, no values printed); deployed idle `green` (`backend-green`, `celery-worker-green`, `frontend-client-v2-green`, `frontend-admin-v2-green`) + singleton `ml-service` (`tesc-ml-service:85ad990`, healthy, `active_color=blue` untouched).
- **Migrations & Gold Marts:** Applied `pipeline.0003_capacityforecastsnapshot` and `pipeline.0004_forecastdriftevaluation` (`0` pending); `refresh_gold_marts --ensure` → **`refreshed=9 failed=0`** (`mart_facility_capacity`: `194` rows in `17ms`).
- **Live Zero-PII DB Boundary Proof (as `tesc_ml_ro` inside `ml-service`):**
  - `SELECT COUNT(*) FROM analytics.mart_facility_capacity` → **`194`** (allowed).
  - `SELECT COUNT(*) FROM public.academic_student` → **`InsufficientPrivilege`** (blocked).
  - `SELECT COUNT(*) FROM analytics.fct_enrollments` → **`InsufficientPrivilege`** (blocked).
  - `GET /health/ready` → `200 {"status":"ready","db":"ok","models_loaded":1}` after promotion.
- **Live Training & Backtest (`postgres_gold_ro`, `2012–2026`, `185` panel rows, `27` active colleges, eval `2024–2026`):**
  - `naive_carry_forward` *(winner, `gates_passed=True`)*: WAPE `0.3629`, sMAPE `0.4365`, PI80 coverage `93.8%`.
  - `damped_trend` *(rejected: `0.3774 > 0.3629*1.02`)*: WAPE `0.3774`, sMAPE `0.4360`, PI80 coverage `93.8%`.
  - `hist_gbdt_quantile`: WAPE `0.4092`, sMAPE `0.4366`, PI80 coverage `77.8%`.
  - `ridge_panel`: WAPE `0.4108`, sMAPE `0.4719`, PI80 coverage `90.1%`.
- **Promotion, Sync, Simulation & Drift:** Promoted `2026.12.26-083152-naive-carry-forward` (SHA-256 `ff5e5a09...fad4938`); synced **`87`** rows (`29 × 3` horizons, `125.44ms` inference); verified `MISSING_STAFF_GUARD_OK count=18/29` (`projected_lecturer_deficit=None`); live What-If (`WESTGATE ITC`, `+1000` seats) reduced utilization `402.64% → 241.58%` in **`70.1ms`**; drift status healthy (`is_stale=False`, `staleness_seconds=0`); Prometheus `tesc_ml_forecast_*` gauges active.
- **Proxy & Served-Asset Truth Checks:** `tesc-staging.zchpc.ac.zw` serving `/assets/index-DhOpbl4b.js` (`200`, no `localhost` leaks); `tesc-inst-staging.zchpc.ac.zw` serving `/assets/index-BvAd1Tvt.js` (`200`, no `localhost` leaks); unauthenticated `/api/pipeline/forecasts/overpopulation/{,drift/}` return **`401`** through nginx; active prod (`tesc.zchpc.ac.zw`, `tesc-inst.zchpc.ac.zw`) remain **`200`** on `blue`; zero tracebacks in `ml-service`, `backend-green`, or `celery-worker-green`.

## Follow-ups / Deferred
- Test `min_year=2021` or onboarding-normalized intake features on live `tesc_db` (excluding sparse `2012–2020` pre-ScalarEye years) so `damped_trend` / `hist_gbdt_quantile` can be compared on mature cohorts.
- Audit **Westgate ITC** `402.64%` Year+1 projection (`cont=3,112` + `in_p50=2,927` vs `1,500` seats) to confirm whether program `duration_years` or seat `capacity` needs data cleanup.
- Approve cutover (`CONFIRM_CUTOVER=yes scripts/bluegreen-cutover.sh`) when ready to promote `green` (`85ad990`) to production.
- Future plugins under `ModelPlugin`: `attrition_risk` (Model #2, once dropout reporting covers more than 6 colleges) and `graduate_supply_forecast` (Model #3).
- Pre-existing unrelated findings remain tracked separately (`tesc-staging` cryptominer, `DEBUG=True`, missing `tesc-ha-db`/`tesc-etcd`).

## References
- Architecture Spec Report: `reports/TESC-2026-12-26-ml-service-and-overpopulation-model-architecture-spec.md`
- Medallion Pipeline Report: `reports/TESC-2026-12-25-medallion-pipeline-phases-0-to-4-tdd-implementation.md`
- In-repo Spec: `TESC/docs/ml-service-overpopulation-spec.md`
- Project Memory: `Project_Memory/TESC/MAIN.md`

---

**Completed By:** Antigravity
**Duration:** Single session (Phases M0–M4 TDD)
