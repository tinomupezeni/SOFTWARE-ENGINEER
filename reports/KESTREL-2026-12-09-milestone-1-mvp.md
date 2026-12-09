# Kestrel Dispatch — Milestone 1 MVP Implementation

**Date:** 2026-12-09
**Project:** Kestrel Dispatch (`KESTREL`)
**Type:** Architecture & Milestone Delivery
**Status:** Completed

## Summary
Built Milestone 1 of Kestrel Dispatch, a mobile-first Next.js (App Router, TypeScript) + Tailwind CSS Progressive Web App for live parcel tracking and courier dispatch in inner-city Harare, Zimbabwe. Delivered the Supabase PostgreSQL schema & seed migration, OSRM street-snapped routing with live ETA, Leaflet CartoDB Positron live maps, a dual-mode Supabase Realtime / `BroadcastChannel` store, and all three operational views (Client Public Tracker, Dispatcher Console, and Rider Mobile Console).

## Context / Trigger
User requested Milestone 1 implementation per `/home/shadowe/Projects/Kestrel Dispatch/prd.md`: a crisp, high-accountability B2B logistics tracker ("quietly thorough") that works immediately out of the box with pre-seeded inner-city Harare demo shipments (`KD-84920`, `KD-84921`) and is cleanly structured for Milestone 2 (open courier marketplace bidding).

## Scope
- **Included:**
  - Next.js 16.5.1 + Tailwind CSS v4 PWA setup (`public/manifest.json`, `public/icon.svg`, `public/sw.js`, Google Fonts: `Space Grotesk`, `Inter`, `IBM Plex Mono`, brand color system).
  - Supabase SQL migration (`supabase/migrations/20261209000001_kestrel_milestone_1.sql`) for `couriers`, `shipments`, `shipment_events` + Realtime publication + Harare seed data.
  - TypeScript domain types (`src/types/kestrel.ts`, including Milestone 2 `MarketplaceBid` extension point).
  - Harare commercial hub catalog (`src/lib/harare-hubs.ts`) and OSRM street-snapped routing + polyline resampling (`src/lib/osrm.ts`).
  - Unified Realtime store (`src/lib/store.tsx`) with Supabase Realtime and local `BroadcastChannel` fallback.
  - Client Public Tracking View (`/` & `/track` with `?seal=KD-XXXXX`), Dispatcher Console (`/dispatch`), and Rider Mobile Console (`/rider`).
- **Excluded (Milestone 2):** Business client accounts, saved addresses, PDF proof-of-delivery exports, open marketplace bidding UI, and Supabase Auth-gated RLS policies.

## Method
Scaffolded Next.js App Router with TypeScript and Tailwind CSS, designed the database schema and types first, built the OSRM + dual-mode realtime store, implemented a direct Leaflet imperative map component (`ssr: false`), and built each console view against the shared store. Verified with `npx tsc --noEmit`, `npm run lint`, `npm run build`, and live production server HTTP checks.

## Decisions & Findings
- **React 19 strict lint (`react-hooks/set-state-in-effect`):** Refactored effect-driven route and URL draft state into derived state + async hydration so ESLint passes with 0 errors and 0 warnings.
- **Next.js 16.5 prerender random guard:** Moved initial `Math.random()` seal/PIN generation in `/dispatch` into a client-mount effect so static prerendering succeeds cleanly.
- **Leaflet vs. `react-leaflet`:** Used `leaflet` directly inside a dynamically imported client component for zero React 19 peer conflicts and smooth courier marker updates.

## Changes Made
- `public/manifest.json`, `public/icon.svg`, `public/sw.js`, `.env.example`
- `supabase/migrations/20261209000001_kestrel_milestone_1.sql`
- `src/types/kestrel.ts`, `src/lib/harare-hubs.ts`, `src/lib/osrm.ts`, `src/lib/seed-data.ts`, `src/lib/supabase.ts`, `src/lib/store.tsx`
- `src/components/LiveMapClient.tsx`, `src/components/LiveMap.tsx`, `src/components/AppHeader.tsx`, `src/components/Badges.tsx`, `src/components/TrackingView.tsx`
- `src/app/layout.tsx`, `src/app/globals.css`, `src/app/page.tsx`, `src/app/track/page.tsx`, `src/app/dispatch/page.tsx`, `src/app/rider/page.tsx`

## Verification
- `npx tsc --noEmit`: Passed (0 errors).
- `npm run lint`: Passed (0 errors, 0 warnings).
- `npm run build`: Passed cleanly (Next.js 16.5.1 Turbopack, all 5 routes prerendered).
- Production server smoke test (`PORT=3099 npm run start`): `/`, `/track`, `/dispatch`, `/rider`, `/?seal=KD-84920`, and `/manifest.json` all returned HTTP 200.

## Follow-ups / Deferred
- Provision Supabase project, run `supabase/migrations/20261209000001_kestrel_milestone_1.sql`, and populate `.env.local` from `.env.example`.
- Tighten Supabase RLS write policies with Supabase Auth roles in Milestone 2.
- Implement Milestone 2 marketplace bidding (`bids` table), courier vetting, and business client portal.

## References
- `/home/shadowe/Projects/Kestrel Dispatch/prd.md`
- `Project_Memory/KESTREL/MAIN.md`

---

**Completed By:** Antigravity
**Duration:** ~15m
