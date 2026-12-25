# Coordinator Cyber-Tool Severity Bar Graph

**Date:** 2026-12-25
**Project:** FRUGAL
**Type:** Feature / Data Visualization
**Status:** Completed

## Summary
Replaced the Stage 1 Coordinator's default raw terminal panel with a live, severity-ranked **stacked vertical bar graph** per cyber tool, driven strictly by real Frugal data (`incidents`, live WebSocket `tool_event` lanes, and `arsenalItems` tool mappings). Kept the real-time `stdout/stderr` log viewer one click away behind a `Severity graph` | `Raw stream` segmented toggle so operators lose no debugging capability.

## Context / Trigger
User asked to replace the Coordinator terminal view with a bar graph showing each cyber tool running and ranking bars by severity so higher-severity tools stand out immediately.

## Scope
- **Included:**
  - `BarChartIcon` added to `web/src/components/Icons.tsx`.
  - Live open-incident fetching wired into `web/src/views/CockpitView.tsx` and passed with `arsenalItems` and `selectedTarget` to `ToolCoordinator`.
  - Stacked vertical severity bar graph, severity legend/ranking weights, `All targets` | `<host>` scope filter, live status dots, click-to-drill-down incident list, and `Severity graph` | `Raw stream` toggle in `web/src/components/ToolTerminal.tsx`.
- **Excluded:**
  - No backend API changes required (existing `GET /api/scout/incidents?status=open`, `arsenalItems`, and `/api/events` WebSocket feed provide all required data).
  - No new npm chart dependencies (built cleanly with Tailwind CSS + existing tokens).

## Method
- Audited real `reports/incidents.jsonl` data (9 total, 7 open across `web-headers-tls`, `http_endpoint_enum`, `sast-rules`, `frugal-verify`, `gitleaks`, `secret-scanner`) to confirm exact `tool_id`, `severity`, `status`, and `target` fields.
- Aggregated open incidents and live tool lanes purely in `useMemo`, mapping active arsenal lanes to their underlying `tool_id`s via `arsenalItems`.
- Weighted severity ranking explicitly in UI subtitle and legend (`Critical 4× · High 3× · Medium 2× · Low 1× · Info 0.5×`) with descending sort by score, total findings, running state, and tool ID.

## Decisions & Findings
- **Default view:** `Severity graph` is now the default view inside `ToolCoordinator`; `Raw stream` shows a live line count badge and preserves the full scrolling `stdout/stderr` stream.
- **Live tool visibility:** Running cyber tools with 0 findings still appear immediately on the graph with a pulsing amber baseline bar and `live` label so active hunts show motion truthfully before findings are emitted.
- **All targets default:** Defaults to `All targets` so real findings across previously scanned web hosts and local codebases render immediately, with a one-click toggle to filter to the currently selected target.
- **Interactive drill-down:** Clicking any bar opens an inline finding list for that tool below the chart; clicking an active lane card above highlights the matching bar and filters `Raw stream` when toggled.

## Changes Made
- **Frugal commit `724dc00` on `main` (3 files changed, +616 / -72):**
  - `web/src/components/Icons.tsx`
  - `web/src/views/CockpitView.tsx`
  - `web/src/components/ToolTerminal.tsx`

## Verification
- **Lint:** `cd /home/shadowe/Projects/Frugal/web && npm run lint` → `Found 0 warnings and 0 errors.` (116 rules across 23 files).
- **Build:** `npm run build` (`tsc -b && vite build`) → succeeded in `1.13s` (`dist/assets/index-Dvjn2kR9.css` 32.33 kB, `dist/assets/index-BZxz_Bhq.js` 317.70 kB).
- **Live dev server:** `http://127.0.0.1:5173/` returned HTTP `200`; Vite HMR (`task-208`) cleanly reloaded `Icons.tsx`, `CockpitView.tsx`, and `ToolTerminal.tsx` with zero compilation errors.

## Follow-ups / Deferred
- Optional: add a toggle to include `mitigated` incidents alongside `open` findings if operators want historical tool comparisons.

## References
- Frugal commit: `724dc00`
- Prior redesign report: `SOFTWARE-ENGINEER/reports/FRUGAL-2026-12-25-design-like-damien-web-redesign.md`

---

**Completed By:** Antigravity
**Duration:** ~1 session turn
