# PR #24 (Kids' Design System, Gamification & Expert Analytics) Code Review & Bug Fixes

**Date:** 2026-12-16
**Project:** HBCA
**Type:** Code Review
**Status:** Completed

## Summary
Reviewed `restk-solutions/hbcaClassroom` PR #24 ("Kids' design system, gamification and expert analytics", `experimental` -> `main`, 304 files, 3 Alembic migrations) against `SOFTWARE-ENGINEER` Guide 24 (Code Review) and HBCA's architectural/privacy invariants. Fixed 2 concrete frontend auth/reliability bugs directly on `experimental` (`frontend/src/api/client.ts`), verified `ruff`, pure backend unit tests, `eslint`, `tsc -b`, and `vite build`, and posted a structured Conventional Comments review on PR #24 flagging one blocking repository-hygiene issue (8.0 MB of corrupted `.ttf` files) and two non-blocking scale/concurrency recommendations.

## Context / Trigger
User requested a Guide 24 code review of `restk-solutions/hbcaClassroom#24`.

## Scope
- **Included:** All 3 Alembic migrations (`33efa7950820`, `f83e7d25dfe2`, `db4e663980f9`), new/modified backend routers and services (`school_closures`, `class_wall`, `early_warning`, `item_analysis`, `mastery`, `live_game_service`, `progress_service`, `gradebook_service`, `report_service`, `commons_insights`, `activity/streaks`, `grading/spread`, `utils/holidays`), frontend WebSocket reconnect and auth refresh (`api/client.ts`, `hooks/useMeSocket.ts`, `hooks/useMeetingSocket.ts`), and vendored `.claude/skills`.
- **Excluded:** Full Postgres integration test run and Playwright E2E suite (no local Postgres/Playwright runtime active in this shell).

## Method
Followed `Principal_Engineer/engineering-guides/24. Code Review.md`:
1. Computed Change Risk Score (`(5 + 4 + 4) × 1.5 = 19.5`, Tier 4 Critical — 304 files, 3 DB migrations, auth/token-refresh changes, child-privacy analytics, while GitHub Actions is in `startup_failure`).
2. Audited migrations for reversibility/constraints, routers for tenant/role authorization, analytics for privacy thresholds and math edge cases, and auth/WS reconnect for failure-mode safety.
3. Fixed concrete bugs directly on `experimental` and posted architectural/governance findings as Conventional Comments on PR #24.

## Decisions & Findings
- **Bugs fixed directly on `experimental`:**
  1. `frontend/src/api/client.ts::refreshAccessToken()` cleared the session on any `err.response` (including 502/503/504 during blue/green deploys or 429), signing pupils out on transient errors; narrowed to `401 || 403`.
  2. `frontend/src/api/client.ts::secondsLeft()` passed unpadded base64url JWT payloads to `atob()`, which throws on older Android WebViews; added base64 padding.
  - Logged in `Frontend_and_UI/HBCA-2026-12-16-refresh-clears-session-on-5xx-and-unpadded-atob.md`.
- **Architectural & governance review comments posted on PR #24:**
  - `issue (blocking)`: 8.0 MB of corrupted `.ttf` files (`0xefbfbd` UTF-8 replacement bytes) committed in `.claude/skills/canvas-design/canvas-fonts/` — remove before merging to `main` (same installer corruption issue caught on ProbitasCo PR #41).
  - `suggestion (non-blocking)`: `MasteryService.journey()` (`backend/app/services/mastery.py:148-167`) loops over every published course calling `self.topics(course, user)` (~7 queries per course -> ~60–70 queries per Explorer home load). Batch per-course lookups or cache before scaling to large schools.
  - `suggestion (non-blocking)`: `LiveGameService.join()` (`backend/app/services/live_game_service.py:326-343`) deals teams via `COUNT(*) % team_count` without serializing concurrent joins on `game.id`; under a simultaneous 30-pupil classroom join burst, teams can drift by more than ±1. Consider locking the `live_game` row or advisory lock on `game.id` if strict ±1 balance is required.

## Changes Made
- `restk-solutions/hbcaClassroom` (`experimental`):
  - `frontend/src/api/client.ts`
- Posted review comment on `restk-solutions/hbcaClassroom#24` via `gh pr review 24 --comment`.

## Verification
- Backend `ruff check app tests` & `ruff format --check app tests`: PASS (421 files).
- Backend pure unit tests (7 new test modules: `test_class_average_privacy`, `test_early_warning_rules`, `test_item_analysis`, `test_mark_evidence`, `test_public_holidays`, `test_rest_stones`, `test_spread`): 35/35 PASS.
- Frontend (`node:24-alpine`): `eslint .` PASS, `tsc -b` PASS, `vite build` PASS.

## Follow-ups / Deferred
- Author (`winstonjthinker`) to drop `.claude/skills/canvas-design/canvas-fonts/` from git history before merging PR #24 to `main`.
- Pilot the class wall with two classes per PR test plan.

## References
- `Frontend_and_UI/HBCA-2026-12-16-refresh-clears-session-on-5xx-and-unpadded-atob.md`
- `Principal_Engineer/engineering-guides/24. Code Review.md`
- `restk-solutions/hbcaClassroom` PR #24

---

**Completed By:** Antigravity
**Duration:** ~20 minutes
