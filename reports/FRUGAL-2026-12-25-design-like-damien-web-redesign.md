# Frugal Web UI Redesign (`design-like-damien` Skill & System)

**Date:** 2026-12-25
**Project:** FRUGAL
**Type:** Redesign / UI System
**Status:** Completed

## Summary
Installed the `design-like-damien` skill globally at `/home/shadowe/.agents/skills/design-like-damien/SKILL.md` and executed a complete component-first redesign of the Frugal Scout & Forge web UI (`web/`) following Damien Ghader / Creme Digital standards (neutral near-black surfaces, max 2 typefaces, tight negative heading tracking, single restrained brand accent, fixed 244px SaaS sidebar with responsive mobile drawer, and consistent `rounded-2xl`/`rounded-xl` surface hierarchy). All existing API contracts, live WebSocket streaming, multi-target hunting, and fail-closed controls were preserved untouched.

## Context / Trigger
User requested inspecting `/home/shadowe/Projects/SOFTWARE-ENGINEER/References/skills/skills/design-like-damien.skill.md`, installing it globally, and applying it to redesign the Frugal web application.

## Scope
- **Included:**
  - Global installation of `design-like-damien` (`~/.agents/skills/design-like-damien/SKILL.md`).
  - Token and typography overhaul (`web/index.html`, `web/src/index.css`).
  - Reusable UI library (`web/src/components/Icons.tsx`, `web/src/components/ui.tsx`, `web/src/components/SweepIndicator.tsx`).
  - Dashboard shell (`web/src/App.tsx`, `web/src/components/RunBar.tsx`) and all Scout & Forge views/components.
- **Excluded:**
  - Backend API endpoints, CLI commands, and `web/src/lib/` data layer (zero behavioral or contract changes needed).
  - Untracked runtime `orchestrator/probe_state_*.json` files from concurrent live hunts (left untouched outside the commit).

## Method
Component-first refactor: define design tokens and typography first, build the thin-stroke icon set and core UI atoms (`PageHeader`, `MetricCard`, `Panel`, `Button`, `StatusPill`, `TextInput`, `SelectInput`, `KeyValue`, `SeverityBar`, `EmptyState`), upgrade the persistent shell (`App.tsx` + `RunBar.tsx`), and compose all Scout and Forge views from those atoms while verifying React Compiler `oxlint` rules and live Vite HMR after edits.

## Decisions & Findings
- **Typography:** Reduced from 3 fonts (`Space Grotesk`, `IBM Plex Sans`, `IBM Plex Mono`) to **2 typefaces** (`Geist` + `Geist Mono`) via Google Fonts with tight negative heading tracking (`-0.025em` to `-0.03em`) and `tabular-nums` for metrics and timestamps.
- **Palette:** Replaced blue-slate console tokens (`#0a0d12` / `#121720`) with pure neutral near-black surfaces (`#09090b` bg, `#111113` surface, `#18181b` raised, `#202024` hover, `rgba(255,255,255,0.08)` borders), preserving Frugal's single amber accent (`#e8a33d`) sparingly for active states and hero CTAs, with restrained emerald/red semantic status tones.
- **Layout:** Moved from stacked horizontal headers/tabs to a fixed `244px` left sidebar (with Scout/Forge segmented switcher, Setup vs. numbered `01–04` Pipeline groups, live stream status footer, and collapsible mobile drawer) paired with a sticky translucent `RunBar` header.
- **Mobile safety:** Added a compact mobile header in Forge mode as well as Scout mode so users can always open the navigation drawer on viewports below `lg`. Replaced the fixed `grid-cols-[1fr_280px]` in `EvidenceView` with `grid-cols-1 lg:grid-cols-[1fr_320px]`.
- **Preserved invariants:** Kept the early `return` on `ev.type === "tool_event"` in `App.tsx` (prevents WebSocket refetch storm) and the `setTimeout(..., 0)` timer initialization pattern in `RunBar.tsx`, `ToolTerminal.tsx`, `CockpitView.tsx`, and `EvidenceView.tsx` (keeps React Compiler `oxlint` clean). No fabricated metrics or decorative placeholders were introduced.

## Changes Made
- **Global skill:** `/home/shadowe/.agents/skills/design-like-damien/SKILL.md` (15 KB, valid YAML frontmatter).
- **Frugal commit `1b1d70c` on `main` (20 files changed, +1778 / -911):**
  - `web/index.html`, `web/src/index.css`
  - `web/src/components/Icons.tsx` (new)
  - `web/src/components/ui.tsx`, `web/src/components/SweepIndicator.tsx`, `web/src/components/RunBar.tsx`, `web/src/components/ToolTerminal.tsx`, `web/src/components/EvidenceGraph.tsx`, `web/src/components/CandidateDrawer.tsx`, `web/src/components/DiffView.tsx`, `web/src/components/IemScorecard.tsx`
  - `web/src/App.tsx`
  - `web/src/views/CockpitView.tsx`, `web/src/views/ScopeView.tsx`, `web/src/views/ToolsView.tsx`, `web/src/views/EvidenceView.tsx`, `web/src/views/HypothesesView.tsx`, `web/src/views/IncidentsView.tsx`, `web/src/views/forge/UpgradesView.tsx`, `web/src/views/forge/DeploymentsView.tsx`

## Verification
- **Skill install check:** `ls -lh` and `head -n 15` confirmed `/home/shadowe/.agents/skills/design-like-damien/SKILL.md` exists (15 KB) with valid `name: design-like-damien` frontmatter.
- **Lint:** `cd /home/shadowe/Projects/Frugal/web && npm run lint` → `Found 0 warnings and 0 errors.` (116 rules across 23 files).
- **Build:** `npm run build` (`tsc -b && vite build`) → succeeded in `758ms` (`dist/assets/index-DJz0BSi0.css` 29.70 kB, `dist/assets/index-Dp169rWS.js` 306.52 kB).
- **Live dev server:** `http://127.0.0.1:5173/` returned HTTP `200`; Vite HMR log (`task-208`) confirmed every updated module reloaded cleanly with zero compilation errors.

## Follow-ups / Deferred
- Consider gitignoring `orchestrator/probe_state_*.json` runtime state files created by concurrent multi-target hunts.
- Optional visual screenshot pass with Playwright/browser if further spacing/contrast tuning is desired on real target data.

## References
- Source skill: `/home/shadowe/Projects/SOFTWARE-ENGINEER/References/skills/skills/design-like-damien.skill.md`
- Frugal commit: `1b1d70c`
- Related reports: `SOFTWARE-ENGINEER/reports/FRUGAL-2026-12-25-local-codebase-and-github-repo-scope.md`

---

**Completed By:** Antigravity
**Duration:** ~1 session turn
