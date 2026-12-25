# Analytics Metric Drift, Overwrite, and Demo-Leak Bugs

**Date:** 2026-12-25
**Project:** TESC (ScalarEye)
**Environment:** Production (`tesc-prod`, `tesc-main-db-1`) / Staging (idle `green`)
**Severity:** High
**Status:** Resolved (Live-verified on idle `green` `8dfe85c`; `active_color=blue` untouched pending cutover)

## Summary
During the data engineering pipeline audit of TESC, four distinct metric-correctness bugs were verified against live production code and `tesc_db` (`118,251` students, `30` institutions). Duplicated OLTP aggregation logic across `analysis/stats_views.py`, `analysis/views/students_views.py`, and `reports/engine.py` causes severe undercounting (`-51%` to `-97.6%`), a `7.4×` dropout overcount, ISEOP learner count drift, and demo-account (`ZCHPC`) pollution in HQ Report Studio.

## Symptoms
- `GET /api/analysis/student-distribution/` returns wildly understated totals per institution type:
  - **Polytechnic:** returns `10,268` (Kwekwe Polytechnic only) instead of **`57,013`** across 8 institutions (**-82%**).
  - **Teachers College:** returns `1,176` (Adventist College of Education only) instead of **`49,454`** across 16 institutions (**-97.6%**).
  - **Industrial Training:** returns `5,573` (Msasa ITC only) instead of **`11,443`** across 5 institutions (**-51%**).
- `GET /api/analysis/dashboard/` (consumed by `frontend/src/pages/Facilities.tsx` via `useStatistics()`) reports `117,910` students instead of canonical `student_totals()` **`117,953`** (`115,629` regular + `2,324` non-demo ISEOP), because it counts raw `academic_student` rows including `2,281` non-demo ISEOP copies while omitting `iseop_iseopstudent`.
- `GET /api/analysis/dropout-analysis/` (consumed by active HQ screen **Admissions → Dropout Analysis**, `frontend/src/modules/admissions/DropOut.tsx`) reports **`4,203`** dropouts instead of **`570`** (`563 Dropout + 7 Withdrawn`) — a **7.4× overcount** that distorts every institution's dropout-rate ranking, leaks `ZCHPC` (`is_demo=true`, `341` students) into denominators, and decrypts Fernet `dropout_reason` in Python on every GET request.
- `ReportEngine._apply_rbac()` (`backend/reports/engine.py:140-148`, used by HQ Report Studio) does not exclude `is_demo=True` for superusers / Global Admins, mixing **`+341` ZCHPC demo students** (plus demo staff/programs/graduates) into HQ Report Studio totals and exports, contradicting `DynamicReportService.build_queryset()` and `student_totals()`.

## Environment Details
- **Server/Host:** `tesc-prod` (`10.50.200.35`), DB container `tesc-main-db-1` (`tesc_db`, Postgres 15)
- **Services Affected:** `backend-blue`, `backend-green`, `frontend-client-v2-{blue,green}`
- **Related Components:**
  - `backend/analysis/stats_views.py` (`dashboard_stats`, `student_distribution`)
  - `backend/analysis/views/students_views.py` (`DropoutAnalysisView`)
  - `backend/reports/engine.py` (`ReportEngine._apply_rbac`)
  - `backend/academic/services/student_counts.py` (canonical definitions)
  - `frontend/src/pages/Facilities.tsx`, `frontend/src/modules/admissions/DropOut.tsx`, `frontend/src/services/analysis.services.ts`, `frontend/src/hooks/useStudentDistribution.tsx`
- **Time First Observed:** 2026-12-25 (code + live DB audit)

## Investigation Steps

### 1. Initial Diagnosis
Read backend analytics, reporting, and student-counting modules to map how TESC computes dashboard KPIs and Report Studio aggregates.

### 2. Root Cause Analysis
Verified exact row counts and SQL equivalents directly against read-only queries on `tesc-main-db-1`:

```sql
-- True student totals by institution type (excluding demo)
SELECT i.type,
       count(DISTINCT i.id) AS inst_count,
       count(s.id) AS true_total_students,
       count(s.id) FILTER (WHERE NOT (s.program_id IS NULL AND EXISTS (
         SELECT 1 FROM iseop_iseopenrollment ie WHERE ie.student_id = s.id
       ))) AS true_regular_students
FROM academic_institution i
LEFT JOIN academic_student s ON s.institution_id = i.id
WHERE i.is_demo = false
GROUP BY i.type;

-- True vs raw student counts
SELECT
  (SELECT count(*) FROM academic_student s JOIN academic_institution i ON i.id = s.institution_id WHERE i.is_demo = false) AS raw_student_non_demo,
  (SELECT count(*) FROM academic_student s JOIN academic_institution i ON i.id = s.institution_id WHERE i.is_demo = false AND NOT (s.program_id IS NULL AND EXISTS (SELECT 1 FROM iseop_iseopenrollment ie WHERE ie.student_id = s.id))) AS regular_non_demo,
  (SELECT count(*) FROM iseop_iseopstudent is2 JOIN academic_institution i ON i.id = is2.institution_id WHERE i.is_demo = false) AS iseop_non_demo,
  (SELECT count(*) FROM academic_student s JOIN academic_institution i ON i.id = s.institution_id WHERE i.is_demo = true) AS zchpc_demo_students;

-- Dropout breakdown
SELECT i.is_demo, s.status, count(*)
FROM academic_student s
JOIN academic_institution i ON i.id = s.institution_id
WHERE s.status IN ('Dropout', 'Withdrawn', 'Inactive')
GROUP BY i.is_demo, s.status;
```

### 3. Key Findings
- **`student_distribution`:** Annotates one row per institution (`29` rows) instead of grouping by `type`, then runs `{item['type']: item['total_students'] for item in distribution}` — overwriting each key with the last institution returned for that type. (`useStudentDistribution` hook is currently unmounted on the main Dashboard, but the endpoint and hook remain live and broken.)
- **`dashboard_stats`:** Queries `Student.objects.exclude(institution__is_demo=True).count()` instead of delegating to `student_counts.student_totals()`.
- **`DropoutAnalysisView`:** Filters `status__in=['Dropout', 'Withdrawn', 'Inactive']`, counting `3,633` `'Inactive'` superseded re-enrollment rows (set by `academic/services/student_services.py:390` when archiving older enrollments) alongside `563` `Dropout` and `7` `Withdrawn` rows; omits `is_demo=True` exclusion; decrypts Fernet `dropout_reason` per row in Python on every GET.
- **`ReportEngine._apply_rbac`:** Returns `queryset` unfiltered when the caller is superuser or `Global Admin`, bypassing `is_demo=False` filtering enforced by `DynamicReportService.build_queryset()`.

## Root Cause
Business definitions (`is_demo` exclusion, `regular_students()` + `IseopStudent` union without double-counting ISEOP copies, true dropout statuses vs superseded `'Inactive'` enrollments) are re-implemented ad hoc in individual Django views and two separate report engines instead of living in one canonical Gold analytical layer with automated cross-endpoint parity checks.

## Prevention / Rule
**Guardrail:** Define canonical metrics once in PostgreSQL `analytics` Gold materialized views (Layer 3 of `docs/data-engineering-pipeline-spec.md`) and enforce a CI cross-endpoint parity pytest comparing `/api/analysis/dashboard/`, `/api/analysis/student-distribution/`, `/api/analysis/dropout-analysis/`, `student_totals()`, and `ReportEngine` against the same fixture ground truth (including a demo institution, an ISEOP learner with a Student copy, and an `'Inactive'` superseded enrollment).

Centralizing definitions in Gold marts eliminates duplicated ORM filters, and the parity contract test fails CI immediately if any endpoint diverges from canonical totals or leaks demo/superseded rows.

## Solution

### Immediate Fix
Implemented via strict TDD (Phase 0, 2026-12-25 — verified locally, pending commit/deploy):
- `backend/analysis/stats_views.py`: fixed `student_distribution` to aggregate directly by `institution__type` across `regular_students()` and `IseopStudent` (excluding `is_demo=True`), summing both tracks per type; routed `dashboard_stats["total_students"]` through `student_totals()["all_students"]`.
- `backend/analysis/views/students_views.py`: introduced `DROPOUT_STATUSES = ('Dropout', 'Withdrawn')` (excluding `'Inactive'` superseded re-enrollments) and scoped both dropouts and `institution_totals` to `regular_students().exclude(institution__is_demo=True)`.
- `backend/reports/engine.py`: added `_has_explicit_institution_filter()` and excluded `is_demo=True` in `ReportEngine._apply_rbac()` for Global Admins/superusers across `None`, `tuple`/`list`, and `str` `institution_path` shapes unless an explicit institution filter is present.
- `backend/academic/tasks.py`: removed dead/broken `process_student_csv_upload` Celery task.
- Added TDD parity & regression tests in `backend/analysis/tests.py` (6 tests) and `backend/reports/tests.py` (9 tests total). RED confirmed 8 failures before fix; GREEN confirmed 15/15 passing (`analysis` + `reports`) plus zero regressions in `tests.test_tenant_isolation`, `tests.test_domain_models`, and `tests.test_input_validation`.

*(Note: 3 pre-existing errors in `tests.test_academic_api_contract` due to `KeyError: 'access'` from the OTP login flow were observed and are unrelated to Phase 0.)*

### Long-term Fix
Implement Phase 3 Gold analytical marts (`analytics.fct_enrollments`, `analytics.mart_institution_kpis`, `analytics.mart_dropout_analysis`) and add non-PII `dropout_reason_category` column so analytical endpoints never decrypt Fernet on GET.

## Prevention
- [x] Fix all 4 endpoints in Phase 0
- [x] Add cross-endpoint metric parity tests (`analysis/tests.py`, `reports/tests.py`)
- [ ] Wire parity tests into CI workflow
- [ ] Add `dropout_reason_category` column on `academic.Student`
- [ ] Consolidate `analysis/*` and `reports/*` onto `analytics` schema Gold marts

## Related Issues
- `Database_and_State/TESC-2026-12-25-fernet-unique-index-bloat-and-stale-pg-stats.md`
- `reports/TESC-2026-12-25-data-engineering-pipeline-architecture-spec.md`

## References
- `/home/shadowe/Projects/TESC/docs/data-engineering-pipeline-spec.md`
- `/home/shadowe/Projects/TESC/backend/analysis/stats_views.py`
- `/home/shadowe/Projects/TESC/backend/analysis/views/students_views.py`
- `/home/shadowe/Projects/TESC/backend/reports/engine.py`

---

**Resolved By:** Antigravity (deployed & verified live on idle `green` `8dfe85c` — `gold_dashboard_stats=117,953`, `gold_student_distribution` sum=`117,953`, `gold_dropout_total=570`; pending cutover)
**Time to Resolution:** ~15 minutes (code + tests) + idle `green` deploy verification
