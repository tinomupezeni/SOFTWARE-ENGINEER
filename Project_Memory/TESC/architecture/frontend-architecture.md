# TESC — Frontend Architecture

**Last updated:** 2026-12-25

## Dual SPA Topology
Two independent Vite 5 + React + TypeScript + Tailwind CSS v3.4 + shadcn/ui apps share the same Django REST API (`backend/`):
- `frontend/` — National / superadmin portal (`tesc.zchpc.ac.zw`, inactive staging color on `tesc-staging.zchpc.ac.zw`).
- `inst/` — Institution-scoped admin portal (`tesc-inst.zchpc.ac.zw`, inactive staging color on `tesc-inst-staging.zchpc.ac.zw`).

They are separate packages (not a shared monorepo workspace), so design tokens and shared UI primitives are mirrored 1:1 between both apps.

## Design System — "ScalarEye Institutional Editorial"
- **Tokens (`src/index.css` + `tailwind.config.ts` in both apps):** All colors live in OKLCH (`oklch(var(--token) / <alpha-value>)` in Tailwind v3 config) with 1:1 light (`:root`) and dark (`.dark`) parity.
  - Warm archival alabaster background, crisp paper-white cards, deep institutional navy primary (`--primary`), restrained sovereign ochre/gold accent (`--accent`), semantic `success`/`warning`/`info`/`destructive` tokens, and `chart.1..5`.
  - Chart hex palette (for Recharts/Chart.js series): `["#1B3B6F", "#2D7A84", "#B8862D", "#4E6E9A", "#3A8068", "#7D5A50"]`.
- **Typography:** Strict 2-font pairing loaded in both `index.html` files — `Fraunces` (`font-display`) for headings/KPI numerals and `Inter Tight` (`font-sans`) for body/UI/tables (`tabular-nums` on tables and figures).
- **Theme Provider:** Both apps wrap the root in `next-themes` (`ThemeProvider` in `src/components/theme-provider.tsx`, default `light`) with a header light/dark toggle.
- **Shared Editorial Components (mirrored in both apps):**
  - `components/common/PageHeader.tsx` — Standard masthead (`eyebrow`, `title`, `description`, `meta`, `actions`).
  - `components/layout/AuthShell.tsx` — Split institutional archival auth layout used across all login/signup/password-reset/force-change screens.
  - `StatsCard` (`frontend/src/components/dashboard/StatsCard.tsx`, `inst/src/components/common/StatsCard.tsx`) — Unified KPI card with keyboard-accessible `onClick`.
  - `frontend/src/components/common/CurrentEnrollmentBanner.tsx` — Active scope banner on 6 student listing pages.
- **State & Data:** TanStack Query v5 (`staleTime: 5m`, `gcTime: 10m`, `refetchOnWindowFocus: false`) + React Context (`AuthContext`).
- **Testing:** Vitest (`npm test` in each app).
