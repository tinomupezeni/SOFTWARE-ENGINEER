# Kestrel Dispatch — inDrive Redesign, Google Maps & Custom Backend

**Date:** 2026-12-09
**Project:** Kestrel Dispatch (`KESTREL`)
**Type:** Architecture & Design Pivot
**Status:** Completed

## Summary
Adopted the inDrive visual design language (Electric Lime `#C1F11D`, Charcoal `#1B1B1B`, full-bleed map-first floating sheets), switched live mapping to Google Maps with heading-rotated top-down car/bike icons and smooth RAF movement interpolation, and removed Supabase completely in favor of a custom Next.js REST + Server-Sent Events (SSE) backend with file-backed persistence and a vendor-neutral PostgreSQL schema.

## Context / Trigger
User requested three product/architecture pivots immediately following Milestone 1:
1. Adopt inDrive's visual design system.
2. Use Google Maps showing the actual road map with a moving car/bike icon just like inDrive.
3. Remove Supabase and own a custom backend instead.

## Scope
- **Included:**
  - Uninstalled `@supabase/supabase-js` and removed `supabase/` and `src/lib/supabase.ts`.
  - Built custom REST + SSE backend (`src/lib/server/db.ts` + 8 API routes under `src/app/api/**`) and standalone `db/schema.sql`.
  - Built dual-mode Google Maps component (`src/components/LiveMapClient.tsx`) supporting official Google Maps JS SDK (`NEXT_PUBLIC_GOOGLE_MAPS_API_KEY`) and zero-key Google Maps road tiles (`mt*.google.com/vt/lyrs=m`) with RAF-interpolated smooth gliding and heading-rotated top-down car/motorbike SVGs.
  - Redesigned `TrackingView`, `DispatchPage`, `RiderPage`, `AppHeader`, `Badges`, and PWA manifest/icons in the inDrive design language.
- **Excluded:** PostgreSQL driver wiring and role-based auth (scheduled for Milestone 2).

## Method
Removed Supabase first, implemented the custom repository + EventEmitter pub/sub and all REST + SSE endpoints, refactored `KestrelProvider` to consume `/api/state` and `EventSource('/api/realtime')`, upgraded `LiveMapClient` to Google Maps + rotated vehicle SVGs, redesigned all views, and verified with `tsc`, `eslint`, `next build`, and live curl tests against the production server.

## Decisions & Findings
- **Next.js 16.5 Cache Components & Route Handlers:** `export const dynamic = "force-dynamic"` is disallowed under `cacheComponents`. Instead, dynamic GET route handlers (`/api/state`, `/api/health`, `/api/shipments`) call `await connection()` from `next/server` so they are never statically prerendered.
- **Smooth Vehicle Movement:** Added `heading` to `Courier`, `computeBearingDegrees` in `src/lib/osrm.ts`, and `requestAnimationFrame` interpolation in `LiveMapClient.tsx` so the car/bike glides smoothly along Harare streets and turns naturally at corners.

## Changes Made
- Removed: `@supabase/supabase-js`, `supabase/`, `src/lib/supabase.ts`
- Added: `db/schema.sql`, `src/lib/server/db.ts`, `src/app/api/{health,state,realtime,shipments,shipments/[seal],shipments/[seal]/status,couriers/[id]/location,demo/reset}/route.ts`, `@types/google.maps`
- Updated: `src/lib/store.tsx`, `src/lib/osrm.ts`, `src/lib/seed-data.ts`, `src/types/kestrel.ts`, `src/components/LiveMapClient.tsx`, `src/components/LiveMap.tsx`, `src/components/AppHeader.tsx`, `src/components/Badges.tsx`, `src/components/TrackingView.tsx`, `src/app/dispatch/page.tsx`, `src/app/rider/page.tsx`, `src/app/globals.css`, `src/app/layout.tsx`, `public/manifest.json`, `public/icon.svg`, `.env.example`, `.gitignore`

## Verification
- `npx tsc --noEmit`: 0 errors.
- `npm run lint`: 0 errors, 0 warnings.
- `npm run build`: 0 errors, 0 warnings; all API routes marked `ƒ (Dynamic)`.
- Production smoke test (`PORT=3099 npm run start`): All UI routes, `/api/health`, `/api/state`, `/api/shipments/KD-84920` returned HTTP 200; `/api/realtime` streamed `event: snapshot`; `POST /api/couriers/.../location` updated courier coordinates & heading cleanly.

## Follow-ups / Deferred
- Add `NEXT_PUBLIC_GOOGLE_MAPS_API_KEY` in `.env.local` when ready to switch from Google road tiles to the full Google Maps JS SDK.
- Swap `src/lib/server/db.ts` to PostgreSQL (`db/schema.sql`) when deploying to production.

## References
- `Project_Memory/KESTREL/MAIN.md`
- `reports/KESTREL-2026-12-09-milestone-1-mvp.md`

---

**Completed By:** Antigravity
**Duration:** ~12m
