# E2E Pipeline Test Findings: `PENDING`/`QUEUED` Enum Drift, Error Classifier Order, and Blank NID Slip

**Date:** 2026-12-25
**Project:** TESC (ScalarEye)
**Environment:** Staging (`tesc-inst-staging.zchpc.ac.zw` / idle `green` `94fa572` on `tesc-prod`)
**Severity:** Medium
**Status:** Open (Documented during live E2E verification; cleanup verified)

## Summary
Running two real-file end-to-end bulk upload tests through `https://tesc-inst-staging.zchpc.ac.zw/api/pipeline/uploads/students/` against demo institution `ZCHPC` (`id=21`, `is_demo=True`) proved the full Bronze → Celery validation → Anomaly gate → Approval → Chunked Silver commit → Quarantine XLSX export → Duplicate SHA-256 `409` → Live Scorecard → Cleanup loop works end-to-end, while surfacing three real-world defects.

## Symptoms
1. **Frontend/Backend status enum mismatch:** `POST /api/pipeline/uploads/students/` creates batches with `status="PENDING"` (`IngestionBatch.Status.PENDING`), whereas `inst/src/services/pipeline.services.ts`, `statusMeta.ts`, `BatchHistoryTable.tsx`, and `frontend/src/components/pipeline/NationalBatchesPanel.tsx` checked for `"QUEUED"`. Newly created batches would not match `ACTIVE_BATCH_STATUSES` polling until Celery transitioned them to `VALIDATING`.
2. **Error classifier precedence bug (`backend/pipeline/registry.py:66-71`):** All error messages prefixed with `"Student ID <id>: ..."` matched `if "student id" in msg:` before checking `"program"`, `"enrollment year"`, or `"national id"`, misclassifying `250/250` missing-program errors (`bulk_students_autocreate7.xlsx`) and bad enrollment-year / missing-NID errors as `INVALID_STUDENT_ID`.
3. **Blank National ID allowed in student upload validation:** In the 20-row mixed batch (`15` valid + `5` injected errors), the blank `National ID` row (`idx=16`) committed to Silver (`created_rows=16`, `with_national_id_hash=15`), leaving `4` quarantined rows instead of `5`.

## Environment Details
- **Server/Host:** `tesc-prod` (`10.50.200.35`), idle `green` (`94fa572`), shared `tesc-main-db-1`
- **Services Affected:** `backend-green`, `celery-worker-green`, `frontend-admin-v2-green`, `frontend-client-v2-green`
- **Related Components:** `backend/pipeline/models.py`, `backend/pipeline/registry.py`, `inst/src/services/pipeline.services.ts`, `inst/src/components/pipeline/statusMeta.ts`, `inst/src/components/pipeline/BatchHistoryTable.tsx`, `frontend/src/components/pipeline/NationalBatchesPanel.tsx`
- **Time First Observed:** 2026-12-25 21:10 CAT

## Investigation Steps

### 1. Initial Diagnosis
- Test 1 (`bulk_students_autocreate7.xlsx`, 250 real Polytechnic rows uploaded to Teachers College demo `ZCHPC` `id=21`):
  - `UPLOAD HTTP 202`, `status=PENDING`, `sha_match=True`, Bronze file landed on shared disk.
  - `HIGH_QUARANTINE_RATE_ANOMALY` fired (`250/250 = 100% > 10%`) → `AWAITING_APPROVAL` → approved → `COMPLETED_WITH_QUARANTINE` in `29 ms`.
  - Sample quarantine message: `"Student ID MT20228418: Program could not be determined..."` classified as `INVALID_STUDENT_ID`.
  - Quarantine XLSX export `HTTP 200` (`24,863 bytes`); Scorecard updated `ZCHPC` to `C` (`75.0`, `open_quarantine_rows=250`).
- Test 2 (20-row `.xlsx` derived from real rows of `bulk_students_autocreate7.xlsx` mapped to `ZCHPC`'s `Diploma in Education (Primary) Junior`, 15 valid + 5 injected errors):
  - `UPLOAD HTTP 202`, `valid_rows=16`, `quarantined_rows=4`, `HIGH_QUARANTINE_RATE_ANOMALY (20% > 10%)`.
  - Approved → `created_rows=16` in `68 ms`, `last_batch_id` stamped on all 16 rows, `national_id_hash` populated on all 15 rows with non-empty NIDs.
  - Duplicate upload without `force_reprocess` returned `HTTP 409`.
  - Quarantine XLSX export `HTTP 200` (`5,590 bytes`); Scorecard updated `ZCHPC` (`A`, `94.97`, `open_err=4`).
- Cleanup deleted all 16 test students, both batches, all quarantine rows, and all Bronze `.xlsx`/`.staged.json` files, refreshed Gold marts, and verified exact baseline (`students=118,251`, `persons=118,251`, `ZCHPC=341`, `batches=0`, `bronze_files=0`, `gold_total_students=117,953`, `gold_total_dropouts=570`).

### 2. Root Cause Analysis
- **Enum drift:** Frontend types were hand-authored without generating from OpenAPI / Django `TextChoices`.
- **Classifier order:** Generic `"student id"` prefix check ran ahead of specific field keywords.
- **Blank NID:** Legacy `StudentService` validation allows empty `national_id` when optional or blank; decide explicitly whether blank NID should remain a warning vs blocking quarantine error before enforcing.

### 3. Key Findings
- Note also: `QuarantineRow.raw_payload` uses the raw Excel header (`"Student ID"`) while our E2E inline-resolve check looked up `"Student ID"` vs student_id `E2ETEST016` (the bad gender row's raw payload was verified to have been quarantined accurately as `INVALID_GENDER`).

## Root Cause
Manual duplication of backend status enums in TypeScript and naive substring precedence in `registry.py`.

## Prevention / Rule
**Guardrail:** Align TypeScript `BatchStatus` unions directly with `IngestionBatch.Status` (add a contract test comparing `pipeline.models.IngestionBatch.Status.values` to `inst/src/services/pipeline.services.ts`), and order `registry.py` error-code classification from most specific field (`program`, `national id`, `enrollment year`, `gender`, `status`) to generic (`student id`).

That prevents silent polling/status regressions and ensures quarantine error analytics report accurate root-cause codes per field.

## Solution

### Immediate Fix
All E2E test data and Bronze files were surgically removed and baseline verified (`RESTORE_BASELINE_VERIFIED=TRUE`). Fix PR pending approval.

### Long-term Fix
1. Replace `"QUEUED"` with `"PENDING"` in `inst/` and `frontend/` pipeline status lists & `ACTIVE_BATCH_STATUSES`.
2. Reorder error-code checks in `backend/pipeline/registry.py` so specific field keywords precede `"student id"`.
3. Decide policy for blank `national_id` on student uploads (blocking error vs warning).
4. Note `bulk_create` in `StudentsAdapter` didn't create matching `Person` rows for the 16 new test students — decide whether `StudentsAdapter` should ensure linked `Person` rows during Silver commit (per `decisions/` `Student` + `Person` shared identity rule).

## Prevention
- [ ] Replace `"QUEUED"` with `"PENDING"` across `inst/` and `frontend/`
- [ ] Reorder `_classify_student_error` in `backend/pipeline/registry.py`
- [ ] Confirm blank `national_id` validation rule and `Person` creation behavior in `StudentsAdapter`
- [ ] Add enum-parity test between Django `IngestionBatch.Status` and TypeScript `BatchStatus`

## Related Issues
- `reports/TESC-2026-12-25-medallion-pipeline-phases-0-to-4-tdd-implementation.md`

## References
- `/home/shadowe/Projects/TESC/backend/pipeline/models.py`
- `/home/shadowe/Projects/TESC/backend/pipeline/registry.py`
- `/home/shadowe/Projects/TESC/inst/src/services/pipeline.services.ts`

---

**Resolved By:** Documented by Antigravity (awaiting fix approval)
**Time to Resolution:** Pending