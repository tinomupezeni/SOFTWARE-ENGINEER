# Kestrel Dispatch: Milestone1.md Security Redaction & Harare Field-Resilience Upgrades

**Date:** 2026-12-14
**Project:** KESTREL
**Type:** Feature & Security Hardening (`Milestone1.md`)
**Status:** Completed

## Summary
Audited the codebase against `Milestone1.md` and implemented all six remaining operational security and Harare field-resilience upgrades: strict public payload redaction (including `handover_pin`), 3-strike PIN lockout with Dispatcher audit-logged override, client-side Canvas seal photo compression (≤150 KB), Screen Wake Lock + IndexedDB offline sync queue, split Sender/Recipient WhatsApp messages + landmarks + editable Seal ID + `USD`/`ZWG`, and rider deep links / Fleet Map ping-staleness / post-delivery B2B lead CTA.

## Context / Trigger
User added `Milestone1.md` (`BLUEPRINT_M1.md`) and selected Option 1 (strictly redact `handover_pin` on public tracking links alongside phone numbers and pricing, delivering the PIN privately via the Recipient WhatsApp message).

## Scope
- **Included:** `src/db/schema.ts`, `src/lib/dispatch.ts`, `src/lib/media-resilience.ts` (new), `src/lib/staff-store.server.ts`, `src/lib/staff-api.ts`, `src/components/kestrel/staff.tsx`, `src/components/kestrel/fleet-map.tsx`, `src/components/kestrel/tracker.tsx`, and `src/lib/milestone1.test.ts` (new).
- **Excluded:** Native mobile store builds and live payment gateway integration (explicit non-goals in `Milestone1.md`).

## Decisions & Findings
- `sanitizeShipmentForPublic()` strictly blanks `pin`, `recipient_phone`, `tariff_ex_vat_usd`, and `wholesale_cost_usd` for all `trackShipmentBySeal()` responses.
- 3 consecutive wrong PIN attempts at stage 4 set `pin_locked = true`, log a system audit event, block a 4th attempt even with the correct PIN, and require `dispatcherOverrideDelivery()` (admin/dispatcher only) with a mandatory `override_reason`.

## Changes Made
- `src/db/schema.ts`: added `currency`, `pickup_landmark`, `dropoff_landmark`, `recipient_signed_name`, `pin_attempts`, `pin_locked`.
- `src/lib/media-resilience.ts`: HTML5 Canvas compressor (`compressSealPhoto`), `acquireScreenWakeLock()`, and IndexedDB offline queue (`enqueueOfflineRunAction`, `flushOfflineRunQueue`).
- `src/lib/dispatch.ts`, `src/lib/staff-store.server.ts`, `src/lib/staff-api.ts`, `src/components/kestrel/{staff,fleet-map,tracker}.tsx`.
- `src/lib/milestone1.test.ts` (2 comprehensive test suites).

## Verification
- `bun run test`: 6 test files, 17 tests passed.
- `bun run build`: Vite + Nitro SSR build succeeded cleanly.
- Live dev server running at `http://localhost:8080/`.

## References
- `/home/shadowe/Projects/Kestrel Dispatch/Milestone1.md`
- `Project_Memory/KESTREL/MAIN.md`

---

**Completed By:** Antigravity
**Duration:** ~10m
