# KESTREL — Memory Index

**Last updated:** 2026-12-14
**Project repo:** `/home/shadowe/Projects/Kestrel Dispatch` (origin: `https://github.com/tinomupezeni/screenshot-to-pixel.git`)
**One-line what-it-is:** TanStack Start + Vite + React 19 + Tailwind CSS + shadcn/ui Compliance-as-a-Service (CaaS) parcel tracking and B2B courier dispatch platform for inner-city Harare, Zimbabwe.

Read this file first, every session, before touching the codebase.

## What this project is
Kestrel Dispatch is a B2B parcel tracking and courier dispatch web application for inner-city Harare (CBD, Avenues, Avondale, Belgravia, Milton Park, Newlands, Eastlea). On 2026-12-09, the earlier Next.js prototype was replaced with the Lovable-built TanStack Start codebase. On 2026-12-14, product strategy (`research.md`, `prd.md`, `roadmap.md`) was realigned from generic motorbike dispatch / P2P bidding to **Compliance-as-a-Service (CaaS)** last-mile infrastructure (ZIMRA FDMS 15.5% VAT consolidated billing, physical-digital tamper-evident custody, Legal SI 76 & MCAZ pharma packs, POTRAZ SI 155/2024 governance) with a Phase 2 **Managed Principal Reseller** marketplace.

## Current state
- **Active Codebase (verified 2026-12-14):**
  - **Framework:** TanStack Start (`@tanstack/react-start` + `@tanstack/react-router`) on Vite 8 + React 19 + Tailwind CSS v4 + shadcn/ui + Leaflet (`ClientOnly`) + OSRM routing + Bun (`bun.lock`).
  - **Routes:** `/` (`src/routes/index.tsx`), `/portal` (`src/routes/portal.tsx`), `/dispatch` (`src/routes/dispatch.tsx`), `/courier` (`src/routes/courier.tsx`), `/admin` (`src/routes/admin.tsx`), `/auth` (`src/routes/auth.tsx`).
  - **Core Kestrel modules:** `src/components/kestrel/{app-shell,journey-map,staff,tracker,admin}.tsx`, `src/lib/{dispatch,harare-zones,routing,staff-api,staff-store.server}.ts`.
  - **Persistence (Option B — standalone Postgres + Drizzle, verified 2026-12-14):** `src/db/schema.ts`, `src/db/index.ts`, `drizzle.config.ts`, `docker-compose.yml`, `.env.example`, and `db:generate`/`db:migrate`/`db:push`/`db:studio` scripts in `package.json`. Uses PostgreSQL via Drizzle when `DATABASE_URL` is set, with an in-memory dev/test fallback when unset.
  - **Phase 1A Hardening (completed 2026-12-14):** Strict constant-time `tracking_token` enforcement on public lookup; courier `pin`/`tracking_token` stripping via `sanitizeShipmentForStaff()`; immutable `shipment.events` timestamps recorded on creation & milestones and rendered in `tracker.tsx`; 7-day expiring sessions + `secure` production cookies; env-configured bootstrap admin credentials; `import.meta.env.DEV` gating on quick-fill auth buttons.
  - **Phase 1B CaaS Core (completed 2026-12-14):** Added `corporate_accounts` & `compliance_incidents` Drizzle tables + CaaS columns on `shipments`; Corporate Accounts (TIN/VAT/credit terms) & 24h Compliance Incidents tabs in `/admin`; Compliance Pack (`legal_si76` / `mcaz_pharma` / `standard`), matter codes, pickup/drop-off intact-seal photo capture, MCAZ GS1/temp logging with automatic 24h `MCAZ_GL22` excursion alerts & approved-personnel check at stage 4 in `/dispatch` & `/courier`; printable Digital Chain-of-Custody Certificate (`custody-certificate.tsx`) on `/`, `/dispatch`, and `/courier`.
  - **Phase 1C FDMS Billing, Fleet Ops & POTRAZ Governance (completed 2026-12-14):** Added `corporate_invoices` & `pii_audit_logs` Drizzle tables, `src/lib/fdms.ts` (15.5% ZIMRA VAT + 4% POTRAZ levy math, matter-code grouping, FDMS VFD JSON payload & CSV disbursement export), `/admin` FDMS Billing & POTRAZ Data tabs (with recipient PII retention redaction), lazy `ClientOnly` multi-rider Harare Fleet Map (`src/components/kestrel/fleet-map.tsx`) in `/dispatch`, and PWA manifest (`public/manifest.webmanifest`).
  - **Phase 2 Hybrid Marketplace & B2B Client Portal (completed 2026-12-14):** Added `partner_fleets` Drizzle table & hybrid fulfillment columns (`fulfillment_tier`, `partner_fleet_id`, `wholesale_cost_usd`, `batch_group_id`) on `shipments`; Managed Principal Reseller net-spread & 15.5% subcontractor input VAT credit calculator + volume rebate tiers (5% at 50+ runs, 8% at 100+ runs) in `src/lib/fdms.ts`; `/admin` Partner Fleets (Tier 4 SME) tab; `/dispatch` Hybrid Fulfillment Tier selector with live margin preview & corridor batching; and `/portal` B2B Client Self-Service Portal (`src/components/kestrel/portal.tsx`) with single/CSV bulk booking, rebate tracker, certificates, and FDMS invoice CSV downloads.
  - **Milestone1.md Operational Upgrades (completed 2026-12-14):** Strictly redacted `pin`, `recipient_phone`, `tariff_ex_vat_usd`, and `wholesale_cost_usd` on public tracking (`sanitizeShipmentForPublic`); implemented 3-strike PIN lockout (`pin_attempts`, `pin_locked`) + Dispatcher Unlock/Force-Deliver Override with mandatory `override_reason`; added client-side Canvas seal photo compression (≤150 KB, max 1024px), Screen Wake Lock (`Screen Awake`), and IndexedDB offline sync queue (`src/lib/media-resilience.ts`); added split Sender (no PIN) vs. Recipient (with PIN) WhatsApp messages, editable custom Seal IDs, Harare pickup/drop-off landmarks, `USD`/`ZWG` currency selector, `recipient_signed_name`, Fleet Map ping-staleness dots, `tel:`/Google Maps rider deep links, and post-delivery B2B WhatsApp lead CTA.
  - **Tests & Build:** `bun run test` (6 test files, 17 tests) and `bun run build` (Vite + Nitro) both pass cleanly.
  - **Remaining roadmap item:** Optional 2027 ZIMPUDO solar PUDO locker API interoperability for non-regulated returns, plus live production Postgres + ZIMRA VFD credential provisioning at Gate 0.
  - **Strategic docs:** `research.md`, `prd.md`, `roadmap.md` are aligned to the CaaS positioning and Gate 0–2 roadmap.
  - **Lovable rules (`AGENTS.md`):** Connected to Lovable; avoid rewriting published git history, do not hand-edit `supabase/migrations/`, `drizzle/`, or generated files.

## Map
- `decisions/caas-positioning-and-phase2-pivot.md` — why Kestrel rejected P2P fare bidding in favor of CaaS + Managed Principal Reseller Phase 2.
- `architecture/milestone-1-overview.md` — historical notes from the initial Next.js Milestone 1 prototype (superseded).
- `decisions/realtime-fallback-and-leaflet.md` — historical notes from the initial prototype.

## Known gaps / don't trust this for
- `architecture/milestone-1-overview.md` still reflects the superseded Next.js prototype; inspect `src/components/kestrel/` and `src/routes/` directly.
- Persistence direction (Option A: Supabase via Lovable vs. Option B: standalone Postgres/Drizzle) is awaiting user confirmation before Phase 1A starts.

## Related
- Reports:
  - `SOFTWARE-ENGINEER/reports/KESTREL-2026-12-09-milestone-1-mvp.md` (superseded)
  - `SOFTWARE-ENGINEER/reports/KESTREL-2026-12-09-indrive-redesign-google-maps-custom-backend.md` (superseded)
  - `SOFTWARE-ENGINEER/reports/KESTREL-2026-12-09-replace-nextjs-with-tanstack-start.md`
  - `SOFTWARE-ENGINEER/reports/KESTREL-2026-12-14-caas-alignment-and-gap-plan.md` (current)
