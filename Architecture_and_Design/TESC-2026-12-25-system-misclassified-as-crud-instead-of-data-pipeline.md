# System Misclassified as OLTP CRUD App Instead of a Data Engineering Pipeline

**Date:** 2026-12-25
**Project:** TESC (ScalarEye)
**Environment:** Production (`tesc-prod`, `tesc-main-db-1`) / Cross-Portfolio Pattern
**Severity:** Critical
**Status:** Investigating

## Summary
TESC shipped to production with real users (`30` institutions, `118,251` students) yet suffered a systemic architectural failure because **the product was never clearly classified at Day 0 as a Data Engineering Pipeline & National Data Observatory**. Instead of designing for its actual core workload (30 external institutions continuously submitting heterogeneous datasets into one central repository for national reporting and analytics), it was built as a generic OLTP CRUD web app with six bolted-on synchronous Excel importers, destructive upload tracking, post-hoc manual Excel cleanup alerts, and ad-hoc ORM dashboard queries. Every major bug uncovered in the 2026-12-25 audit is a downstream symptom of this single root misclassification.

## Symptoms
1. **Six fragmented, synchronous upload paths instead of one pipeline:** Bulk ingestion is duplicated across `academic/services/student_services.py` (1,613 lines), `academic/services/ingestion_service.py` (976 lines, 12 modules), `staff/services/staff_services.py`, `iseop/views.py`, `academic/services/graduate_services.py`, and `innovation/services/bulk_upload.py` — running inside Gunicorn's 60s HTTP timeout with per-row savepoints while `celery-worker-{blue,green}` sits largely idle with dead scaffolding (`academic/tasks.py::process_student_csv_upload` calls an invalid `"students"` schema key).
2. **Destructive upload history (no Bronze layer):** `core/utils/bulk_upload_audit.py` explicitly deletes prior `BulkUploadRecord` rows and stored files on each new upload for `(institution_id, module)`. There is no immutable landing archive, no SHA-256 idempotency, no `batch_id` lineage on records, and zero replayability.
3. **Dirty data written straight into OLTP:** Instead of a Silver validation and quarantine/dead-letter workflow, malformed rows are saved "as-typed" and fixed later through 5 separate post-hoc Excel Data Quality export/re-upload alerts. Live `tesc_db` already holds non-canonical statuses (`Withdrawn`: 7, `Absconded`: 2, `Demoted`: 2), `1,656` students missing `national_id` (`1,178` at Morgan Zintec alone), `2` staff rows with blank `gender`, and `17` truly orphaned students (no `program_id` and no `program_group_id`).
4. **CRUD-style encryption breaking pipeline identity resolution:** `academic.Student.national_id` uses `EncryptedTextField(unique=True)` with random-IV Fernet (`core/fields.py`). Identical IDs yield distinct ciphertexts — producing `62 MB` of completely unused indexes (`idx_scan = 0`, 38% of `academic_student`), zero database uniqueness protection, full-institution Python decryption on every bulk upload, and making cross-institution deduplication impossible in SQL.
5. **No Gold analytical layer → silent metric drift on live screens:** Every dashboard, analysis endpoint, and report engine re-implements business rules (`is_demo` exclusion, ISEOP copy deduplication, duration-based enrollment, dropout status filtering) directly over OLTP tables:
   - `student_distribution` dict-overwrite bug loses **51% to 97.6%** of students per institution type.
   - `DropoutAnalysisView` counts `3,633` `'Inactive'` superseded re-enrollments as dropouts (**7.4× overcount**: `4,203` vs `570`), leaks `ZCHPC` demo denominators, and decrypts Fernet `dropout_reason` in Python on every GET.
   - `dashboard_stats` counts raw `Student` rows including `2,281` non-demo ISEOP copies while omitting `2,324` non-demo `IseopStudent` rows.
   - `ReportEngine._apply_rbac()` leaks `+341` `ZCHPC` demo students into HQ Report Studio.
6. **Zero submission governance, freshness tracking, or DB hygiene:** No `ReportingPeriod` compliance table (`2` institutions sit at `0` students, ~15 untouched since October with no automated scorecard or alerts). `24/25` top Postgres tables have `last_analyze = NULL` and `last_autovacuum = NULL` (`n_live_tup = 22` on 118,251-row `academic_student`), running on stock `shared_buffers = 128MB` / `work_mem = 4MB`.

## Environment Details
- **Server/Host:** `tesc-prod` (`10.50.200.35`), DB `tesc-main-db-1` (`tesc_db`, PostgreSQL 15, `291 MB`)
- **Services Affected:** Entire backend ingestion, storage, async task, analytics, and reporting architecture
- **Related Components:** `academic/services/`, `core/fields.py`, `core/utils/bulk_upload_audit.py`, `analysis/`, `reports/`, `docker-compose.bluegreen.yml`
- **Time First Observed:** 2026-12-25 (system-wide data engineering audit)

## Investigation Steps

### 1. Initial Diagnosis
Inspected TESC's end-to-end data flow (uploads → validation → encryption → Postgres → Celery → dashboards/reports) and compared code paths against live `tesc_db` statistics and row counts.

### 2. Root Cause Analysis
Traced each individual bug back to why it existed at all:
- Why did `student_services.py` grow to 1,613 lines of synchronous Excel workarounds? Because no unified async Bronze/Silver ingestion contract existed from day one.
- Why did 5 different "Data Quality Excel download/re-upload" alerts emerge? Because there was no Silver quarantine/dead-letter table before OLTP commit.
- Why did `student_distribution`, `dashboard_stats`, `DropoutAnalysisView`, and `ReportEngine` all disagree? Because there was no Gold analytical layer defining canonical metrics once.
- Why was `national_id` wrapped in random-IV Fernet with `unique=True`? Because a CRUD form mental model ignored pipeline identity-resolution and SQL deduplication requirements.

### 3. Key Findings
- **Shipping to prod with real users does not validate the architecture.** TESC functioned enough to collect `118,251` records from `28` colleges, masking the absence of lineage, idempotency, quarantine, and metric truth until a dedicated data-engineering review exposed systemic failure across every layer.
- **This failure mode is highly transferable across the portfolio.** Any other system where external sources, devices, branches, or partner orgs feed data into one central platform for reporting/analytics — or any ledger/workflow built as plain CRUD — is likely hiding the exact same class of silent defects.

## Root Cause
**Missing Day-0 system archetype definition.** The project treated "multiple institutions uploading files into a central system for national analytics" as a standard Django/React CRUD web app rather than a **Data Engineering Pipeline (Bronze → Silver → Gold)**. Because the real archetype was never explicitly named in an ADR before Sprint 1, the team never built the non-negotiable primitives that archetype requires (immutable landing + batch idempotency, staged validation + quarantine, deterministic blind-index identity resolution, and a single canonical analytical layer).

## Prevention / Rule
**Guardrail:** Every new project — and every existing production system under audit — MUST have a Day-0 `ADR-0001: System Archetype & Non-Negotiable Primitives` committed **before** writing the first database model or API route. That ADR must explicitly classify the system's true primary workload (*Data Engineering Pipeline*, *Double-Entry Financial Ledger*, *Event-Driven Workflow / State Machine*, *Search / Retrieval Engine*, or *Pure OLTP CRUD*) and block Sprint 1 sign-off unless that archetype's core structural primitives exist in the schema and architecture plan.

Naming the archetype before modeling the database prevents "CRUD drift": a data pipeline cannot accidentally launch without Bronze batch lineage, Silver quarantine, and Gold marts; a financial system cannot launch without an immutable double-entry ledger; a workflow engine cannot launch without explicit state transitions.

### Cross-Portfolio Audit Checklist (Use on Other Projects)
Run these 6 checks against other systems (`ZCHPC-ERP`, `HBEC`, `CRM`, `LoanManagement`, `Attendance`, `PFMCP`, `OREPULSE`, etc.) to catch the same failure mode before it compounds:

- [ ] **1. Sync external ingestion:** Are Excel/CSV/webhook/batch feeds parsed synchronously inside HTTP request handlers with no `IngestionBatch` table, SHA-256 idempotency, or immutable raw archive?
- [ ] **2. Duplicated live OLTP aggregations:** Do multiple dashboard/report endpoints run ad-hoc ORM `COUNT`/`SUM`/`GROUP BY` queries over mutable transactional tables with duplicated exclusion rules (`is_demo`, soft-deletes, superseded statuses)?
- [ ] **3. Post-hoc cleanup loops:** Do "fix bad data" Excel exports, manual admin repair buttons, or cron scripts exist because dirty inputs were written directly into production tables instead of being quarantined?
- [ ] **4. Full-table Python loops:** Does any upload, dedupe, or GET endpoint fetch entire tables into Python to decrypt, normalize, classify, or join because storage/indexing wasn't designed for that query?
- [ ] **5. Missing lineage & freshness:** Can you answer directly from SQL *"which exact batch/source created or updated row X, and which institutions/tenants/branches are stale or missing for the current period?"*
- [ ] **6. Missing `ADR-0001` archetype:** Does the repo lack an explicit Day-0 decision naming what kind of system it actually is (CRUD vs pipeline vs ledger vs workflow)?

*Scoring:* **2+ YES answers** means the system is likely misclassified as a CRUD app and should receive a formal target-architecture spec before adding more features.

## Solution

### Immediate Fix
Documented the complete target architecture in `/home/shadowe/Projects/TESC/docs/data-engineering-pipeline-spec.md` (PostgreSQL-native Medallion Pipeline: Bronze → Silver → Gold on existing Django + Postgres 15 + Celery + Redis stack).

### Long-term Fix
1. Execute TESC Phases 0–4 per `docs/data-engineering-pipeline-spec.md` (fix live metric bugs + `ANALYZE`, add `national_id_hash` blind index + drop 62 MB dead indexes, build `backend/pipeline/` Bronze/Silver async engine + Quarantine Resolver, build Gold `analytics` materialized views, add HQ compliance/DQ governance).
2. Add **Lesson #10** to `Lessons/CHEAT_SHEET.md` so this check runs across future builds.
3. Run the 6-point cross-portfolio audit checklist against other active systems in the portfolio to identify disguised data pipelines, ledgers, or workflows.

## Prevention
- [ ] Add `ADR-0001: System Archetype & Non-Negotiable Primitives` requirement to new-project bootstrap checklist
- [ ] Execute TESC Phases 0–4 from `docs/data-engineering-pipeline-spec.md`
- [ ] Audit sibling portfolio systems against the 6-point checklist above

## Related Issues
- `Backend_and_API/TESC-2026-12-25-analytics-metric-drift-and-overwrite-bugs.md`
- `Database_and_State/TESC-2026-12-25-fernet-unique-index-bloat-and-stale-pg-stats.md`
- `reports/TESC-2026-12-25-data-engineering-pipeline-architecture-spec.md`

## References
- `/home/shadowe/Projects/TESC/docs/data-engineering-pipeline-spec.md`
- `Lessons/CHEAT_SHEET.md` (Lesson #10)
- `Project_Memory/TESC/architecture/database-architecture.md`
- `Principal_Engineer/engineering-guides/6. Database Engineering.md`

---

**Resolved By:** Documented by Antigravity (architectural lesson & cross-portfolio checklist)
**Time to Resolution:** Pending Phases 0–4 implementation
