# Monthly statement pack: aging date mismatch, silent retry failure, auth-after-validation

**Date:** 2026-12-17
**Project:** ChemgleeERP
**Environment:** Development (found via code review before merge; not yet in production)
**Severity:** Medium
**Status:** Resolved

## Summary
A `/code-review medium` pass against open PR #13 (monthly statement pack feature, `master` → `main`)
found three related correctness/security bugs before merge: aged receivables/payables used the wrong
reference date, a failed email send was never retried, and two new POST endpoints checked permission
after validating the request body instead of before.

## Symptoms
None observed in production — these were caught by review before the PR merged, not reported by a user.

## Environment Details
- **Server/Host:** N/A (pre-merge, local/CI only)
- **Services Affected:** `apps.reporting` (monthly statement pack feature, backend)
- **Related Components:** `selectors/monthly_pack.py`, `management/commands/send_monthly_statement_pack.py`, `api/views.py`
- **Time First Observed:** 2026-12-17, during review of PR #13

## Investigation Steps

### 1. Initial Diagnosis
Ran `/code-review medium` against PR #13 per user request ("check out the open prs and review against the
code review guide"). The reviewer forked and read the diff plus surrounding code for all three
`apps.reporting` files touched by the feature.

### 2. Root Cause Analysis
- `_aged_summary()` in `selectors/monthly_pack.py` called `aged(kind)` with no date argument, so `aged()`
  defaulted to `timezone.localdate()` (today) regardless of which month's pack was being built — while
  `profit_and_loss`/`balance_sheet` in the same function correctly used the period's `end` date.
- `send_monthly_statement_pack.py --if-due` guarded only on `MonthlyStatementPack.objects.filter(period_start=start).exists()`,
  not on `email_status`. Once a send failed (recorded as `email_status="failed"`), the row already existed,
  so every subsequent daily cron run printed "Not due." forever — and the command exited 0 /
  `self.style.SUCCESS` even on a failed send, so monitoring saw a healthy run.
- `StatementPackConfigListView.post` and `MonthlyStatementPackSendView.post` in `api/views.py` ran serializer
  validation before `require_capability`, unlike every other view in the same file (which checks capability
  as the first line of the handler).

```bash
cd backend && python -m pytest apps/reporting -q   # 55 passed, used to confirm the fix didn't regress anything
ruff check apps/reporting && lint-imports           # clean
```

### 3. Key Findings
- `apps.accounting.public.aged(kind, today=...)` already accepted an optional `today` override — the bug
  was simply not threading the pack's own period end through to it.
- The retry bug is a classic "existence check used as an idempotency guard" mistake: existence ≠ success.
- The auth-ordering bug matched a consistent pattern everywhere else in the file except these two new views,
  suggesting it was an oversight during the new feature's authoring rather than a deliberate deviation.

## Root Cause
1. `_aged_summary` didn't accept or pass a reference date, defaulting to "now" instead of the report's period end.
2. The `--if-due` idempotency check conflated "a pack row exists" with "a pack was successfully sent."
3. Two new POST handlers didn't follow the file's existing "capability check first" convention.

## Prevention / Rule
**Guardrail:** Any report/selector function that takes a period/`as_of` date must have that date threaded
into *every* sub-query it calls (no sub-call left to default to "today") — reviewed by grep: `grep -n "def _"`
inside a report selector module should show no call without an explicit date kwarg when the module takes
one anywhere. For idempotency guards gated on "does a row exist," the check must include the status field
that defines success, not existence alone. For authorization in DRF views, `require_capability` (or
equivalent) must be the first statement in every handler — this is already the dominant pattern in
`apps/reporting/api/views.py`; the fix brings the two new views into line with it, and future reviews should
flag any new handler that doesn't open with it.

## Solution

### Immediate Fix
Fixed as part of the same review pass, before the PR was merged — no production impact to roll back.

```bash
# selectors/monthly_pack.py: thread the period end through to aged()
# management/commands/send_monthly_statement_pack.py: check email_status, not just row existence;
#   exit non-zero (CommandError) when the send didn't actually succeed
# api/views.py: require_capability as the first line of both new POST handlers
```

### Long-term Fix
Already captured above as the prevention rule; no further structural change needed.

## Prevention
- [x] Code changes required (done, same commit)
- [ ] Configuration changes needed
- [ ] Monitoring/alerts to add — consider alerting on `MonthlyStatementPack.email_status="failed"` rows,
      since the command no longer silently swallows this but nothing currently watches for it proactively.
- [ ] Documentation to update

## Related Issues
- Report: `reports/ChemgleeERP-2026-12-17-pr-review-and-merge.md`

## References
- PR #13: https://github.com/winstonjthinker/ChemgleeERP/pull/13
- Commit `f469c32` on `master`, merged into `main`

---

**Resolved By:** Claude Sonnet 5 (code review + fix, approved by Tinomupezeni Mupezeni)
**Time to Resolution:** Same session as discovery (~30 min from review to merge)
