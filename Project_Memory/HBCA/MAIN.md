# HBCA — Memory Index

**Last updated:** 2026-12-07
**Project repo:** /home/shadowe/Projects/hbcaClassroom (GitHub: `restk-solutions/hbcaClassroom` — transferred from `winstonjthinker/hbcaClassroom` 2026-11-23 so GitHub Actions bills against the org's paid plan, not a personal account)
**One-line what-it-is:** LMS + virtual classroom + grounded AI for Zimbabwe schools, built for 2G connections and cheap Android devices.

Read this file first, every session, before touching the codebase. It
should be enough to understand what the project is and why it's built the
way it is without reading source. If something here is stale or wrong,
fix it in the same session you notice — don't leave it for later.

## What this project is
HBCA Classroom combines a learning management system, a live virtual classroom (LiveKit-based), and a grounded AI layer (citations-only answers over the school's own material) for Zimbabwean schools. The product is explicitly offline-tolerant and low-bandwidth: the whole frontend design system and realtime media stack are tuned around 2G links and low-end Android hardware. It is an independent product (own repo/stack/roadmap), distinct from the sibling `HBEC` project; integration with an external AI harness is only ever a versioned HTTP contract declared inside this repo.

## Current state
- **Completed:** Phase 1 (LMS foundation), Phase 2B (study artifacts — grounded study guides/FAQs/audio overviews), Phase 2C groundwork (permission predicates), Phase 3-b (realtime classroom: chat/hands/reactions/presence over a per-meeting WebSocket, LiveKit for media), Phase 3-c (lesson recordings → transcripts → citable sources), **Phase 2D (2026-11-23)** — "LMS: grading, report books and school operations." PR #4 (`experimental` → `main`, 19 commits/~240 files) merged after review: grade categories/weighting/terms/excusals, student grades page and e-report books, and eleven school-operations modules (login without email, form classes, attendance register, parents/SMS messaging, student records, year rollover, bulk marks, exams, timetable, data protection, fees). PRs #2 and #3 closed as superseded — their branches were fully contained in #4.
- **Explicitly deferred (from Phase 2D's own specs):** freezing report marks at publish, WhatsApp templates and delivery receipts, a payment gateway, undoing a rollover, option-subject timetable splits within a class.
- **Explicitly deferred (earlier phases):** Scaling the realtime `ConnectionManager` beyond a single process (Phase 6, needs Redis pub/sub — **implemented in open PR #13 below, not yet merged to `main`**); ASR-based auto-transcription (recordings currently rely on attached transcripts or a stub).
- **Production deployment (2026-12-07):** Deployed `main` @ `sha-708a1b0` (Phase 7 + Phase 4 + `REALTIME_BACKEND=redis` prod compose fix + 4-phase UI/UX polish) manually to `hbca-vps` (`green` color, cut over from `blue` @ `sha-a626bec`). All 55 migrations (`6f20bcaaae28` → `a2f7c5e91b03`) applied cleanly; `hbca-classroom-backend-green` `/health/ready` reports `postgres: ok`, `redis: ok`; `https://lms.hbca.tech/` returns HTTP/2 200 serving `index-DGDVTHtI.js` with `/logo.svg`. `blue` (`sha-a626bec`) remains running untouched as instant rollback target. **Still open:** GitHub Actions on `restk-solutions` is blocked org-wide by a billing/plan lock (`startup_failure` / `BuildFailed` since 2 Dec — see `DevOps_and_Infrastructure/HBCA-2026-12-07-github-actions-org-startup-failure-billing-lock.md`); `S3_PUBLIC_URL`/`LIVEKIT_PUBLIC_URL` still need dedicated Caddy routes for browser uploads/WebRTC.

## Map
- `architecture/` — what the system looks like now (components, data flow, boundaries).
- `decisions/` — **why** it's built this way, where "why" isn't visible from reading the code.
- `implementation/` — notes on specific non-obvious mechanisms.
- `prompts/significant-tasks.md` — prompts that produced non-obvious architectural output worth reusing.
- `change-history/` — dated entries for changes that altered architecture or decisions.

This memory set was created 2026-11-19 and is still thin — most of the detailed per-topic files under `architecture/`, `decisions/`, and `implementation/` are still template placeholders. The authoritative source for conventions and the "why" behind most standing decisions, until these files are filled in, is `/home/shadowe/Projects/hbcaClassroom/CLAUDE.md`, which is comprehensive (layering, naming, workflow-state pattern, auth model, realtime design, LiveKit bandwidth policy, recordings/transcripts, study artifacts, frontend design system, bundle budget). Read that file directly rather than trusting this index to have captured it yet.

- **PR #13 "Phase 7: the learning commons" + folded PRs #15–#23 (MERGED to `main`, 2026-12-07)** — `experimental` → `main` (573+ files) landed Phase 7 (Redis-backed realtime spine, planner, calendar, bookings, chat, Classroom 2.0, Story Corner, Notes 2.0, Course Commons + Paynow paid certificates, VersityGW 1.10.0) and all nine feature PRs (#15 EXIF image pipeline, #16 `/metrics` observability, #17 realtime load testing, #18 2h CORS preflight cache cherry-picked earlier as `c8d66c8`, #19 offline practice outbox, #20 classroom locks, #21 class timer, #22 lesson board, #23 shared lesson notes). After the 2026-12-07 Principal Engineer review pass fixed 21 concrete bugs in `0ba1b6c`, the author resolved all 9 architectural review items in `6e8524a` (`storage_cleanup.py` post-commit S3 deletions, student phone restricted to `ADMIN`/`CLASS_TEACHER`/`SELF`, per-room breakout close isolation, `StoryService.published_by`, keyset lock-free `image_backfill`, `MAX_KEPT_ATTEMPTS = 20` IDB eviction, commit-before-LiveKit with `Semaphore(8)` + 4s timeout in `_moderator_lock`, per-lesson advisory lock in `lesson_board.py`, mounted `LessonNotes` across tabs) and added 17 regression tests + E2E board loop test in `fcfde27`. Merging PR #13 automatically marked #15–#17 and #19–#23 merged on GitHub (0 open PRs remaining). **Open operational note:** GitHub Actions CI has hit `startup_failure` since 2 Dec 2026 and needs separate investigation. Full detail: `reports/HBCA-2026-12-07-pr13-and-pr15-23-code-review.md` and its linked bug logs.

## Known gaps / don't trust this for
- `architecture/`, `decisions/`, and `implementation/` subfolders are unfilled template placeholders as of 2026-11-19 — don't treat their absence of content as "nothing interesting here," just as "not yet transcribed from CLAUDE.md and the codebase."
- Grading/report-books/school-operations (Phase 2D) architecture has merged but its `architecture/`/`decisions/` notes are not yet written up here in detail — the PR description and `plans/09-school-operations.md` / `specs/*.md` in the repo are the authoritative source until that transcription happens. Key policy decisions worth capturing when that happens: fees never gate education (specs/fees.md FE15), parents/bursar role denied by default (explicit allowlist per endpoint), medical notes visible only to admin + class teacher and excluded from data-protection exports.

## Related
- Bug/issue log entries for this project: see `SOFTWARE-ENGINEER` technical-area folders, filename prefix `HBCA-`.
- Reports: see `SOFTWARE-ENGINEER/reports/`, filename prefix `HBCA-`.
