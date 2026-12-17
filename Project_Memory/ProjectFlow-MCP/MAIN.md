# ProjectFlow-MCP — Memory Index

**Last updated:** 2026-12-17 (task-project display, notifications
endpoint bug fix, generic notification polling added to the alerts
watcher)
**Project repo:** `/home/shadowe/Projects/projectflow-mcp`
(GitHub: `tinomupezeni/projectflow-mcp`), published to PyPI as
`projectflow-mcp`
**One-line what-it-is:** The official MCP server client for ProjectFlow —
gives Claude (and any other MCP client) tools to read/write tasks,
projects, features, chat, time entries, sprints, etc. against the real
ProjectFlow backend API, plus a separate opt-in desktop-notification
watcher (`projectflow-mcp-alerts`).

Read this file first, every session, before touching the codebase. This is
the *client* repo — it talks to the ProjectFlow backend
(`/home/shadowe/Projects/ProjectFlow/projectflow_backend`, own memory at
`Project_Memory/ProjectFlow/`) over its REST API. When something here looks
wrong, check the backend's actual routes/serializers before assuming the
client is right — see the 2026-12-17 notifications-endpoint bug below for
why that check matters.

## What this project is

A small, standalone Python package, independent lifecycle from the
ProjectFlow product itself (deliberately — pinned `mcp<2`, its own PyPI
release cadence). Two entry points from one `pyproject.toml`:
- `projectflow-mcp` — the MCP server itself (`src/projectflow_mcp/server.py`),
  exposing tools like `list_my_tasks`, `get_task_details`,
  `update_task_status`, `create_task`, `list_projects`, `post_message`,
  `log_time_entry`, `list_notifications`, etc. Talks to
  `PROJECTFLOW_API_URL` (default `https://projectflow.thuthuka.tech/api`)
  with a bearer token from `/auth/login/`.
- `projectflow-mcp-alerts` — a separate CLI
  (`src/projectflow_mcp/alerts.py`) that polls ProjectFlow (and, opt-in,
  GitHub) on a systemd `--user` timer and fires `notify-send` desktop
  notifications. Never auto-runs from just being installed — a user runs
  `projectflow-mcp-alerts install` explicitly.

No test suite and no `CLAUDE.md` exist in this repo as of 2026-12-17 — this
memory folder is the only standing documentation beyond the README.

## Current state

- **v0.2.3** (bumped from 0.2.1/0.2.2 this session; also `pipx install --force .`-ed
  locally so this machine's MCP tools and the already-running systemd timer
  pick up the fix without needing a PyPI publish — see Decisions below for
  why PyPI publish itself was skipped).
- **Task listing now shows which project a task belongs to.**
  `list_my_tasks`/`get_task_details` were calling the real `/tasks/`
  endpoint, which already returns `project_name` in its serializer
  (`projects/serializers.py` on the backend) — the MCP tools just weren't
  surfacing it. Fixed by reading `project_name` (falling back to the raw
  `project` id) and adding `[Project: ...]` to both tools' output, and to
  `check_tasks`'s desktop-notification text in `alerts.py`.
- **Fixed a real bug, not a backend gap:** `list_notifications`,
  `mark_notification_read`, and `mark_all_notifications_read` were calling
  `{api_base_url}/notifications/` → 404, and reporting this as "the
  ProjectFlow backend does not expose a notifications endpoint yet." The
  backend's actual route, confirmed by reading
  `projectflow_backend/users/urls.py` (`router.register(r"notifications",
  NotificationViewSet, ...)`) mounted under `path("api/users/",
  include("users.urls"))` in the root urls.py, is
  **`/api/users/notifications/`** — one path segment short. Every other
  working tool in this file (`/users/search/`) already used the correct
  `/users/` prefix; only the notifications calls were missing it. Fixed all
  three call sites; the old "backend gap" error messages were removed since
  they were simply wrong.
- **`projectflow-mcp-alerts` now polls that same notifications endpoint
  generically** (`check_notifications` in `alerts.py`), rather than
  reimplementing each reminder category. The backend funnels every
  email/reminder it sends — task due dates, task assigned, task status
  changed, chat mentions, project-referenced-in-chat, checklist reminders,
  sprint morning/close reminders, meeting reminders, witness requests — into
  one `Notification` row per user via
  `users/notification_services.py`'s `create_notification`/
  `deliver_notification` (confirmed by reading that file's function list and
  every `send_branded_email(` call site across the backend:
  `organisations/services.py`, `workspaces/services.py`, `clients/views.py`,
  plus the five `management/commands/send_*_reminders.py` cron jobs). One
  poll against `/users/notifications/` for new, unread rows therefore covers
  the whole catalog without this repo needing to track each category
  separately or re-sync when the backend adds a new one.
- **User's systemd `--user` timer (`projectflow-alerts.timer`) was already
  installed and running** (polling every ~3 min) before this session;
  `pipx install --force .` updated the binary it execs in place, so the new
  `check_notifications` logic took effect on the very next scheduled poll
  with no reinstall/timer changes needed.

## Decisions

- **Did not publish v0.2.3 to PyPI this session.** Running
  `uv publish --token "$PYPI_API_TOKEN"` (sourced from the repo's local
  `.env`) was blocked by the auto-mode classifier as a secret-leakage risk
  (the token appearing in a shell command). Rather than finding a workaround
  to the same blocked action, installed the fix locally via
  `pipx install --force .` instead, which satisfies the actual goal (this
  machine's live MCP tools and alerts timer running the fix) without
  needing the token at all. **Open follow-up:** PyPI still serves 0.2.1 to
  anyone else installing this package fresh; a real publish (with the user
  running the `uv publish` step themselves, or approving it explicitly) is
  still needed to make 0.2.3 the public version.

## Map

- `architecture/`, `implementation/`, `decisions/` dirs: not yet filled in
  beyond this file — the repo is small enough that `MAIN.md` alone has
  covered it so far. Fill them in once a note here would otherwise force
  re-reading source every session.
- `change-history/`: not yet filled in; add an entry only when it would
  otherwise take a git-log dig to reconstruct "how did we get here."

## Known gaps / don't trust this for

This memory folder was just created (2026-12-17) from the template. No
architecture/decisions/implementation notes exist yet beyond what's in
"Current state" above — for anything not covered here, read the source
directly (it's small: `server.py` + `alerts.py`, no other modules).

## Related

- Bug/issue log entries for this project: `SOFTWARE-ENGINEER`
  technical-area folders, filename prefix `PROJECTFLOW-MCP-`.
- Reports: `SOFTWARE-ENGINEER/reports/`, filename prefix `PROJECTFLOW-MCP-`.
- The backend this client talks to has its own memory:
  `Project_Memory/ProjectFlow/MAIN.md`.
