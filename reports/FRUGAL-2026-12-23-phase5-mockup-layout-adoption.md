# Phase 5: full Coordinator layout rebuild to match the approved mockup

**Date:** 2026-12-23
**Project:** Frugal
**Type:** Feature build / visual design pass (supersedes the scope of the
prior, smaller report on this same request)
**Status:** Completed

## Context / Trigger
After the smaller elapsed-timer/tab-badge addition
(`FRUGAL-2026-12-23-phase5-runbar-elapsed-and-tab-badges.md`), the user
clarified: "u didnt update much on interface lets make it exactly as the
image, thats the layout i want and design" — i.e. the mockup's visual
structure itself (not just two isolated data points) is the approved
design direction for the Scout Coordinator screen.

## Scope
Rebuilt, matching the mockup's layout and chrome:
- **Pipeline stepper** (`App.tsx` nav): chevron-linked stages (`›`
  separators) instead of underlined tabs, a left accent bar + live dot
  on the active stage, count badges per stage. "Scope & target" kept as
  a separate small tab to its left, consistent with the earlier Phase 5
  step 1 decision that it's config, not a pipeline stage.
- **Run Bar**: target now has a copy-to-clipboard control; the scope
  badge gets a lock icon; the circuit breaker reads as
  "circuit breaker: nominal/tripped" text (matching the mockup's
  phrasing) instead of a plain pill; added a Kill switch button.
- **Tool Lanes → tool cards** (`ToolTerminal.tsx`): each active/finished
  tool in the pass now renders as its own card with a status badge,
  live duration (ticking for the running tool), a real facts-emitted
  count (from `fact_discovered` telemetry, keyed by `tool_id` — this
  reused the exact data Phase 5 step 3 already produced), and an
  indeterminate animated progress bar while running.
- **Live Terminal**: added the mockup's "stdout/stderr — tool @ target"
  subheader and a live line-count readout; log lines are colorized by
  outcome (✓ teal, ✖ red, ⏱/📦 amber) using the symbols already present
  in the existing log text, rather than inventing a log-level field.

## Decisions & Findings
- **Kill switch is a real, present button, not omitted** — but it is
  disabled with a tooltip ("Pass cancellation isn't wired yet —
  `probe once` runs to completion"), rather than either silently doing
  nothing or pretending to cancel a pass. This keeps the mockup's exact
  visual element while staying honest about what the backend can
  actually do; `cli_bridge.run_cli`'s blocking `subprocess.run` still
  isn't cancellable.
- **Still excluded, deliberately:** CPU%, network rps, and Docker
  container ID per tool card, and a numeric completion percentage —
  none of these are tracked by the prober/sandbox today. The progress
  bar is rendered as an indeterminate animated fill (shows "this tool is
  running," not a fake percent), which gets the mockup's visual beat
  (a bar exists on the running card) without fabricating the number
  behind it.
- Pipeline-stepper chevron/accent-bar styling and the tool-card grid are
  now the explicit, user-approved design language for this screen going
  forward — not a one-off experiment.

## Changes Made
- `web/src/App.tsx` — pipeline stepper restyled with chevrons/accent bar.
- `web/src/components/RunBar.tsx` — copy control, lock icon, breaker
  text format, Kill switch button.
- `web/src/components/ToolTerminal.tsx` — tool-card grid replacing the
  tool-lane pill row; live per-tool duration and facts-emitted; log
  colorization; terminal subheader + line count.
- `web/src/components/ui.tsx` — `Panel`'s `title` prop widened to accept
  a `ReactNode` (needed for the terminal panel's pulsing-dot title).
- `web/src/views/CockpitView.tsx` — passes the active/last target into
  `ToolCoordinator` for the terminal subheader.

## Verification
- `npm run build` — clean.
- Headless-Chromium (Playwright, installed and removed per the
  session's established pattern): triggered a real pass through the
  browser against `https://hbca.tech` and confirmed the rebuilt layout
  renders live — chevron stepper with real counts, copy/lock/breaker
  controls, disabled Kill switch with its tooltip, a running tool card
  showing live duration and an indeterminate progress bar, and the
  colorized live terminal stream — with zero console errors.

## Follow-ups / Deferred
- Kill switch remains visually present but non-functional; making it
  functional needs `cli_bridge.run_cli`'s subprocess call to become
  cancellable — a separate, unscoped change.
- Phase 5 step 4 (the actual Hypothesis Engine) remains the last undone
  step of the original plan.

## References
- `FRUGAL-2026-12-23-phase5-runbar-elapsed-and-tab-badges.md` (the
  smaller first pass at this same request, now superseded in scope by
  this report)
- `FRUGAL-2026-12-23-phase5-step3-live-evidence-facts.md` (source of the
  `fact_discovered`/`tool_id` data the new tool cards reuse)
- `Project_Memory/FRUGAL/MAIN.md`

---

**Completed By:** Claude (session with tinomupezeni)
**Duration:** Continuation of the same session as the prior Phase 5 steps.
