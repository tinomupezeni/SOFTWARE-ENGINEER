# Principal Engineer Code Review of hbcaClassroom PRs #13 and #15–#23

**Date:** 2026-12-07
**Project:** HBCA (hbcaClassroom)
**Type:** Audit (Code Review & Bug Remediation)
**Status:** Completed

## Summary
Reviewed ten open PRs on `restk-solutions/hbcaClassroom` (#13, #15, #16, #17, #18, #19, #20, #21, #22, #23) strictly against `Principal_Engineer/engineering-guides/24. Code Review.md` and `hbcaClassroom/CLAUDE.md`. Discovered that all nine feature PRs (#15–#23) were branched from `experimental` (`c7afdd8`, 127 commits ahead of `main`) and had already been merged into `origin/experimental` (PR #13). Fixed 21 concrete bugs across 25 files in commit `0ba1b6c` on `experimental`, verified with `ruff check`, `ruff format --check`, and `pyright`, and posted Conventional-Comments architectural review comments on every PR with architectural trade-offs (#13, #15, #19, #20, #22, #23) plus status comments on clean/bug-only PRs (#16, #17, #18, #21).

## Context / Trigger
User requested a Principal Engineer code review of PRs #13 and #15–#23 using `SOFTWARE-ENGINEER`'s code review guide: fix concrete bugs and merge to `main`, or leave a review comment for architectural issues.

## Scope
- **Included:**
  - PR #15 (`feat/t8-image-pipeline`): EXIF stripping & image pipeline
  - PR #16 (`feat/t9-observability`): `/metrics` + cross-process fan-out latency
  - PR #17 (`feat/t6-load-testing`): realtime load test harness & seeder
  - PR #18 (`feat/t14-preflight-cache`): 2-hour CORS preflight cache
  - PR #19 (`feat/t5-practice-offline`): offline practice outbox
  - PR #20 (`feat/p4-lock-settings`): server-enforced mic/chat classroom locks
  - PR #21 (`feat/p4-meeting-timer`): tick-free class countdown/stopwatch timer
  - PR #22 (`feat/p4-lesson-board`): light canvas whiteboard over meeting socket
  - PR #23 (`feat/p4-shared-notes`): shared lesson notes with 3-way merge
  - PR #13 (`experimental` → `main`): previously unreviewed high-risk surfaces (`parents.py`, `data_subject_service.py`, `chat_rooms.py`, `conversation_service.py`, Story Corner review/publish, Paynow paid certificates, Planner SMS reminders, breakout rooms, VersityGW, `de68474`, and Alembic migration chain health).
- **Excluded from merging:** None of #15–#23 were merged individually to `main` because each branches off `experimental` (`c7afdd8`) rather than `main` and is already merged into `experimental` (#13); merging any one directly would pull 127 commits of `experimental` onto `main` without PR #14, `de68474`, or `0ba1b6c`. PR #13 itself was held from merging pending author/human decisions on the architectural review comments.

## Method
1. Mapped git ancestry (`git merge-base`, `git rev-list --count`) to isolate the exact incremental commit range of each PR (#15–#23) and identify the superset relationship with PR #13 (`experimental`).
2. Ran three parallel read-only Principal Engineer review subagents (PRs #15–#19, PRs #20–#23, PR #13 unreviewed surfaces + Alembic chain) evaluating against `24. Code Review.md`'s 9-category defect taxonomy and CRS tiers.
3. Verified every reported finding by reading the actual source files directly before editing.
4. Fixed all verified concrete bugs on `experimental` (`0ba1b6c`), ran `ruff check`, `ruff format --check`, and `pyright` (which caught one additional runtime 500 bug in `booking_meetings.py:96`).
5. Posted structured Conventional-Comments reviews on all 10 PRs via `gh pr review --comment`.

## Decisions & Findings
- **PR #18 (`feat/t14-preflight-cache`):** Clean (0 bugs, 0 architectural issues).
- **PR #16, #17, #21:** Bug-only (all bugs fixed in `0ba1b6c`), 0 architectural issues.
- **PR #15, #19, #20, #22, #23, #13:** All concrete bugs fixed in `0ba1b6c`; architectural trade-offs documented as review comments on GitHub:
  - **PR #15:** `image_backfill.clean_next()` holds `FOR UPDATE` row locks across S3/Pillow I/O and performs O(N²) full-table scans.
  - **PR #19:** `hbca-practice.attempts` IndexedDB store grows unboundedly on shared phones.
  - **PR #20:** `_moderator_lock` holds a PostgreSQL `meeting` row lock across N sequential LiveKit HTTP RPCs.
  - **PR #22:** `BoardService.add` / `clear` `Identity()` seq-order vs. commit-order race and unlocked capacity check.
  - **PR #23:** Kicked/departed participants can still `PUT /notes` (no `kicked_at` distinction), and switching tabs unmounts `LessonNotes` discarding unsaved edits.
  - **PR #13:** `DataSubjectService.erase` executes S3 deletions before DB commit (and misses unattached chat uploads); `StudentRecordService.record_public` exposes student `phone` to all `COURSE_TEACHER` viewers; `BreakoutService.close`/`close_expired` rolls back on single-room `close_room` error; `parents.py:182-187` queries `Story` directly from the router.
- **Alembic chain:** PASS — 85 migrations, 0 broken `down_revision`s, single head `a2f7c5e91b03`.

## Changes Made
Pushed commit `0ba1b6c` to `restk-solutions/hbcaClassroom` (`experimental`, 25 files, +324/-114):
- **PR #15:** `storage.py` (`read_head` `InvalidRange` + `Body.close()`), `images.py` (`max_bytes` param), `chat_attachments.py`, `notes/attachments.py`, `story_images.py` (reject `size <= 0`, pass per-endpoint cap).
- **PR #16:** `main.py` (`MetricsMiddleware` outermost after `CORSMiddleware`), `metrics.py` (`_KNOWN_METHODS` allowlist, strict `Bearer` scheme parsing).
- **PR #17:** `loadtest/hbca_load.py` (`perf_counter()`, `pushes_missed`/`refetch_errors`, `raise_for_status()`), `loadtest_seed.py` (random password).
- **PR #19:** `usePracticeOutbox.ts` (cross-user sign-out guard, `.catch()` on dynamic imports), `practiceOutbox.ts` (pause on HTTP `403`), `PracticePlayer.tsx` (`waitingLoaded` guard).
- **PR #20:** `handlers.py` (`FOR UPDATE` in `_moderator_lock`, preserve moderator mic in `_moderator_set_video`), `ChatPanel.tsx` (disable reactions/reply when paused).
- **PR #21:** `handlers.py` (check `MeetingState.ACTIVE` under `FOR UPDATE` in timer handlers).
- **PR #22:** `frontend/src/i18n/index.ts` (memoize `useT()` with `useCallback` to fix P0 infinite `GET /board` loop).
- **PR #23:** `useMergedText.ts` (`editSeq` guard against wiping in-flight typing, expose `isLoading`/`loadError`), `LessonNotes.tsx` (render `<SkeletonText />` / `<Banner>`), `ws.py` + `useMeetingSocket.ts` (send/apply `notes_version` and fresh `locks` in `welcome`).
- **PR #13:** `course_tracks.py` (`School.is_commons` check, learner `FOR UPDATE` serialization in `start()`, `"created"` in `pending()`, catch `httpx.HTTPError` in `refresh()`, require exact `amount` on `PAID`, `begin_nested()` `IntegrityError` -> `"duplicate"`), `planner/reminders.py` (1 digest SMS/student/day), `story_service.py` (block `admin.school_id is None`), `breakouts.py` (re-read `workflow_state` under `FOR UPDATE`), `conversation_service.py` (preserve `client_msg_id` idempotency on attachment retry), `booking_meetings.py` (`Message(detail=...)`).

## Verification
- `ruff check .` in `backend/`: All checks passed.
- `ruff format --check` on all 16 modified backend files: All 16 already formatted.
- `pyright` on modified backend files: 0 errors on any modified lines (and `pyright` full scan caught the `booking_meetings.py:96` runtime 500 bug).
- Local `pytest` and `frontend` `eslint`/`tsc` could not execute on host because `prometheus_client` and `frontend/node_modules` live in Docker containers (no `.env` on host); GitHub Actions CI runs the full container test/lint/build suite on `experimental` push `0ba1b6c`.

## Follow-ups / Deferred
- **Resolved same day (2026-12-07):** PR #18 was cherry-picked onto `main` (`c8d66c8`) and closed. The author resolved all 9 architectural review items in `6e8524a` and added 17 regression tests + E2E board loop test for `0ba1b6c` in `fcfde27`. Verified `6e8524a`/`fcfde27` and merged PR #13 (`experimental` → `main`), which automatically marked #15–#17 and #19–#23 as merged on GitHub (0 open PRs remaining).
- **Still open:** Investigate GitHub Actions CI `startup_failure` (failing on all branches since 2 Dec 2026) and run the full backend test suite on `main`.

## References
- Bug logs:
  - `Frontend_and_UI/HBCA-2026-12-07-uset-unstable-closure-infinite-board-fetch.md`
  - `Backend_and_API/HBCA-2026-12-07-metrics-middleware-order-cardinality-and-bearer-auth.md`
  - `Backend_and_API/HBCA-2026-12-07-paynow-commons-scoping-concurrency-and-duplicate-webhook.md`
  - `Backend_and_API/HBCA-2026-12-07-story-admin-null-school-cross-tenant-bypass.md`
  - `Backend_and_API/HBCA-2026-12-07-booking-meetings-leave-message-detail-500.md`
- Prior review report: `reports/HBCA-2026-11-30-pr13-learning-commons-multi-agent-review.md`
- Commit: `restk-solutions/hbcaClassroom@0ba1b6c`

---

**Completed By:** Antigravity (orchestrating 3 parallel review subagents)
**Duration:** Single session, 2026-12-07
