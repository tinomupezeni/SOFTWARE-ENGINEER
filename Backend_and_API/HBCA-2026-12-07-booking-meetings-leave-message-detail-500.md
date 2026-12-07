# `booking_meetings.leave_room` Crashed with 500 Due to `Message(message=...)` Instead of `Message(detail=...)`

**Date:** 2026-12-07
**Project:** HBCA
**Environment:** Development / Pre-merge (PR #13 `experimental`)
**Severity:** High
**Status:** Resolved

## Summary
`POST /api/bookings/meetings/{meeting_id}/leave` returned `Message(message="Left the meeting")`, but `app.schemas.common.Message` defines `detail: str` (not `message`), causing a Pydantic `ValidationError` (500) on every call.

## Symptoms
- Leaving an online parent-teacher meeting via `POST /api/bookings/meetings/{meeting_id}/leave` fails with HTTP 500 (`ValidationError: detail Field required`).

## Environment Details
- **Server/Host:** HBCA Backend (FastAPI / Pydantic)
- **Services Affected:** `backend` (`app/routers/booking_meetings.py`)
- **Related Components:** `app/schemas/common.py` (`Message`)
- **Time First Observed:** 2026-12-07 (caught by `pyright` during PR #13 review verification)

## Investigation Steps

### 1. Initial Diagnosis
`pyright` reported `Argument missing for parameter "detail"` and `No parameter named "message"` at `backend/app/routers/booking_meetings.py:96`.

### 2. Root Cause Analysis
Verified `backend/app/schemas/common.py:28-29`: `class Message(BaseModel): detail: str`.

### 3. Key Findings
- `booking_meetings.py:96` instantiated `Message(message="Left the meeting")` instead of `Message(detail="Left the meeting")`.

## Root Cause
Wrong keyword argument name when constructing Pydantic response model `Message`, not caught by tests because `/leave` was not covered by an integration test asserting 200.

## Prevention / Rule
**Guardrail:** Run `pyright` as a required CI gate (not advisory) on `backend/app/`, which deterministically catches mismatched Pydantic model constructor arguments before merge.

Static type checking catches every schema constructor mismatch with zero runtime test cost.

## Solution

### Immediate Fix
Changed `Message(message="Left the meeting")` to `Message(detail="Left the meeting")` in `backend/app/routers/booking_meetings.py:96` (commit `0ba1b6c` on `experimental`).

### Long-term Fix
Promote `pyright` to a blocking CI check once existing baseline type errors are cleared.

## Prevention
- [x] Code changes required (`backend/app/routers/booking_meetings.py` in `0ba1b6c`)

## Related Issues
- Report: `reports/HBCA-2026-12-07-pr13-and-pr15-23-code-review.md`

## References
- `restk-solutions/hbcaClassroom` PR #13, commit `0ba1b6c`

---

**Resolved By:** Antigravity (code review)
**Time to Resolution:** ~5 minutes
