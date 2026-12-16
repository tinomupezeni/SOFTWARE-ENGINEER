# Overdue client follow-ups never triggered the WhatsApp/email phone reminder

**Date:** 2026-12-16
**Project:** ChemgleeERP
**Environment:** Development (`experimental` branch)
**Severity:** Medium
**Status:** Resolved

## Summary
The alerts engine (ADR 0026) already had a general-purpose "phone reminder" mechanism
(ADR 0076): a critical alert whose rule has `phone_reminder=True` gets sent to the owning
user by WhatsApp, falling back to email, with delivery-logged retries. The `overdue_follow_up`
rule — a client follow-up gone overdue (ADR default: critical after 3 days late) — was never
opted into this mechanism, so a salesperson with a WhatsApp number linked (the capability
added in the prior session's work) still never got phoned about an overdue follow-up, only a
silent in-app alert.

## Symptoms
- No symptom visible from outside; found by reading the WP-C ProjectFlow task ("Wire WhatsApp
  outbound reminders for alerts, follow-ups, deadlines, and daily digests") against the actual
  `DEFAULT_RULES` list and discovering `overdue_follow_up` was the one named-in-scope kind
  missing `phone_reminder=True` (`tender_deadline` already had it; the daily digest and general
  alert phone-reminder paths were already wired in prior sessions).

## Environment Details
- **Server/Host:** n/a (application code)
- **Services Affected:** `apps.notifications` (alert rules), downstream WhatsApp/email delivery
  via `apps.messaging`
- **Related Components:** `apps/notifications/domain/rules.py` (`DEFAULT_RULES`),
  `apps/notifications/services/alerts.py` (`send_phone_reminders`, `_phone`)
- **Time First Observed:** 2026-12-16, during WP-C task pickup

## Investigation Steps

### 1. Initial Diagnosis
Grepped every module for `send_whatsapp`/`whatsapp_configured` callers to map what was already
wired: `apps/notifications/services/alerts.py` (critical-alert phone reminders),
`apps/performance/services/reports.py` (daily digest), `apps/documents/services/documents.py`
(quotation dispatch) — all three named-in-scope categories ("alerts", "daily digests",
"deadlines" via `tender_deadline`) already had WhatsApp wired from earlier sessions.

### 2. Root Cause Analysis
Read `apps/notifications/domain/rules.py`'s `DEFAULT_RULES` list line by line against which
entries set `phone_reminder=True`. `overdue_follow_up` — explicitly named in the task's scope
("follow-ups") — was the only one of the four named categories without it.

```bash
grep -n "phone_reminder=True" backend/apps/notifications/domain/rules.py
```

### 3. Key Findings
- The phone-reminder mechanism itself (retry/give-up, WhatsApp→email fallback, delivery
  logging) was correct and well-tested generically (`test_alerts.py`), just never opted in
  for this one alert kind.
- `install_default_rules()` uses `get_or_create`, so the fix only takes effect for systems that
  install the rule fresh (new demo seeds, new environments) or have no existing `AlertRule` row
  for `overdue_follow_up` yet — an already-provisioned environment's rule row must be flipped
  via the existing `notify.manage` `update_rule` admin action if needed.

## Root Cause
`RuleDefault("overdue_follow_up", ...)` in `DEFAULT_RULES` was declared without
`phone_reminder=True`, so `send_phone_reminders()` never selected `overdue_follow_up` alerts
for sending, regardless of severity or whether the owning user had a WhatsApp number.

## Prevention / Rule
**Guardrail:** a test asserting, by name, which `DEFAULT_RULES` kinds carry `phone_reminder=True`
(`test_overdue_follow_ups_and_tender_deadlines_get_a_phone_reminder_by_default`) — any future
change that silently drops the flag from a rule this test names will fail CI, rather than
depending on someone noticing a one-line dataclass default drifted from intent.

This directly closes the gap: the rule's intended phone-reminder scope is now asserted in code,
not just implied by a ProjectFlow task description.

## Solution

### Immediate Fix
Added `phone_reminder=True` to the `overdue_follow_up` `RuleDefault` in
`backend/apps/notifications/domain/rules.py`.

```bash
# apps/notifications/domain/rules.py
RuleDefault("overdue_follow_up", "Client follow-up overdue (days late before critical)", 0, 3,
            "crm.manage", phone_reminder=True)
```

### Long-term Fix
None needed beyond the guardrail test above; the mechanism itself required no changes.

## Prevention
- [x] Code changes required (one-line default flip)
- [x] Regression test added
- [ ] Configuration changes needed (existing environments with a provisioned `AlertRule` row
      must flip it via Settings or `update_rule` — not automatic)
- [ ] Monitoring/alerts to add
- [ ] Documentation to update

## Related Issues
- Builds on `ChemgleeERP-2026-12-15-whatsapp-bot-had-no-way-to-link-a-number.md` (the admin
  WhatsApp-number-linking capability this reminder now depends on).

## References
- ADR 0076 (phone reminders), ADR 0026 (alerts engine)
- `reports/ChemgleeERP-2026-12-16-whatsapp-outbound-reminders-wp-c.md`

---

**Resolved By:** Claude (session work for tinomupezeni)
**Time to Resolution:** ~30 minutes
