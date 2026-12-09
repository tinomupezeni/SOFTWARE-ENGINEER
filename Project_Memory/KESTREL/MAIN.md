# KESTREL — Memory Index

**Last updated:** 2026-12-09
**Project repo:** `/home/shadowe/Projects/Kestrel Dispatch` (origin: `https://github.com/tinomupezeni/screenshot-to-pixel.git`)
**One-line what-it-is:** TanStack Start + Vite + React 19 + Tailwind CSS + shadcn/ui application for live Kestrel Dispatch parcel tracking and staff/courier dispatch in Harare.

Read this file first, every session, before touching the codebase.

## What this project is
Kestrel Dispatch is a parcel tracking and courier dispatch web application for Harare, Zimbabwe. On 2026-12-09, the earlier Next.js prototype was replaced with the Lovable-built TanStack Start codebase from `https://github.com/tinomupezeni/screenshot-to-pixel.git` (preserving `prd.md`).

## Current state
- **Active Codebase (verified 2026-12-09):**
  - **Framework:** TanStack Start (`@tanstack/react-start` + `@tanstack/react-router`) on Vite 8 + React 19 + Tailwind CSS v4 + shadcn/ui + Bun (`bun.lock`).
  - **Routes:** `/` (`src/routes/index.tsx`), `/dispatch` (`src/routes/dispatch.tsx`), `/courier` (`src/routes/courier.tsx`), `/auth` (`src/routes/auth.tsx`).
  - **Core Kestrel components:** `src/components/kestrel/{app-shell,journey-map,staff,tracker}.tsx`, `src/lib/dispatch.ts`.
  - **Tests & Build:** `bun install`, `bun run test` (Vitest — 2 test files), and `bun run build` (Vite + Nitro) all passed cleanly.
  - **Lovable rules (`AGENTS.md`):** Connected to Lovable; avoid rewriting published git history, do not hand-edit `supabase/migrations/`, `drizzle/`, or generated files.

## Map
- `architecture/milestone-1-overview.md` — historical notes from the initial Next.js Milestone 1 prototype (superseded by the TanStack Start codebase).
- `decisions/realtime-fallback-and-leaflet.md` — historical notes from the initial prototype.

## Known gaps / don't trust this for
- The `architecture/` and `decisions/` sub-files still reflect the superseded Next.js prototype; inspect `src/components/kestrel/` and `src/routes/` directly until those sub-files are rewritten for TanStack Start.

## Related
- Reports:
  - `SOFTWARE-ENGINEER/reports/KESTREL-2026-12-09-milestone-1-mvp.md` (superseded)
  - `SOFTWARE-ENGINEER/reports/KESTREL-2026-12-09-indrive-redesign-google-maps-custom-backend.md` (superseded)
  - `SOFTWARE-ENGINEER/reports/KESTREL-2026-12-09-replace-nextjs-with-tanstack-start.md` (current)
