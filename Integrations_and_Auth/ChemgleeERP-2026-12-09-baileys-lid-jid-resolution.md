# Baileys WhatsApp Bot Fails to Match Phone & Reply on `@lid` Direct Messages

**Date:** 2026-12-09
**Project:** ChemgleeERP
**Environment:** Development (Docker Compose — Baileys live link)
**Severity:** High
**Status:** Resolved

## Summary
Inbound WhatsApp DMs delivered by newer WhatsApp clients use a privacy LID (`<id>@lid`) as `m.key.remoteJid` and place the real E.164 phone JID in `m.key.remoteJidAlt`. `baileys.mjs` extracted digits directly from `remoteJid` and sent replies to `<lid>@s.whatsapp.net`, causing both user lookup failure in Django and silent reply delivery failure on WhatsApp.

## Symptoms
- Sending `"hi"` from `+263719509816` to the bot resulted in no reply on WhatsApp.
- Django logged `POST /bff/v1/whatsapp/interact 200 248`, and `InboundWhatsAppEvent` recorded `from_phone = "+177494338605139"` (the LID, not `+263719509816`).

## Environment Details
- **Server/Host:** Local Docker Compose (`chemgleeerp-whatsapp-bot-1`)
- **Services Affected:** `whatsapp-bot` (`@whiskeysockets/baileys` v6.7.24)
- **Related Components:** `whatsapp-bot/src/transports/baileys.mjs`, `whatsapp-bot/src/index.mjs`
- **Time First Observed:** 2026-12-09 12:02 UTC+2

## Investigation Steps

### 1. Initial Diagnosis
Confirmed `POST /bff/v1/whatsapp/interact` returned `HTTP 200` (248 bytes, the size of the unlinked-phone response).

### 2. Root Cause Analysis

```bash
docker compose -f docker-compose.whatsapp.yml exec -T backend python manage.py shell -c "from apps.messaging.models import InboundWhatsAppEvent; print(list(InboundWhatsAppEvent.objects.values('message_id','from_phone')[:5]))"
```

### 3. Key Findings
- `from_phone` was `+177494338605139` (a WhatsApp `@lid` identifier) instead of `+263719509816`.
- `baileys.mjs` neither checked `m.key.remoteJidAlt` for `@lid` JIDs nor preserved `m.key.remoteJid` as the reply target when sending responses.

## Root Cause
WhatsApp's LID migration sends DMs with `remoteJid = "<lid>@lid"` and `remoteJidAlt = "<e164>@s.whatsapp.net"`. Parsing `remoteJid` as a phone number produces an invalid E.164 number and breaks both user lookup and outbound `sendMessage` routing.

## Prevention / Rule
**Guardrail:** Any Baileys inbound handler MUST resolve E.164 phone numbers via `resolvePhoneJid(m.key)` (preferring `remoteJidAlt` when `remoteJid` ends with `@lid`, and stripping `:device` suffixes) and MUST pass `m.key.remoteJid` as `replyJid` for replies, covered by a dedicated unit test in `whatsapp-bot/test/contract.test.mjs`.

Unit-testing the `@lid` + `remoteJidAlt` and `:device` JID formats locks in compatibility with WhatsApp's LID protocol.

## Solution

### Immediate Fix
- Added `resolvePhoneJid(key)` and `:device` stripping in `jidToE164()` in `whatsapp-bot/src/transports/baileys.mjs`.
- Passed `{ replyJid: jid }` through `onInbound` → `transport.send(...)` in `baileys.mjs` and `index.mjs`.
- Added unit test in `whatsapp-bot/test/contract.test.mjs` and rebuilt `whatsapp-bot` container.

### Long-term Fix
Committed to `ChemgleeERP` `experimental`.

## Prevention
- [x] Code changes applied (`resolvePhoneJid` + `replyJid`)
- [x] Unit test added in `whatsapp-bot/test/contract.test.mjs`

## Related Issues
- None

## References
- `whatsapp-bot/src/transports/baileys.mjs`

---

**Resolved By:** Antigravity
**Time to Resolution:** ~3 minutes
