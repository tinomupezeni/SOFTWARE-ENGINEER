# Kestrel Dispatch: Phase 1C ZIMRA FDMS Billing, Fleet Map & POTRAZ Governance Delivery

**Date:** 2026-12-14
**Project:** KESTREL
**Type:** Feature Delivery (Phase 1C)
**Status:** Completed

## Summary
Completed Phase 1C of Kestrel Dispatch, closing the final Phase 1 Gate 0/1 engineering gaps: ZIMRA FDMS consolidated monthly corporate billing (15.5% VAT + 4% POTRAZ levy + matter-code disbursement breakdown + CSV/VFD JSON export), a live multi-rider Harare Fleet Map in `/dispatch`, POTRAZ SI 155/2024 PII audit logging & retention redaction in `/admin`, and Rider PWA manifest installability.

## Context / Trigger
Following Phase 1A (hardening + standalone Postgres/Drizzle) and Phase 1B (CaaS Core), Phase 1C implements the primary commercial wedge from `research.md` (consolidated monthly FDMS billing unlocking 15.5% TaRMS input VAT recovery) alongside dispatcher fleet visibility and POTRAZ data-protection inspection readiness.

## Scope
- **Included:** `corporate_invoices` and `pii_audit_logs` Drizzle tables, `src/lib/fdms.ts` tax/levy/grouping/export engine, Admin Console FDMS Billing & POTRAZ Data tabs, lazy `ClientOnly` `FleetMap` (`src/components/kestrel/fleet-map.tsx`) in `/dispatch`, `public/manifest.webmanifest` + `__root.tsx` PWA metadata, and Vitest coverage (`src/lib/fdms.test.ts`).
- **Excluded:** Live ZIMRA VFD hardware/API credentials (adapter is sandbox-ready pending Gate 0 ZIMRA registration) and Phase 2 Hybrid Marketplace (gated on Gate 1 operational density).

## Method
Built pure, deterministic billing & tax calculation helpers (`src/lib/fdms.ts`), extended Drizzle schema & dual Postgres/in-memory store (`src/lib/staff-store.server.ts`), exposed admin-gated server functions (`src/lib/staff-api.ts`), built the lazy Leaflet `FleetMap` and Admin UI tabs, and verified via Vitest + production Vite/Nitro build.

## Decisions & Findings
- Kept `FleetMap` strictly behind `lazy()` + `ClientOnly` to honor the SSR Leaflet boundary in `AGENTS.md`.
- Logged every invoice generation, FDMS fiscalisation, and PII redaction sweep into `pii_audit_logs` automatically so POTRAZ SI 155/2024 audit trails are never opt-in.
- Recipient PII redaction replaces `recipient_name` with `[REDACTED]` and clears `recipient_phone` on completed non-demo shipments while preserving anonymized seal numbers, matter codes, and fiscal invoice totals.

## Changes Made
- `src/lib/fdms.ts` (new), `src/lib/fdms.test.ts` (new)
- `src/components/kestrel/fleet-map.tsx` (new)
- `public/manifest.webmanifest` (new)
- `src/db/schema.ts`, `src/lib/staff-store.server.ts`, `src/lib/staff-api.ts`
- `src/components/kestrel/admin.tsx`, `src/components/kestrel/staff.tsx`, `src/routes/__root.tsx`, `roadmap.md`

## Verification
- `bun run test`: 4 test files, 12 tests passed.
- `bun run build`: Vite + Nitro SSR production build succeeded cleanly.
- Live dev server verified running at `http://localhost:8080/`.

## Follow-ups / Deferred
- Phase 2 (Gate 2): B2B Client Self-Service Portal (`/portal`), Managed Principal Reseller Tier 4 VAT-registered SME fleet onboarding, multi-stop corridor batching, and volume rebates.

## References
- `reports/KESTREL-2026-12-14-caas-alignment-and-gap-plan.md`
- `reports/KESTREL-2026-12-14-phase-1b-caas-core.md`
- `Project_Memory/KESTREL/MAIN.md`

---

**Completed By:** Antigravity
**Duration:** ~10m
