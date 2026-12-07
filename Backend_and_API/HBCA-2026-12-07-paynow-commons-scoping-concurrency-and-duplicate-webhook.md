# Paynow Certificate Tracks: Non-Commons Pricing, Double-Click Payment Race, Duplicate Webhook 500, and Uncaught `httpx.HTTPError`

**Date:** 2026-12-07
**Project:** HBCA
**Environment:** Development / Pre-merge (PR #13 `experimental`)
**Severity:** High
**Status:** Resolved

## Summary
Four concrete defects were found in `TrackService` (`backend/app/services/course_tracks.py`): `set_price()` did not verify `School.is_commons` (allowing regular school courses to be priced and permanently blocking their free certificates), `start()` had a check-then-act race on concurrent double-clicks and `pending()` ignored `"created"` rows, `refresh()` did not catch `httpx.HTTPError`, and concurrent duplicate `PAID` webhooks hit an unhandled `IntegrityError` (500) while `apply()` also accepted `PAID` messages with a missing `amount`.

## Symptoms
- A teacher of a regular school course could price its certificate via `PUT /api/commons/courses/{id}/track`, blocking students from receiving free certificates while `POST /purchase` returned 404.
- Double-clicking Paynow checkout could initiate two live EcoCash/Paynow payment sessions.
- Any Paynow timeout during `refresh()` caused unhandled 500s on track/purchase reads.
- Concurrent duplicate paid webhooks raised `IntegrityError` (500) instead of recording `status="duplicate"` for refund tracking.

## Environment Details
- **Server/Host:** HBCA Backend (FastAPI / SQLAlchemy / Paynow)
- **Services Affected:** `backend` (`app/services/course_tracks.py`)
- **Related Components:** `CourseTrack`, `CoursePurchase`, `CertificateService`
- **Time First Observed:** 2026-12-07 (Principal Engineer code review of PR #13)

## Investigation Steps

### 1. Initial Diagnosis
Audited Paynow commits `5b89c3c`, `0b646bd`, `ba77b87` on `experimental` against `24. Code Review.md` (concurrency, idempotency, webhook security, tenant scoping).

### 2. Root Cause Analysis
Inspected `backend/app/routers/course_tracks.py:67-79` and `backend/app/services/course_tracks.py:50-253`.

### 3. Key Findings
- `set_price()` checked only `course.created_by != author.id`, omitting `School.is_commons`.
- `pending()` filtered only `status == "sent"`, leaving `"created"` rows invisible after `httpx.HTTPError` in `start()`, and `start()` had no row lock serializing concurrent attempts per learner.
- `apply()` checked `if amount is not None and amount != ...` (accepting `None` on `PAID`), and did not wrap `UPDATE ... SET status='paid'` in a savepoint catching `IntegrityError` on `uq_course_purchase_paid`.
- `refresh()` caught `paynow.PaynowError` but not `httpx.HTTPError`.

## Root Cause
Missing tenant-type predicate on a write endpoint, check-then-act race without row locking, incomplete exception handling on outbound HTTP, and non-atomic duplicate-payment fallback.

## Prevention / Rule
**Guardrail:** Every payment-initiation path must serialize per `(payer, target)` under a database lock before checking pending attempts, every payment webhook handler must wrap unique-constraint transitions in a savepoint (`begin_nested()`) handling `IntegrityError`, and every outbound HTTP call (`httpx`) must catch `httpx.HTTPError` alongside domain errors.

This prevents double charges, 500 webhook drops, and cascading outages when a payment gateway degrades.

## Solution

### Immediate Fix
In commit `0ba1b6c` on `experimental` (`backend/app/services/course_tracks.py`):
- Verified `School.is_commons` in `set_price()`.
- Added `FOR UPDATE` on `UserAccount.id` in `start()` and included `"created"` in `pending()`.
- Caught `(paynow.PaynowError, httpx.HTTPError)` in `refresh()`.
- Required `amount == expected` on `PAID` and wrapped `UPDATE ... SET status='paid'` in `begin_nested()` catching `IntegrityError` to mark `status="duplicate"`.

### Long-term Fix
Add integration tests for non-Commons `PUT /track` rejection (404), `refresh()` timeout resilience, and missing-amount `PAID` rejection.

## Prevention
- [x] Code changes required (`backend/app/services/course_tracks.py` in `0ba1b6c`)
- [ ] Add regression tests for non-Commons pricing rejection and concurrent duplicate webhook handling

## Related Issues
- Report: `reports/HBCA-2026-12-07-pr13-and-pr15-23-code-review.md`

## References
- `restk-solutions/hbcaClassroom` PR #13, commit `0ba1b6c`

---

**Resolved By:** Antigravity (code review)
**Time to Resolution:** ~20 minutes
