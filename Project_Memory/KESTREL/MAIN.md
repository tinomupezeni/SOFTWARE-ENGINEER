# KESTREL — Memory Index

**Last updated:** 2026-12-09
**Project repo:** `/home/shadowe/Projects/Kestrel Dispatch`
**One-line what-it-is:** Mobile-first Next.js PWA for live tamper-sealed parcel tracking, chain-of-custody handover verification, and inner-city Harare courier dispatch.

Read this file first, every session, before touching the codebase.

## What this project is
Kestrel Dispatch is a high-accountability B2B courier dispatch and live parcel tracking platform built for inner-city Harare, Zimbabwe (CBD, Avenues, Avondale, Belgravia, Milton Park, Newlands, Eastlea). Milestone 1 delivers the Fleet Tracker MVP (public seal tracking with live map + ETA + 4-digit handover PIN, Dispatcher Console with WhatsApp share, and Rider Mobile Console with GPS broadcasting and Harare route simulation). Milestone 2 will expand into an open two-sided courier marketplace with bidding and business client accounts.

## Current state
- **Milestone 1 (Complete, verified 2026-12-09):**
  - Next.js 16.5.1 (App Router, TypeScript) + Tailwind CSS v4 PWA scaffolded and building cleanly (`npm run lint`, `npx tsc --noEmit`, `npm run build`, and production HTTP 200 smoke checks across all routes).
  - Supabase SQL migration (`supabase/migrations/20261209000001_kestrel_milestone_1.sql`) created for `couriers`, `shipments`, `shipment_events` with RLS policies, Realtime publication, and Harare seed data (`KD-84920`, `KD-84921`).
  - Dual-mode realtime store (`src/lib/store.tsx`) supports Supabase Realtime when env vars are present and falls back automatically to `localStorage` + `BroadcastChannel` cross-tab realtime sync when unconfigured.
  - All 3 Milestone 1 consoles live: Client Public Tracking (`/` & `/track` with `?seal=KD-XXXXX`), Dispatcher Console (`/dispatch`), and Rider Mobile Console (`/rider`).
- **Milestone 2 (Pending):** Business client accounts, saved Harare addresses, PDF proof-of-delivery logs, and open marketplace bidding (`bids` table + courier verification onboarding).

## Map
- `architecture/milestone-1-overview.md` — routes, data model, map/routing flow, and realtime state boundaries.
- `decisions/realtime-fallback-and-leaflet.md` — why direct Leaflet (vs. `react-leaflet`), OSRM with fallback, and `BroadcastChannel` demo realtime sync were chosen.

## Known gaps / don't trust this for
- Milestone 1 RLS policies in the SQL migration allow public/operational writes without Supabase Auth so the MVP can be exercised immediately; Milestone 2 MUST tighten RLS policies around authenticated roles (`dispatcher`, `courier`, `client_sender`).
- Not yet deployed to a live host or connected to a provisioned Supabase project (runs in Demo Live mode out of the box).

## Related
- Bug/issue log entries: `SOFTWARE-ENGINEER` technical-area folders, filename prefix `KESTREL-`.
- Reports: `SOFTWARE-ENGINEER/reports/KESTREL-2026-12-09-milestone-1-mvp.md`.
