# Kestrel Dispatch: Phase 1B Compliance-as-a-Service (CaaS) Core Delivery

**Date:** 2026-12-14
**Project:** KESTREL
**Type:** Feature Delivery (Phase 1B)
**Status:** Completed

## Summary
Delivered Kestrel Dispatch's Phase 1B Compliance-as-a-Service (CaaS) differentiators on top of the standalone PostgreSQL + Drizzle backend: Corporate Accounts (ZIMRA TIN/VAT) with matter-code tagging, Legal (SI 76) & Healthcare/Pharma (MCAZ GL-06/08/22) vertical compliance packs, pickup/drop-off intact-seal photo capture, automated 24-hour cold-chain excursion escalation, and a printable Digital Chain-of-Custody Certificate.

## Context / Trigger
Per `research.md` and `implementation_plan.md`, live GPS + 4-digit PINs are already commoditized in Harare (POST Bike, DhudhuGo, ZimQuote, LyniaGo). Phase 1B implements the core compliance capabilities required to win anchor Harare law firms and independent pharmacies/diagnostic labs.

## Scope
- **Included:** Drizzle schema & repository extensions (`corporate_accounts`, `compliance_incidents`, CaaS shipment columns), server functions (`src/lib/staff-api.ts`), Admin Console tabs (Corporate Clients & 24h Compliance Incidents), Dispatcher CaaS creation form, Courier seal-photo + MCAZ GS1/temperature + approved-personnel handover & incident reporting, Public Tracker compliance badges + printable Digital Chain-of-Custody Certificate, and automated Vitest coverage.
- **Excluded:** Phase 1C consolidated monthly FDMS invoicing, multi-rider fleet map, and POTRAZ PII redaction (scheduled next).

## Method
Extended the standalone Drizzle schema (`src/db/schema.ts`) and standalone `Shipment` domain types (`src/lib/dispatch.ts`) first, wired dual Postgres/in-memory persistence in `src/lib/staff-store.server.ts`, exposed typed server functions in `src/lib/staff-api.ts`, upgraded all four UI surfaces (`admin.tsx`, `staff.tsx`, `tracker.tsx`, `custody-certificate.tsx`), and verified with unit tests and a full production build.

## Decisions & Findings
- Enforced MCAZ GL-08 `approved_personnel_name` validation server-side at stage 4 for `mcaz_pharma` runs so the courier UI cannot bypass it.
- Automated `MCAZ_GL22` 24-hour incident creation whenever `pickup_temp_c` or `dropoff_temp_c` breaches the shipment's `temp_target_range` (`2-8C` or `15-25C`).
- Capped inline seal photo data URLs at ~2.5MB server-side as a safe interim measure before dedicated object storage.

## Changes Made
- `src/db/schema.ts`, `src/lib/dispatch.ts`
- `src/lib/staff-store.server.ts`, `src/lib/staff-api.ts`
- `src/components/kestrel/custody-certificate.tsx` (new)
- `src/components/kestrel/tracker.tsx`, `src/components/kestrel/staff.tsx`, `src/components/kestrel/admin.tsx`
- `src/lib/staff-store.test.ts`, `roadmap.md`

## Verification
- `bun run test`: 3 test files, 10 tests passed (including Corporate Accounts, MCAZ cold-chain excursion auto-incident, approved-personnel enforcement, and POTRAZ DP3 incident workflow).
- `bun run build`: Vite + Nitro SSR production build succeeded.
- Local dev server running live at `http://localhost:8080/`.

## Follow-ups / Deferred
- Phase 1C: Consolidated monthly FDMS corporate invoicing (15.5% VAT + 4% POTRAZ levy), live multi-rider Harare fleet map, POTRAZ SI 155/2024 PII retention/audit log, and rider PWA.

## References
- `reports/KESTREL-2026-12-14-caas-alignment-and-gap-plan.md`
- `Backend_and_API/KESTREL-2026-12-14-custody-token-pin-and-events-hardening.md`
- `Project_Memory/KESTREL/MAIN.md`

---

**Completed By:** Antigravity
**Duration:** ~10m
