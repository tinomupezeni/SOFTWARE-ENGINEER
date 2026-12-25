# TESC Institutional Editorial UI Overhaul (Both Portals)

**Date:** 2026-12-25
**Project:** TESC
**Type:** Refactor / Design System Overhaul
**Status:** Completed (local build & tests verified; not yet deployed to staging/prod)

## Summary
Completed a full-scope **Institutional Editorial** UI/UX overhaul across both the National Superadmin portal (`frontend/`) and the Institution portal (`inst/`), guided by the `design-like-damien` and `lovable` design skills while preserving 100% of ZCHPC / ScalarEye branding (`ScalarEyeLogo`), API integrations, routing, RBAC permissions, `useTerminology` logic, `CurrentEnrollmentBanner` wiring, and existing unit tests.

## Context / Trigger
After installing and committing the `lovable` and `design-like-damien` skills in `SOFTWARE-ENGINEER` (`aff3c73`), the user requested applying them to **both** portals (`frontend/` and `inst/`), **full scope** (everything), keeping the ScalarEye brand identity, starting with an **Institutional Editorial** palette.

## Scope
**Included:**
- Unified OKLCH design token layer (`:root` + `.dark` 1:1 parity) and composite tokens in both `frontend/src/index.css` and `inst/src/index.css`.
- Google Fonts pairing (`Fraunces` display serif + `Inter Tight` body sans) in both `index.html` files and both `tailwind.config.ts` files.
- Tailwind v3 `"oklch(var(--token) / <alpha-value>)"` mapping parity across both portals; full removal of `hsl(var(--...))` references (15 → 0).
- `ThemeProvider` parity for `inst/` (`inst/src/components/theme-provider.tsx` + wired in `inst/src/App.tsx`).
- Core shadcn primitive upgrades in both portals (`card`, `button` with `editorial` variant, `badge` with semantic variants, `table`, `input`, `textarea`, `tabs`, `dialog`).
- Shared `<PageHeader />` and `<AuthShell />` components in both portals, unified `StatsCard` components (with keyboard accessibility), editorial `CurrentEnrollmentBanner` refinement, and removal of pastel rainbow striping in `inst/src/pages/auth/CustomTable.tsx`.
- Navigation shells (`AppSidebar`, `DashboardLayout`, `Header`) across both portals, converting ALL-CAPS menus and dark-on-navy contrast issues to calm warm-paper editorial rails.
- All 10 authentication screens across both portals (`Login`, `Signup`/`Register`, `ForcePasswordChange`, `ForgotPassword`, `ResetPassword`).
- Both flagship dashboards (`frontend/src/pages/Index.tsx`, `inst/src/pages/Dashboard.tsx`), `EnrollmentChart`, `InstitutionOverview`, and all 6 `inst/` data-quality alert banners.
- All 56 remaining pages and modules across both portals (9 `frontend` student/cohort pages, 23 `frontend` core/innovation/mobility/analytics/system pages & modules, 9 `inst` student/cohort pages, 15 `inst` core/operations/reporting/system pages).

**Excluded:**
- Deployment to `tesc-staging` or `tesc-prod` (local working tree only, awaiting review).
- Backend API / schema / routing / business logic changes.
- Git commits inside `/home/shadowe/Projects/TESC` (kept uncommitted alongside pre-existing `CurrentEnrollmentBanner` work).

## Method
Executed in 6 ordered phases (component-first per `design-like-damien` and `lovable`):
1. Tokens, typography (`Fraunces` + `Inter Tight`), Tailwind config parity, and `ThemeProvider` wiring.
2. Core UI primitives (`card`, `button`, `badge`, `table`, `input`, `textarea`, `tabs`, `dialog`) + shared `<PageHeader />`, `StatsCard`, `CurrentEnrollmentBanner`, and `CustomTable`.
3. Navigation shells (`AppSidebar`, `DashboardLayout`, `Header`) + `<AuthShell />` and all 10 auth pages.
4. Flagship dashboards, Recharts/Chart.js harmonization, and alert banners.
5. Four parallel page-polishing subagents covering disjoint file sets across all 56 remaining pages/modules.
6. Static token-hygiene scan, full production Vite builds, and Vitest runs across both portals.

## Decisions & Findings
- **Palette:** Warm Archival Alabaster (`oklch(0.985 0.004 85)`), Crisp Paper White cards (`oklch(0.998 0.002 85)`), Deep Archival Ink (`oklch(0.185 0.020 250)`), ScalarEye Deep Institutional Navy primary (`oklch(0.345 0.095 252)`), and restrained Sovereign Ochre/Gold accent (`oklch(0.665 0.125 75)`).
- **Dark Mode Parity:** Fixed the pre-existing `--stat-card: 0 0% 100%` bug in `frontend/src/index.css` so dark mode no longer renders blinding white stat cards, and added full light/dark theme toggle support to `inst/`.
- **Chart Palette:** Standardized Recharts and Chart.js series across both portals on `["#1B3B6F", "#2D7A84", "#B8862D", "#4E6E9A", "#3A8068", "#7D5A50"]`.
- **Tailwind v3 Compatibility:** Used `oklch(var(--token) / <alpha-value>)` in Tailwind config (since both apps run Tailwind v3.4.19 rather than v4 `@theme inline`), preserving full opacity modifier support (`bg-primary/10`, `border-border/80`, etc.).
- **Hygiene Deltas:**
  - `hsl(var(` occurrences: `15 → 0`.
  - `frontend/src/pages` hardcoded `bg-white/slate/gray/blue/indigo/purple/violet/pink | shadow-lg/xl/2xl | bg-gradient-*`: `76 → 1` (single semantic `from-primary via-primary/80 to-accent` 1px top accent bar on `Index.tsx`).
  - `inst/src/pages` hardcoded hits: `53 → 0`.

## Changes Made
In `/home/shadowe/Projects/TESC` (110 tracked files modified + 6 new files, `3,804 insertions / 3,245 deletions`):
- New shared files:
  - `frontend/src/components/common/PageHeader.tsx`
  - `frontend/src/components/layout/AuthShell.tsx`
  - `inst/src/components/common/PageHeader.tsx`
  - `inst/src/components/layout/AuthShell.tsx`
  - `inst/src/components/theme-provider.tsx`
- Updated token/config files: `frontend/index.html`, `inst/index.html`, `frontend/src/index.css`, `inst/src/index.css`, `frontend/tailwind.config.ts`, `inst/tailwind.config.ts`, `inst/src/App.tsx`.
- Updated primitives, layouts, auth pages, dashboards, alerts, and all 56 remaining pages/modules across both portals.

## Verification
- **Static check:** `grep -rn "hsl(var(" frontend/src inst/src` → `0` matches.
- **`frontend/` build & tests:** `npm run build` passed (`✓ built in 46.87s`, `dist/assets/index-BpzXa33Y.css` 92.25 kB, `dist/assets/index-CuAL8sbD.js` 1,809.34 kB); `npm test` passed **5/5 test files, 12/12 tests**.
- **`inst/` build & tests:** `npm run build` passed (`✓ built in 45.17s`, `dist/assets/index-jba4wXeM.css` 100.72 kB, `dist/assets/index-BGV1f3tz.js` 1,803.11 kB); `npm test` passed **9/9 test files, 40/40 tests**.
- *(Note: after `inst/` build completed, 10 unused Tailwind color strings inside `statusItems` in `inst/src/pages/Dashboard.tsx` were swapped to semantic tokens so `inst/src/pages` reached 0 hardcoded hits.)*

## Follow-ups / Deferred
- Visually inspect both portals in a browser at desktop and 375px mobile viewports in both light and dark modes (including print preview on Student/Report pages).
- Commit the working tree in `/home/shadowe/Projects/TESC` once reviewed, and promote via `tesc-prod` blue-green staging color (`tesc-staging.zchpc.ac.zw` / `tesc-inst-staging.zchpc.ac.zw`) after resolving the open VM/security items from `reports/TESC-2026-12-25-vm-and-deployment-health-audit.md`.
- Optional follow-up: split large 500+ line page files and audit dialog/modal sub-components for any remaining hardcoded utility colors.

## References
- Skills applied: `design-like-damien`, `lovable` (committed in `aff3c73`)
- Related audit: `reports/TESC-2026-12-25-vm-and-deployment-health-audit.md`
- Project memory: `Project_Memory/TESC/architecture/frontend-architecture.md`, `Project_Memory/TESC/MAIN.md`

---

**Completed By:** Antigravity (with 4 parallel page-polishing subagents)
**Duration:** ~15 minutes
