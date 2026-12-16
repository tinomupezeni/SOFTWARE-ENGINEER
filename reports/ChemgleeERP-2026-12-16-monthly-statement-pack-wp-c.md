# WP-C: critical alerts engine audit and the monthly statement pack

**Date:** 2026-12-16
**Project:** ChemgleeERP
**Type:** Audit / targeted feature
**Status:** Completed

## Summary
ProjectFlow task b9937ecf ("Implement critical alerts engine (in-app pop-ups & mobile reminders) and new BFF KPIs") asked
to raise alerts for expiring stock, low stock, overdue follow-ups, tender deadlines, and overdue invoices, and add new
executive KPIs and a monthly statement pack. Auditing found every piece except the monthly statement pack already built
from earlier session work: in-app critical-alert pop-ups (`AlertBell.tsx`), WhatsApp/email phone reminders (ADR
0076/0091), alert rules covering all five named conditions, and a comprehensive executive dashboard (`bff/composers/
dashboard.py::_exec`) with revenue, gross profit, receivables, payables, cash, stock value and WIP KPIs. Built the
monthly statement pack as the one missing piece, following the daily activity report's established pattern. Also found
and fixed, while verifying with the full suite, a pre-existing float-money guardrail violation left by unrelated
concurrent work (ADR 0124).

## Context / Trigger
Direct continuation of the user's "work through the ChemgleeERP backlog sequentially with TDD, picking up the next
task" instruction, following the earlier WP-C outbound-WhatsApp-reminders task in the same session.

## Scope
**Included:** auditing the task's six named pieces (in-app pop-ups, mobile reminders, alerts for the five named
conditions, executive KPIs, monthly statement pack) against the actual code; building the monthly statement pack
(config, send command, idempotency, API, management command, tests); fixing the float-money guardrail failure
discovered while verifying.

**Excluded:**
- No frontend UI was added for configuring the monthly statement pack's recipients (mirrors the daily activity report,
  which also has no dedicated settings screen yet — both are API/management-command only for now). Noted as a
  follow-up.
- The float-money fix in `apps/purchasing/selectors/analytics.py` is unrelated to WP-C; it is bundled in the same PR
  only because it was found while verifying this task's work, not because it is in scope for WP-C.

## Method
Same audit-first approach as the prior two WhatsApp tasks this session: read the task description's named pieces,
grep every one of them against the actual code before assuming anything is missing. This found five of six pieces
already built (from this session's own earlier work and other, unrelated prior sessions), and one genuine gap. Built
the gap by directly copying the shape of an existing, already-tested mechanism (`apps.performance.services.reports`'s
daily activity report: effective-dated config, idempotent-per-period send record, management command with `--if-due`,
capability-gated API) rather than inventing a new pattern, since the two features are functionally identical except for
period length and content.

## Decisions & Findings
- **In-app pop-ups:** `frontend/src/modules/notifications/components/AlertBell.tsx` already shows a modal that stays on
  screen until a critical alert is acknowledged. No changes needed.
- **Mobile reminders:** ADR 0076's WhatsApp/email phone-reminder mechanism (`apps/notifications/services/alerts.py`),
  extended earlier this session to cover overdue follow-ups. No changes needed.
- **Alert coverage for the five named conditions:** `expiring_lot`, `low_stock`, `overdue_follow_up`, `tender_deadline`,
  `overdue_receivables` are all in `DEFAULT_RULES` (`apps/notifications/domain/rules.py`). No changes needed.
- **Executive KPIs:** `bff/composers/dashboard.py::_exec` already builds revenue, gross profit, receivables, payables,
  cash, stock value, WIP, and the integrity-check tile, each fully labelled (period, basis, source, drill-down, last
  event) per decision 0019. No changes needed.
- **The gap — monthly statement pack:** nothing in the codebase bundled a calendar month's balance sheet, P&L, and aged
  receivables/payables totals into one send. Built `apps.reporting`'s `MonthlyStatementConfig`/`MonthlyStatementPack`
  models, a selector (`selectors/monthly_pack.py`) that composes the existing `balance_sheet`/`profit_and_loss`/`aged`
  read models (no new financial logic — the pack only bundles figures a user could already pull from three separate
  reports), a service (`services/monthly_pack.py`) mirroring `send_daily_report`'s idempotency/resend/capability rules,
  a management command, and `acct.reports`-gated API endpoints.
- **Found during verification, not part of WP-C:** `apps/purchasing/selectors/analytics.py`'s vendor-delivery ranking
  (ADR 0124, landed via an earlier rebase this session) cast `median_days_late` through `float()` purely to get a sort
  key, tripping the repo's float-money guardrail. Fixed by keeping the pre-formatted numeric value instead of
  re-deriving it from a string. Full detail in its own bug-log entry (cross-referenced below).

## Changes Made
- `backend/apps/reporting/models.py` — `MonthlyStatementConfig`, `MonthlyStatementPack`.
- `backend/apps/reporting/migrations/0003_monthlystatementconfig_monthlystatementpack.py`.
- `backend/apps/reporting/selectors/monthly_pack.py` — `monthly_statement_pack`, `month_bounds`, `previous_month_start`,
  `as_json`, `as_text`.
- `backend/apps/reporting/services/monthly_pack.py` — `set_statement_config`, `config_on`, `default_period`,
  `send_monthly_statement_pack`.
- `backend/apps/reporting/api/serializers.py` (new) — `StatementConfigInput`, `SendStatementPackInput`.
- `backend/apps/reporting/api/views.py` / `urls.py` — `monthly-statement-configs`, `monthly-statement-packs`,
  `monthly-statement-packs/send`, `monthly-statement-packs/{id}` (`acct.reports`).
- `backend/apps/reporting/management/commands/send_monthly_statement_pack.py`.
- `backend/apps/reporting/tests/test_monthly_statement_pack.py` — config rules, send/resend/idempotency, the
  management command's `--if-due`, and the API (unknown-field rejection, 403 for a non-`acct.reports` user).
- `docs/api/api-contract.md` — documented the three new routes (required for
  `verification/test_api_conformance.py::test_every_route_is_documented_in_the_contract` to pass).
- `backend/apps/purchasing/selectors/analytics.py` — float-money guardrail fix (separate commit; see its own bug log).
- Committed as `aca39b1` (purchasing fix) and `a7e69d1` (monthly pack feature) on `master`; pushed; opened PR #13
  (`master` → `main`), not yet merged.

## Verification
- New tests (4) green: config rules, send/resend/idempotency/future-month/capability checks, management command
  `--if-due` and error paths, API (unknown-field rejection, 403, detail content).
- `lint-imports`: 29/29 contracts kept, 0 broken.
- `ruff check .`: clean.
- `verification/test_api_conformance.py`: failed on the three undocumented routes, fixed by documenting them, then
  green.
- Full backend `pytest -q`: one unrelated failure found (`test_money_is_never_a_float`), fixed, then 100% pass on a
  from-scratch re-run.

## Follow-ups / Deferred
- No frontend settings screen for configuring the monthly statement pack's recipients — same gap as the daily activity
  report; both are currently API/management-command only. A natural pairing for a future "notification settings" UI
  task.
- PR #13 is open (`master` → `main`), not yet merged — awaiting the user's decision per the new branch workflow
  (CLAUDE.local.md: push to `master`, PR to `main`, never push directly to `experimental`/`main`).

## References
- `Backend_and_API/ChemgleeERP-2026-12-16-purchasing-analytics-float-money.md`
- `Backend_and_API/ChemgleeERP-2026-12-16-overdue-follow-up-never-phoned.md` (the prior WP-C task this one follows)
- ADR 0022 (WP-C), ADR 0076, ADR 0091, decision 0019 (dashboard figure labelling), ADR 0124

---

**Completed By:** Claude (session work for tinomupezeni)
**Duration:** ~2 hours
