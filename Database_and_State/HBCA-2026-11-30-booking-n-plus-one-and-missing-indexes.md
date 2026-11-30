# Booking availability lookup was O(children x hosts) queries; booking table had no school/student index

**Date:** 2026-11-30
**Project:** HBCA (hbcaClassroom)
**Environment:** Development (found in PR review, not yet in production)
**Severity:** Medium
**Status:** Resolved (fix shipped in PR #14 against `experimental`, targeting PR #13)

## Summary
The new Bookings feature's `BookingService.bookable()` — "which of my
children's teachers can I book" — issued a per-(child, host) pair of
DB round trips plus a `db.get()` per matched host inside a nested loop,
making the page's query count scale with children x distinct hosts (100+
sequential queries for a parent of 3 at a 20-teacher school). A similar
but lower-traffic N+1 existed in `CommonsService.revoke()`. Separately,
the new `booking` table had no index usable for a school-scoped or
student-scoped query on its own — every other new Phase 7 table in this
PR correctly leads its composite index with `school_id` per this repo's
"denormalize school_id onto child tables… so scoping is one predicate"
convention; `booking` was the one exception.

## Symptoms
Not observed in production — found via a multi-agent code review of
hbcaClassroom PR #13 before merge, a pass specifically asked to check for
N+1 queries and tenant-scoping index conventions in the new services and
migrations.

## Environment Details
- **Server/Host:** N/A — caught in review, pre-merge.
- **Services Affected:** `backend/app/services/bookings/service.py`
  (`bookable()`), `backend/app/services/commons_service.py` (`revoke()`),
  `booking` table/migrations.
- **Related Components:** Parent-teacher meeting booking (BK4 "who may
  book whom"), Course Commons educator-access revocation.
- **Time First Observed:** 2026-11-30, during PR #13 review.

## Investigation Steps

### 1. Initial Diagnosis
A review agent read `bookable()` and counted DB round trips per
loop iteration: `_people_active()` (2 `db.get()` calls), `_teaches()`
(1 query), then an extra `db.get()` for the matched host — all inside a
loop over every (child, host) pair.

### 2. Root Cause Analysis
The function was written pair-at-a-time (natural given how the "who can I
book" rule reads as a sentence — "each child, each of their teachers"),
but never batched the underlying lookups even though all children and all
candidate hosts were already known before the loop started.

### 3. Key Findings
- `revoke()`'s loop did `select(Course.id)` then `db.get(Course, id)` per
  row inside the loop instead of `select(Course)` once.
- The `booking` migration (`4f489d8e4814_bookings.py`) has
  `ix_booking_host (host_id, starts_at)` and
  `ix_booking_parent (booked_by, starts_at)` but nothing leading with
  `school_id` or `student_id` alone.
- The PR's EXCLUDE-constraint claim for "no double booking" was checked
  separately and found genuinely correct (real Postgres
  `ExcludeConstraint` with `btree_gist`, not app-level only) — not part of
  this issue.

## Root Cause
Two instances of the same pattern: a loop-friendly algorithm description
("for each X, for each Y...") implemented as literal nested per-row
queries instead of batch-loading the related rows up front, plus one new
table that didn't follow this repo's own stated tenant-scoping indexing
convention.

## Prevention / Rule
**Guardrail:** this repo's existing convention — "index anything you
filter or join on" + "denormalize school_id onto child tables… so scoping
is one predicate" (CLAUDE.md, "## Database") — should be checked
explicitly in review for every new migration's index set, not just
assumed because the convention is documented. For N+1s specifically, any
service method with a loop containing `await self.db.get(...)` or a
query call should be flagged in review as a candidate for batching before
merge, since this repo's "everything I/O is async" convention makes N+1s
easy to write without a synchronous-latency cue that something is wrong.

## Solution

### Immediate Fix
- `bookable()` rewritten to batch-load all children, all hosts, and all
  teacher/student course-enrollment pairs via `IN`-queries up front, then
  do the per-pair matching in Python.
- `revoke()` changed to `select(Course)` instead of `select(Course.id)` +
  per-row `db.get()`.
- New migration `a2f7c5e91b03_booking_school_student_indexes.py` adds
  `ix_booking_school (school_id, starts_at)` and
  `ix_booking_student (student_id, starts_at)`.
All fixed in PR #14 (`fix/pr13-review-findings` → `experimental`).

### Long-term Fix
None beyond the above; the guardrail above is a review-process change, not
a tooling one, since an automated N+1 detector isn't in place for this
stack.

## Prevention
- [x] Code changes required (PR #14)
- [ ] Monitoring/alerts to add — consider a slow-query log threshold once
      in production, to catch the next instance of this pattern
- [ ] Documentation to update — none needed, the convention was already
      documented correctly

## Related Issues
- Found alongside [[HBCA-2026-11-30-ws-rate-limit-bypass-malformed-frames]]
  and [[HBCA-2026-11-30-note-editor-stale-offline-save-closure]] in the
  same PR #13 review pass.
- Report: `reports/HBCA-2026-11-30-pr13-learning-commons-multi-agent-review.md`

## References
- hbcaClassroom PR #13: https://github.com/restk-solutions/hbcaClassroom/pull/13
- Fix PR #14: https://github.com/restk-solutions/hbcaClassroom/pull/14
- `hbcaClassroom/CLAUDE.md`, "## Database" section

---

**Resolved By:** Claude (multi-agent PR review, database-reviewer pass)
**Time to Resolution:** Same session as discovery
