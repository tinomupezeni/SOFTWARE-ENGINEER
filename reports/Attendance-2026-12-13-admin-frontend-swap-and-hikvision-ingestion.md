# Admin frontend swap (Laravel → Lovable React) and HikVision fingerprint terminal ingestion

**Date:** 2026-12-13
**Project:** Attendance (Verified Attendance Platform / VerifiedHQ)
**Type:** Architecture Decision / Feature
**Status:** Completed (backend ingestion + frontend scaffolding); dashboard↔backend wiring explicitly deferred

## Summary
Replaced the Laravel/Blade admin dashboard with a Lovable-built React +
TanStack Start frontend the user had generated externally, then added a
backend ingestion adapter so standalone HikVision fingerprint
clock-in/out terminals can push attendance punches into the same ledger
mobile/kiosk check-ins use.

## Context / Trigger
User asked to explain the project's vision (candidate for a Lovable
redesign), then in a follow-up asked to pull
`github.com/tinomupezeni/screenshot-to-pixel-25` and replace the existing
admin frontend with it, and separately described the real-world need
driving this: companies will have physical HikVision fingerprint readers
at clock-in stations, and punches need to reach the management dashboard.
A pre-existing requirements brief (`Fingerprint Attendance Logging —
Requirements.pdf`) and a HikVision terminal product photo were already
sitting untracked at the repo root, suggesting this had been scoped
before this session.

## Scope
Included:
- Replacing `admin/` (Laravel) with the cloned React frontend.
- A Docker build for the new frontend, plus `docker-compose.yml`/`README.md`
  updates that referenced the old Laravel setup.
- A backend ISAPI push-ingestion endpoint for HikVision DS-K1T330/331
  terminals, matching the existing requirements brief exactly (push mode,
  no access-control scope, no DB schema change, terminal→workplace→employee
  resolution, converts to the same `attendance_events` shape as mobile
  check-ins).
- Terminal registration/listing endpoints for the admin dashboard to use.

Excluded (deliberately, not oversight):
- Wiring the new React dashboard to the live FastAPI backend — it ships
  on mock data per its own `roadmap.md`. The user's requests this session
  were "replace the frontend" and "configure the fingerprint integration,"
  not "make the dashboard live"; that's a distinct, larger task.
- Any change to the mobile Flutter app.
- A dedicated DB migration for HikVision terminals — explicitly out of
  scope per the requirements brief itself ("no structural change to the
  existing database").

## Method
1. Read the existing vision doc/README to understand the product, since
   the user's first message was exploratory ("tell the idea and vision").
2. Before replacing `admin/`, asked the user to confirm destructive intent
   (replace vs. add alongside) and git-history handling (squash vs.
   subtree), since deleting a working Laravel app isn't reversible by
   default.
3. Preserved the Laravel app's uncommitted edits via `git stash` (not
   deleted) before removing the directory, so nothing in-flight was lost.
4. Read the new frontend's own structure (`src/routes`,
   `src/components/verified/`) to confirm it was in fact a VerifiedHQ-
   branded dashboard shell before committing to the replacement.
5. Read `backend/app/models.py`, `schemas.py`, `routers/admin.py` and
   `routers/checkin.py` first to find the existing device/event
   conventions, so the HikVision adapter would reuse them rather than
   invent a parallel structure.
6. Verified the new router imports and registers correctly
   (`from app.main import app` + route introspection) before considering
   it done, since no test harness exists yet for this endpoint.

## Decisions & Findings
- The cloned frontend (`screenshot-to-pixel-25`) is Lovable-generated,
  branded "VerifiedHQ," and already structured around the same domain
  concepts (overview, exception review, employee/worksite sections) as
  this project — strong signal it was built with this project in mind,
  not a generic template.
- See `Project_Memory/Attendance/decisions/api-design.md` for the
  HikVision/`employee_devices` reuse decision in detail.
- `admin/.claude/` and `admin/vendor/` (leftover Laravel tooling, root-
  owned, undeletable without sudo) were left in place, untracked — not
  worth escalating privileges to clean up a dead directory.

## Changes Made
- Commit `1c63fa3`: Laravel admin app removed, Lovable React frontend
  committed in its place at `admin/` (squashed, no upstream history).
- Commit `cf64e78`:
  - `backend/app/routers/hikvision.py` (new): `POST /hikvision/events`,
    `POST /hikvision/terminals`, `GET /hikvision/terminals`.
  - `backend/app/schemas.py`: `HikvisionTerminalCreate`/`Response`.
  - `backend/app/main.py`: router registration + root endpoint listing.
  - `admin/Dockerfile` (new): `oven/bun:1` base, `bun run dev --host
    0.0.0.0 --port 8080`.
  - `docker-compose.yml`: `admin` service port/volume mounts fixed for
    the Node app (was bind-mounting `/var/www/html`).
  - `README.md`: admin setup instructions and project-structure line
    updated from Laravel to React/TanStack Start; HikVision usage bullet
    added.
  - `docs/integrations/hikvision-fingerprint-terminals.md` (new): full
    integration contract (registration, terminal config, employee
    matching, event-type mapping, hardware checklist).
  - Relocated the pre-existing requirements PDF and terminal photo into
    `docs/integrations/`.

## Verification
- `python -c "import ast; ast.parse(...)"` on all three touched/new
  backend files — syntax valid.
- `from app.main import app` inside the backend's own `.venv` — imports
  cleanly, all 5 routers (including `hikvision`) register without error.
- No live integration test against an actual HikVision terminal was
  possible in this session (no hardware available) — the ISAPI payload
  parsing (`_extract_event_payload`, field-name fallbacks) is written
  defensively against documented HikVision field names but unverified
  against a real device's exact wire format.
- The new admin frontend was not run/built in this session (no `bun
  install` performed) — Dockerfile is written against its documented
  scripts but not smoke-tested end-to-end.

## Follow-ups / Deferred
- Wire the admin dashboard to the live backend API (auth, real ledger/
  exception data) — currently 100% mock data.
- Smoke-test `admin/Dockerfile` with `docker compose up -d --build admin`.
- Validate the HikVision event-parsing logic against a real terminal or
  its ISAPI documentation/sample payloads once hardware is available;
  field-name fallbacks are best-effort.
- Decide whether to clean up the root-owned `admin/.claude`/`admin/vendor`
  leftovers (requires sudo).
- Backfill `Project_Memory/Attendance/architecture/` — created from
  template this session but not yet filled in beyond `MAIN.md`.

## References
- `Project_Memory/Attendance/MAIN.md` (created this session)
- `Project_Memory/Attendance/decisions/api-design.md` (created this session)
- Project repo: `docs/integrations/hikvision-fingerprint-terminals.md`
- Project repo commits: `1c63fa3`, `cf64e78`

---

**Completed By:** Claude Sonnet 5
**Duration:** Single session
