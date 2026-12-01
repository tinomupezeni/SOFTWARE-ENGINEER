# LEC Virtual Labs — Memory Index

**Last updated:** 2026-12-01
**Project repo:** `/home/shadowe/Projects/Lec_virtual_labs`
**One-line what-it-is:** Virtual laboratory & simulations LMS for LEC Biotech
(high-school learners and teachers): Django + Postgres backend, React
(Vite + TS) web frontend, a Flutter mobile client, and self-contained
static simulations run in iframes/WebViews.

Read this file first, every session, before touching the codebase. The
project's own `CLAUDE.md` (repo root) and
`intelligent_memory_management/MEMORY.md` are the authoritative, detailed
references — read those too; this file is a thinner orientation layer plus
the "why" and "non-obvious" notes that don't belong there.

**Naming note:** this project's prefix is `LEC-VIRTUAL-LABS` in this repo's
bug/report logs, to disambiguate from the unrelated `LEC` prefix already
used by the `lec-biotech-ascend` e-commerce project (see
`Project_Memory/LEC/MAIN.md`). Some older entries in this repo used a bare
`LEC-` prefix for this project before the collision was noticed — treat
those as this project's too when searching logs, but use `LEC-VIRTUAL-LABS-`
for anything new.

## What this project is
Django REST backend + React (Vite/TS) web app + Flutter mobile app, all
driven by shared contracts (`intelligent_memory_management/contracts/`).
Non-standard things worth knowing: sims are self-contained static bundles
that only talk to the platform through a `postMessage` bridge
(`lec-bridge.js`); answers/marking live server-side only; the mobile app is
built to track the web app's user flow and visual language feature-for-
feature, not as an independent product.

## Current state
- **Production:** `https://hbca.tech/vlabs`, API at `https://hbca.tech/vlabs/api/`,
  blue-green deploy on `hbca-vps` (see
  `intelligent_memory_management/architecture/deploy-runbook.md`). Latest
  deploy: `acc0849` to blue (2026-12-01) — the APK localhost fix and mobile
  independent-signup port below are live in production. Verified post-cutover:
  site 200, API 401, live APK download confirmed via `strings` to contain
  only the production API URL. Still needs a manual sign-in smoke test and
  on-device Android check (not done by the agent — no device/credentials
  available).
- **Mobile app parity:** tracked at two levels —
  `FEATURES.md` (repo root) for a quick feature-level table, and
  `mobile_flutter/planning/screen_inventory.yaml` for screen/field-level
  detail. Practice, Student Intelligence AI tools, and learning analytics
  are not yet started on mobile; most core learner/teacher flows are
  `partial` (live data wired, some navigation/visual polish remaining).
- **2026-12-01:** Fixed a critical mobile bug — the distributed Android APK
  (`frontend/public/downloads/lec-virtual-labs.apk`) was built without
  `--dart-define=API_BASE_URL=...`, so it shipped pointing at
  `http://localhost:8000/api`, making login impossible for every user who
  downloaded it. Rebuilt and replaced with the correct production URL. See
  `Mobile_Apps/LEC-VIRTUAL-LABS-2026-12-01-apk-login-fails-localhost-base-url.md`.
- **2026-12-01:** Ported ADR-009 (independent student sign-up, no class
  code required) to the Flutter app — previously web-only. Added a
  "no class code" toggle to `mobile_flutter/lib/features/auth/auth_completion_screens.dart`.
  Also set up ongoing parity tracking: see
  `reports/LEC-VIRTUAL-LABS-2026-12-01-web-mobile-parity-tracking.md` and
  the new global rule in `~/.claude/CLAUDE.md` ("Keep paired web/mobile
  apps feature-equivalent").

## Map
- `architecture/` — not yet filled in; the project's own
  `intelligent_memory_management/` is the current source of truth
  (overview, repo-layout, deploy-runbook, contracts). Fill files here only
  when a note would otherwise force re-reading that whole tree every
  session.
- `decisions/` — kept empty except where a real decision was made outside
  what's already captured in the project's own `decisions/ADR-*.md` files.
  Don't duplicate those ADRs here.
- `implementation/` — not yet filled in.
- `prompts/significant-tasks.md` — not yet filled in.
- `change-history/` — not yet filled in; add an entry only when it would
  otherwise take a git-log dig to reconstruct "how did we get here."

## Known gaps / don't trust this for
This memory folder was just created (2026-12-01) and is close to empty —
almost everything useful for this project lives in the project's own
`intelligent_memory_management/` tree and `CLAUDE.md`, not here. Trust those
over this file until it's filled in from more sessions.

## Related
- Bug/issue log entries for this project: `SOFTWARE-ENGINEER` technical-
  area folders, filename prefix `LEC-VIRTUAL-LABS-` (and some older
  `LEC-` entries, see naming note above).
- Reports: `SOFTWARE-ENGINEER/reports/`, same prefix convention.
