# KESTREL — Memory Index

**Last updated:** 2026-12-09
**Project repo:** `/home/shadowe/Projects/Kestrel Dispatch`
**One-line what-it-is:** Mobile-first Next.js PWA with an inDrive-inspired live Google Maps UI, heading-rotated vehicle tracking, and a custom REST + Server-Sent Events (SSE) backend for inner-city Harare parcel dispatch.

Read this file first, every session, before touching the codebase.

## What this project is
Kestrel Dispatch is a B2B courier dispatch and live parcel tracking PWA for inner-city Harare, Zimbabwe (CBD, Avenues, Avondale, Belgravia, Milton Park, Newlands, Eastlea). It adopts the **inDrive** visual language (Electric Lime `#C1F11D` primary CTAs, deep Charcoal `#1B1B1B` accents, full-bleed Google Maps with floating bottom/side sheets, and heading-rotated top-down car/bike icons) backed by a self-owned Next.js REST + SSE backend (no Supabase dependency).

## Current state
- **Milestone 1 (Complete & Pivoted, verified 2026-12-09):**
  - **Design:** Full inDrive visual redesign (`#C1F11D` electric lime, `#1B1B1B` charcoal, `#F4F5F7` canvas, floating rounded-3xl sheets over full-bleed maps, classic `A` → `B` route cards).
  - **Maps:** Google Maps (`NEXT_PUBLIC_GOOGLE_MAPS_API_KEY` loads official Google Maps JS SDK; without a key, renders actual Google Maps road tiles immediately with RAF-interpolated smooth vehicle gliding and heading-rotated top-down Car/Bike SVGs).
  - **Custom Backend (Supabase removed):** Next.js App Router REST + SSE API (`/api/health`, `/api/state`, `/api/realtime`, `/api/shipments`, `/api/shipments/[seal]`, `/api/shipments/[seal]/status`, `/api/couriers/[id]/location`, `/api/demo/reset`) backed by `.kestrel-data/store.json` + in-memory pub/sub (`src/lib/server/db.ts`), with a standalone PostgreSQL schema ready in `db/schema.sql`.
  - **Verified:** `npx tsc --noEmit`, `npm run lint`, `npm run build` (0 warnings/errors), plus live HTTP 200, SSE stream, and GPS update smoke tests.
- **Milestone 2 (Pending):** PostgreSQL repository adapter swap, authentication, business client accounts, PDF proof-of-delivery logs, and open marketplace bidding.

## Map
- `architecture/milestone-1-overview.md` — routes, custom REST + SSE backend, Google Maps vehicle tracking.
- `decisions/realtime-fallback-and-leaflet.md` — architectural decisions (removing Supabase for custom backend, Google Maps dual-mode SDK/tiles, inDrive UI system).

## Known gaps / don't trust this for
- Current backend persistence uses `.kestrel-data/store.json` (ideal for local dev / single-node VPS); for multi-replica production deployments, swap `src/lib/server/db.ts` to PostgreSQL using `db/schema.sql` + Redis pub/sub for SSE fan-out.
- Milestone 1 API routes are unauthenticated; Milestone 2 will add role-based auth for dispatchers and drivers.

## Related
- Bug/issue log entries: `SOFTWARE-ENGINEER` technical-area folders, filename prefix `KESTREL-`.
- Reports:
  - `SOFTWARE-ENGINEER/reports/KESTREL-2026-12-09-milestone-1-mvp.md`
  - `SOFTWARE-ENGINEER/reports/KESTREL-2026-12-09-indrive-redesign-google-maps-custom-backend.md`
