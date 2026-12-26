# TESC Standalone Zero-PII ML Service & Overpopulation Forecasting Architecture Spec

**Date:** 2026-12-26
**Project:** TESC (ScalarEye)
**Type:** Architecture Decision / ML System Specification
**Status:** Completed (Spec authored; implementation pending user approval)

## Summary
Authored the full architecture, zero-PII security boundary, hybrid cohort/ML model specification, expanding-window temporal backtesting protocol, immutable model registry/hot-swap design, and phased TDD roadmap (`M0–M4`) for a standalone `ml-service/` (FastAPI) starting with **Overpopulation, Enrollment & Capacity Forecasting** (`overpopulation_forecast`).

## Context / Trigger
With the Medallion Data Engineering Pipeline (`Bronze → Silver → Gold`) live on staging (`023baf1`), the user asked to explore innovation starting with dropout vs. overpopulation/enrollment predictions using live data, with two non-negotiable architectural requirements: (1) a **standalone model service** for fast hot-swapping of future trained models, and (2) **strictly zero PII** in training and inference.

## Scope
- **Included:** Read-only live `tesc_db` feasibility & capacity audit (`117,910` non-demo students, `29` institutions, `8 vCPU / 31 GiB RAM` host check), standalone FastAPI service blueprint, 4-layer zero-PII architecture (`tesc_ml_ro` DB role + secret isolation + allowlist/denylist guard + token/log hygiene), hybrid Cohort Roll-Forward + Hierarchical Intake Demand Forecaster spec, temporal backtesting & promotion gates, immutable artifact registry + atomic hot-swap/rollback, Django `CapacityForecastSnapshot` sync integration, multi-model `ModelPlugin` interface, and `M0–M4` TDD roadmap.
- **Excluded:** No ML service code or DB role changes written yet — documentation-first per user request. Dropout prediction (`attrition_risk`) was deferred to Model #2 due to verified severe reporting bias (`16/29` colleges report `0` dropouts; `5/29` report `94.2%` of all `570` dropouts; `0` fee/payment records).

## Method
Ran read-only SQL audits against `tesc-main-db-1` (`analytics.mart_institution_kpis`, `analytics.mart_enrollment_trends`, `academic_institution`, `academic_facility`, `faculties_program`) and inspected `tesc-prod` compute headroom before specifying model families, missing-data guards, and temporal CV folds.

## Decisions & Findings
1. **Model #1 = Overpopulation / Capacity Forecasting** (ready today): `100%` institution seat capacity (`102,000`), `95%` facility capacity (`109,774`), `27/29` institutions with `>= 3` intake years (`2021–2026`). Live over-capacity already visible (Westgate ITC `227.0%`, St Peters Kubatana `160.8%` / `103.2:1` STR, Msasa ITC `143.7%`, Mutare Poly `122.4%` / `63.6:1` STR, Kwekwe Poly `104.8%`, Bondolfi TC `103.9%`).
2. **Critical audit guards baked into spec:**
   - Missing staff uploads (`teaching_staff_active = 0`) MUST emit `staff_data_status="MISSING"` and `projected_lecturer_deficit=null` (never `0`).
   - Sequential ScalarEye onboarding spikes (`2021–2026`) require damped-trend / clipped YoY growth `[-30%, +40%]` and `confidence_band_quality` flags.
3. **Standalone `ml-service/` wins over in-process Django ML:** Isolates `lightgbm`/`scikit-learn`/`statsmodels` from Gunicorn, caps CPU/RAM (`2 vCPU / 2 GiB` on a host with `25 GiB` free), enables SHA-256-verified atomic hot-swap & 1-second rollback independently of blue-green app deploys, and isolates DB/secret blast radius.
4. **4-layer Zero-PII enforcement:** Read-only DB role `tesc_ml_ro` restricted to aggregated `analytics.*` Gold views ONLY (no `public.*`, no `analytics.fct_enrollments`), zero encryption/signing keys in container env, runtime + CI allowlist/denylist (`PIIGuardViolation`), internal-only Docker network + `X-ML-Service-Token`.

## Changes Made
- Created `/home/shadowe/Projects/TESC/docs/ml-service-overpopulation-spec.md`.
- Updated `Project_Memory/TESC/MAIN.md`.

## Verification
- Grounded all capacity, enrollment, staff, facility, and host resource numbers directly in live `tesc-prod` / `tesc-main-db-1` queries on 2026-12-26.
- Confirmed `docs/ml-service-overpopulation-spec.md` aligns with `Principal_Engineer/engineering-guides/MANIFEST.md` (health checks `<= 2.0s`, fail-fast config validation, structured JSON logging, Prometheus metrics, resource caps).

## Follow-ups / Deferred
- User review & approval of `/home/shadowe/Projects/TESC/docs/ml-service-overpopulation-spec.md` before starting **M0** (and committing the spec file in `TESC`).
- Model #2 (`attrition_risk`) & Model #3 (`graduate_supply_forecast`) designed to plug into the same `ModelPlugin` interface later.

## References
- `/home/shadowe/Projects/TESC/docs/ml-service-overpopulation-spec.md`
- `/home/shadowe/Projects/TESC/docs/data-engineering-pipeline-spec.md`
- `reports/TESC-2026-12-25-medallion-pipeline-phases-0-to-4-tdd-implementation.md`
- `Principal_Engineer/engineering-guides/MANIFEST.md`

---

**Completed By:** Antigravity
**Duration:** 1 session (live feasibility audit + spec authoring)