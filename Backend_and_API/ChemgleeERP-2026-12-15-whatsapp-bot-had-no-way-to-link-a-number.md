# WhatsApp bot was fully built but no account could ever be linked to it

**Date:** 2026-12-15
**Project:** ChemgleeERP
**Environment:** Development
**Severity:** Medium
**Status:** Resolved

## Summary
The WhatsApp bot (ADR 0022 WP-C: manufacturing formulas, staff directory, quick overviews) was fully built on both
the Django and Node.js sides, with its own passing contract tests and a complete menu tree — but there was no way,
anywhere in the product, for an administrator to actually link a user's WhatsApp number. The bot's own denial
message told an unrecognized sender to "ask your administrator to add your WhatsApp number to your profile," but
no such capability existed.

## Symptoms
- `identity.User.whatsapp_number` (the field the bot resolves senders by) existed on the model and in
  `find_active_user_by_whatsapp`, but was never writable through any service, API endpoint, or serializer.
- `UserInput` (create user) and `UserAdminSerializer` (admin view/edit) both omitted the field entirely.
- Every inbound WhatsApp message, for every real user, would have resolved to "this number is not linked" forever,
  regardless of how correctly the bot's own menus were built.

## Environment Details
- **Server/Host:** n/a (code-level gap, not an environment issue)
- **Services Affected:** `apps.identity` (admin API), `bff` (WhatsApp interact endpoint, indirectly — unusable
  without a way to link a number)
- **Related Components:** `apps/identity/services/access.py`, `apps/identity/api/views.py`,
  `apps/identity/public.py`, `bff/views/whatsapp.py`
- **Time First Observed:** 2026-12-15, while verifying the "Build interactive WhatsApp bot" ProjectFlow task

## Investigation Steps

### 1. Initial Diagnosis
The bot's menu composer (`bff/composers/whatsapp.py`) was complete: home, manufacturing formulas/MOs, staff
directory/activity, overview KPIs/stock/alerts, all with passing tests. The architecture (signed HMAC contract,
Node.js transport, Django intelligence) was exactly as `docs/api/whatsapp-bot-contract.md` describes. This looked
like a "verification only" task, matching the prior two WP-A tasks.

### 2. Root Cause Analysis
```bash
grep -n "whatsapp_number" apps/identity/api/*.py apps/identity/services/*.py apps/identity/public.py
# -> only apps/identity/public.py:74 (a read-only lookup by number)
```
No create/update path touched the field at all.

### 3. Key Findings
- `UserInput` (used by `POST /identity/users`) has no `whatsapp_number` field.
- `UserAdminSerializer` (the admin's view of a user) has no `whatsapp_number` field either, so even reading it back
  wasn't possible.
- There was no `UserSetWhatsAppView`-equivalent next to the existing `UserSetRolesView`/`UserActivateView` pattern.

## Root Cause
The WhatsApp bot's contract and bot-side resolver were built end to end, but the admin-facing half of the feature
— actually linking a number to an account — was never implemented. The contract doc's own denial-message copy
describes a capability that doesn't exist, which is how the gap stayed invisible: every test that exercised the
bot used a number inserted directly via the ORM in a fixture, never through a real admin action.

## Prevention / Rule
**Guardrail:** `demo/tests/test_seed_demo.py`'s new `_whatsapp_bot_is_linked_and_exercised` links its demo numbers
exclusively through `identity.public.set_whatsapp_number` — the same path a real administrator uses — never by
writing to `User.whatsapp_number` directly. Because the demo's own end-to-end test is the project's standing
regression gate, this keeps the admin-facing linking capability load-bearing: if it were ever removed again, the
whole demo seed would fail, not just an isolated unit test.

This closes the gap because the earlier failure mode was specifically that unit/contract tests could resolve a
number that no admin action had ever produced — a demo flow that must go through the real linking API cannot do
that.

## Solution

### Immediate Fix
Added `identity.services.access.set_whatsapp_number` (`identity.manage`, E.164 validation via regex, uniqueness
check), `POST /identity/users/{id}/whatsapp`, exposed it via `identity.public.set_whatsapp_number`, and added the
field to `UserAdminSerializer`. Documented the route in `docs/api/api-contract.md`.

### Long-term Fix
None further needed for the backend/contract layer. A follow-up (noted below) is a Settings/Staff-directory UI
control to call this endpoint — currently it's reachable only via direct API call, with no frontend form yet.

## Prevention
- [x] Code changes required — done (service, endpoint, serializer field, migration for the new audit action,
      contract doc).
- [ ] Documentation to update — `docs/api/whatsapp-bot-contract.md` already describes the admin flow correctly;
      no change needed there.
- [ ] Monitoring/alerts to add — n/a.
- [ ] Configuration changes needed — n/a.

## Related Issues
- `reports/ChemgleeERP-2026-12-15-whatsapp-bot-formulas-staff-overview.md` (the full task report).

## References
- `docs/api/whatsapp-bot-contract.md` §2.2 (the admin-linking flow this closes the gap on).
- ADR 0022 WP-C.

---

**Resolved By:** Claude (session with user)
**Time to Resolution:** Same session as discovery
