# WP-C: WhatsApp outbound reminders for alerts, follow-ups, deadlines, and daily digests

**Date:** 2026-12-16
**Project:** ChemgleeERP
**Type:** Audit / targeted fix
**Status:** Completed

## Summary
ProjectFlow task 22501609 asked to "connect notifications and scheduled digests to messaging's
WhatsApp channel with user phone mapping, delivery logging, and graceful fallback when
credentials are unset" for alerts, follow-ups, deadlines, and daily digests. Auditing the
codebase found that three of the four named categories (critical alerts generally, tender
deadlines specifically, and the daily digest) were already fully wired from earlier,
concurrently-landed session work (ADR 0076, ADR 0091). The one real gap was overdue client
follow-ups, whose alert rule never opted into the existing phone-reminder mechanism. Fixed with
a one-line default flip plus a regression test, verified end to end, and pushed.

## Context / Trigger
Direct continuation of the user's "work through the ChemgleeERP backlog sequentially with TDD"
instruction. This task was picked as the natural next step after completing the inbound
WhatsApp bot task (same session, prior entry), since it is the outbound counterpart named in
ADR 0022 WP-C.

## Scope
**Included:** auditing every existing WhatsApp send path (alerts, daily digest, document/quote
dispatch) against the task's four named categories (alerts, follow-ups, deadlines, daily
digests); closing the one real gap found (overdue follow-ups never got phoned).

**Excluded:**
- No new messaging infrastructure was built — `apps.messaging.public.send_whatsapp`,
  `whatsapp_configured`, and the retry/fallback/delivery-logging mechanism already existed and
  needed no changes.
- `overdue_receivables` (customer invoices past due) is also missing `phone_reminder=True` but
  was not named in this task's scope ("alerts, follow-ups, deadlines, and daily digests" — the
  task names follow-ups and deadlines specifically, not every alert kind); left as-is, noted as
  a possible future follow-up rather than silently bundled into this change.
- No change to already-provisioned `AlertRule` database rows in any running environment — the
  new default only applies on fresh installs/seeds via `install_default_rules()`'s
  `get_or_create`; an existing environment must flip the flag through the `notify.manage`
  `update_rule` admin action.

## Method
Same approach as the prior WhatsApp-bot task: grep every module for the relevant public-API
calls first (`send_whatsapp`, `whatsapp_configured`) to establish what's actually wired before
assuming a gap exists, rather than trusting the task description's framing at face value. This
surfaced that most of the described scope was already done by other concurrent work landed on
`experimental` during this session (and the prior one) — the task description had not been kept
in sync with that. Found the one real discrepancy by reading `DEFAULT_RULES` line by line
against the four named categories. Wrote a failing test first (TDD), confirmed red, applied the
one-line fix, confirmed green.

## Decisions & Findings
- **Alerts (general):** `apps/notifications/services/alerts.py::send_phone_reminders`/`_phone`
  (ADR 0076) already sends any critical, unacknowledged alert of a `phone_reminder=True` rule by
  WhatsApp, falling back to email, with retry/give-up and full delivery logging via
  `messages_for`/`send_whatsapp`. No changes needed.
- **Deadlines:** `tender_deadline` already has `phone_reminder=True`. No changes needed.
- **Daily digests:** `apps/performance/services/reports.py::send_daily_report` already sends to
  configured `whatsapp_recipients` via `send_whatsapp`, recording `not_configured` when the
  channel isn't set up (graceful fallback, as required). No changes needed.
- **Follow-ups — the gap:** `overdue_follow_up`'s `RuleDefault` in
  `backend/apps/notifications/domain/rules.py` had no `phone_reminder=True`, so a critical
  overdue-follow-up alert never triggered a phone reminder regardless of whether the owning
  salesperson had a WhatsApp number linked (the capability added in the immediately preceding
  session task). Fixed by adding the flag.

## Changes Made
- `backend/apps/notifications/domain/rules.py` — `overdue_follow_up`'s `RuleDefault` now sets
  `phone_reminder=True`.
- `backend/apps/notifications/tests/test_alerts.py` — added
  `test_overdue_follow_ups_and_tender_deadlines_get_a_phone_reminder_by_default`, asserting both
  `overdue_follow_up` and `tender_deadline` are phone-reminder-enabled by default (confirmed red
  before the fix, green after).
- Committed as `8181f3c` on `experimental`; rebased cleanly onto a large batch of concurrent
  upstream work (ADR 0116–0124, zero conflicts); pushed as `d882a27`.

## Verification
- New test confirmed red before the fix (`AssertionError` on `overdue_follow_up`), green after.
- `apps/notifications/` suite: 23/23 passed, before and after rebase.
- Full backend `pytest -q`: 100% pass (run before rebase, re-checked after via the app-scoped
  suite and `lint-imports`/`ruff` post-rebase).
- `lint-imports`: 29/29 contracts kept, 0 broken.
- `ruff check .`: clean.

## Follow-ups / Deferred
- `overdue_receivables` lacks `phone_reminder=True` too — out of this task's named scope, left
  as a candidate for a future task rather than bundled in here.
- Already-provisioned environments (including the demo seed, if it has pre-existing `AlertRule`
  rows from before this change) will not retroactively pick up the new default; they need an
  explicit `update_rule` call or a fresh `install_default_rules()` on an empty table.

## References
- `Backend_and_API/ChemgleeERP-2026-12-16-overdue-follow-up-never-phoned.md`
- `Backend_and_API/ChemgleeERP-2026-12-15-whatsapp-bot-had-no-way-to-link-a-number.md`
- ADR 0022 (WP-C), ADR 0076, ADR 0091

---

**Completed By:** Claude (session work for tinomupezeni)
**Duration:** ~1 hour
