# `StoryService._reviews` and `queue` Allowed `ADMIN` with `school_id=None` Across All Schools

**Date:** 2026-12-07
**Project:** HBCA
**Environment:** Development / Pre-merge (PR #13 `experimental`)
**Severity:** High
**Status:** Resolved

## Summary
`StoryService._reviews()` checked `user.school_id in (None, story.school_id)` and `StoryService.queue()` omitted the `Story.school_id == reviewer.school_id` predicate when `reviewer.school_id` was `None`, creating a cross-tenant authorization bypass inconsistent with every other tenant check in the codebase.

## Symptoms
- Any `ADMIN` account with `school_id=None` could read, review, publish, hide, and moderate comments on stories belonging to all schools.

## Environment Details
- **Server/Host:** HBCA Backend (FastAPI / SQLAlchemy)
- **Services Affected:** `backend` (`app/services/story_service.py`)
- **Related Components:** Story Corner review/publish flow
- **Time First Observed:** 2026-12-07 (Principal Engineer code review of PR #13)

## Investigation Steps

### 1. Initial Diagnosis
Reviewed Story Corner's review/publish authorization predicates during the PR #13 unreviewed-surfaces pass.

### 2. Root Cause Analysis
Inspected `backend/app/services/story_service.py:226-234` and `395-405` and compared against `dependencies.is_admin_of`, `StudentRecordService.access`, `ParentService._student`, `StoryReportService.reported`, and `StoryService.feed`.

### 3. Key Findings
- Every other tenant check in HBCA explicitly rejects `admin.school_id is None`.
- `_reviews()` used `user.school_id in (None, story.school_id)`, and `queue()` used `if reviewer.school_id else q`.

## Root Cause
Inconsistent null-`school_id` handling for `ADMIN` accounts in `StoryService` compared to the repo's standing tenant-scoping invariant.

## Prevention / Rule
**Guardrail:** Never treat `user.school_id is None` as a wildcard tenant match; every school-scoped admin check must require `user.school_id is not None and user.school_id == target.school_id` (or delegate to `dependencies.is_admin_of`).

Requiring non-null `school_id` explicitly prevents accidental cross-tenant superuser elevation.

## Solution

### Immediate Fix
In commit `0ba1b6c` on `experimental` (`backend/app/services/story_service.py`):
- Changed `_reviews()` to require `user.school_id is not None and user.school_id == story.school_id`.
- Changed `queue()` to return `[]` immediately when `reviewer.role == UserRole.ADMIN and reviewer.school_id is None`.

### Long-term Fix
Consider routing all school-admin checks through a single shared predicate helper.

## Prevention
- [x] Code changes required (`backend/app/services/story_service.py` in `0ba1b6c`)
- [ ] Add negative authorization test for `ADMIN` with `school_id=None` on Story Corner review endpoints

## Related Issues
- Report: `reports/HBCA-2026-12-07-pr13-and-pr15-23-code-review.md`

## References
- `restk-solutions/hbcaClassroom` PR #13, commit `0ba1b6c`

---

**Resolved By:** Antigravity (code review)
**Time to Resolution:** ~10 minutes
