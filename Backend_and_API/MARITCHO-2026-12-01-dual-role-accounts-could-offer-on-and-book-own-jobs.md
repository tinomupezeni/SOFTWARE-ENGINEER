# Dual-Role Accounts Could Offer On and Book Their Own Jobs

**Date:** 2026-12-01
**Project:** MARITCHO
**Environment:** Development
**Severity:** High
**Status:** Resolved

## Summary
A person using the same account as both buyer and worker (a supported,
tested "dual-role" pattern — see `test_dual_roles.py`) could submit a worker
offer on, and book, their own posted job. Reported directly by a user
("There should be a way for me not to take up my own jobs").

## Symptoms
- A buyer who also registers worker skills could see their own open job in
  `GET /jobs/open` (the "jobs I could offer on" feed), submit a
  `POST /jobs/{id}/offers` on it, and even `POST /jobs/{id}/book` themselves
  as the assigned worker — all with no error.

## Environment Details
- **Server/Host:** N/A (backend logic bug, environment-independent)
- **Services Affected:** `backend/app/apps/jobs/domain/services.py`
  (`SubmitJobOfferUseCase`, `BookJobUseCase`, `GetJobEligibilityUseCase`,
  `ListOpenJobsForWorkerUseCase`, `SearchOpenJobsUseCase`),
  `backend/app/apps/jobs/domain/eligibility.py`
- **Related Components:** Job matching/offer/booking flow, dual-role
  accounts (same person id for both buyer and worker identity — there is no
  separate worker-profile id)
- **Time First Observed:** User report, 2026-11-30; investigated and fixed
  2026-12-01.

## Investigation Steps

### 1. Initial Diagnosis
User reported the gap directly via WhatsApp. Traced through every place a
worker can see, offer on, or be booked for a job: `GetJobEligibilityUseCase`,
`SubmitJobOfferUseCase`, `BookJobUseCase`, `ListOpenJobsForWorkerUseCase`,
`SearchOpenJobsUseCase`.

### 2. Root Cause Analysis
`evaluate_job_eligibility` (in `eligibility.py`) only ever checks trade/skill
match — it has no concept of "is this worker the same person who posted the
job." None of the five use cases above compared `worker_id` to
`job.buyer_id` anywhere. `test_dual_roles.py` existed and tested that a
dual-role account's own-job *visibility* as a buyer worked correctly, but
never tested the reverse direction (dual-role account offering on/booking
their own job as a worker) — so the gap had no failing test to catch it.

### 3. Key Findings
- `SubmitJobOfferUseCase.execute`: no buyer/worker identity check at all.
- `BookJobUseCase.execute`: checked `job.buyer_id != buyer_id` (is this
  caller allowed to book at all) but never `worker_id == buyer_id` (is the
  caller trying to book themselves).
- `ListOpenJobsForWorkerUseCase.execute` and `SearchOpenJobsUseCase.execute`:
  a dual-role account's own posted jobs appeared in their own "jobs I could
  offer on" feed and search results, a dead end even before the above gap
  existed, and confusing regardless.

## Root Cause
Dual-role accounts were deliberately supported (same person id, two
capabilities) but the matching/offer/booking code only ever modeled "is this
worker eligible by trade," never "is this worker the same person as the
buyer." Nothing wired the one check that validates a self-referential
job/offer/booking.

## Prevention / Rule
**Guardrail:** `own_job_eligibility()` in `eligibility.py` is now the single
place that answers "is this worker the same person as this job's buyer,"
called at every surface that lets a worker see, offer on, or be booked for a
job (`GetJobEligibilityUseCase`, `SubmitJobOfferUseCase`, `BookJobUseCase`),
plus filtered out of the two listing/search use cases
(`ListOpenJobsForWorkerUseCase`, `SearchOpenJobsUseCase`) so it's not even
visible as an option. Any new "can a worker do X with this job" use case
should call `own_job_eligibility()` first, the same way it must already call
`evaluate_job_eligibility()` for trade matching — the two checks are
independent and both required.

This closes the specific gap because a future reviewer/implementer sees one
named function to reach for, rather than having to remember "also check
buyer_id != worker_id" ad hoc at each new call site (which is exactly how
this gap happened — four of five call sites never did).

## Solution

### Immediate Fix
Added `own_job_eligibility(job_trade, buyer_id, worker_id)` to
`eligibility.py`, returning a `JobEligibility(is_eligible=False, reason="You
posted this job, so you can't take it up yourself.")` when `worker_id ==
buyer_id`. Wired it into:
- `GetJobEligibilityUseCase.execute` — checked before `evaluate_job_eligibility`.
- `SubmitJobOfferUseCase.execute` — same, raises `ValidationConflictError` (422).
- `BookJobUseCase.execute` — direct `worker_id == buyer_id` check, raises
  `ValidationConflictError` (422), before the status/skill checks.
- `ListOpenJobsForWorkerUseCase.execute` — filters `job.buyer_id != worker_id`
  into the trade-eligibility list comprehension.
- `SearchOpenJobsUseCase.execute` — same filter added to the per-row loop.

### Long-term Fix
None needed beyond the above — this was a missing check, not a structural
gap requiring a schema or architecture change.

## Prevention
- [ ] Configuration changes needed — no
- [ ] Monitoring/alerts to add — no
- [x] Documentation to update — none beyond this entry; the guardrail is the
      named function itself, not a doc
- [x] Code changes required — done (see above)
- [x] Test added:
      `test_dual_role_account_cannot_offer_on_or_book_their_own_job` in
      `tests/test_dual_roles.py`, covering all four surfaces (open-jobs
      feed, eligibility check, offer submission, booking).

## Related Issues
- None (first report of this class of bug for MARITCHO).

## References
- `backend/app/apps/jobs/domain/eligibility.py`
- `backend/app/apps/jobs/domain/services.py`
- `backend/tests/test_dual_roles.py`

---

**Resolved By:** tinomupezeni (with Claude)
**Time to Resolution:** Same day as report.
