# Kestrel Dispatch: Phase 2 Compliance-Wrapped Hybrid Marketplace & B2B Portal

**Date:** 2026-12-14
**Project:** KESTREL
**Type:** Feature Delivery (Phase 2)
**Status:** Completed

## Summary
Implemented Kestrel Dispatch's Phase 2 Compliance-Wrapped Hybrid Marketplace and B2B Client Self-Service Portal (`/portal`) using the **Managed Principal Reseller** architecture (explicitly avoiding P2P fare bidding and the Sendy VAT/POTRAZ reclassification trap). Added Tier 4 Harare SME Partner Fleet onboarding, live principal margin & 15.5% subcontractor input VAT credit calculations, corridor batching, anti-disintermediation volume rebate tiers (5% / 8%), and single/CSV bulk corporate self-service booking.

## Context / Trigger
Following completion of Phase 1A–1C, the user requested Phase 2 implementation aligned with `research.md` and `prd.md`.

## Scope
- **Included:** `partner_fleets` Drizzle table + hybrid fulfillment columns on `shipments`, `computePrincipalResellerMargin()` & `computeVolumeRebateTier()` in `src/lib/fdms.ts`, Admin Partner Fleets tab, Dispatcher Hybrid Fulfillment Tier selector with live margin preview & corridor batching, B2B Client Self-Service Portal (`/portal`) with CSV bulk booking & invoice downloads, and Vitest coverage (`src/lib/marketplace.test.ts`).
- **Excluded:** P2P fare bidding (intentionally rejected per `decisions/caas-positioning-and-phase2-pivot.md`) and 2027 ZIMPUDO PUDO locker API integration (deferred until lockers launch).

## Method
Extended the standalone Drizzle schema and domain types first, implemented server repository functions and TanStack Start server functions, upgraded Admin and Dispatch UIs, created the `/portal` route and `CorporatePortal` component, and verified with Vitest + full Vite/Nitro SSR build.

## Decisions & Findings
- Legal SI 76 and MCAZ Pharma runs booked via `/portal` automatically route to the **Kestrel Flagship Fleet**, while `standard` B2B runs route to vetted **Tier 4 Partner SMEs** under Managed Principal Reseller terms.
- Consolidated monthly invoices automatically apply volume rebates (5% at 50+ runs, 8% at 100+ runs) before 15.5% ZIMRA VAT calculation, creating structural economic lock-in against off-platform disintermediation.

## Changes Made
- `src/db/schema.ts`, `src/lib/dispatch.ts`, `src/lib/fdms.ts`
- `src/lib/staff-store.server.ts`, `src/lib/staff-api.ts`
- `src/components/kestrel/admin.tsx`, `src/components/kestrel/staff.tsx`, `src/components/kestrel/app-shell.tsx`
- `src/components/kestrel/portal.tsx` (new), `src/routes/portal.tsx` (new)
- `src/lib/marketplace.test.ts` (new), `roadmap.md`

## Verification
- `bun run test`: 5 test files, 15 tests passed.
- `bun run build`: Vite + Nitro SSR production build succeeded cleanly (auto-generating `/portal` in `src/routeTree.gen.ts`).
- Live dev server running at `http://localhost:8080/` with `/portal` accessible from the top navigation bar.

## Follow-ups / Deferred
- Gate 0 production setup: provision live PostgreSQL (`docker compose up -d && bun run db:push`), set `DATABASE_URL` and `KESTREL_ADMIN_PASSWORD`, and connect live ZIMRA VFD credentials.

## References
- `decisions/caas-positioning-and-phase2-pivot.md`
- `reports/KESTREL-2026-12-14-phase-1c-fdms-fleet-potraz.md`
- `Project_Memory/KESTREL/MAIN.md`

---

**Completed By:** Antigravity
**Duration:** ~10m
