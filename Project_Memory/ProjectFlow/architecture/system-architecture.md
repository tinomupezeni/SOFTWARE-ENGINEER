# ProjectFlow — System Architecture

**Last updated:** 2026-12-08

## Components
- **`projectflow_backend`** (Django + Django REST Framework + SimpleJWT):
  one Django project, apps split by domain — `users`, `authentication`,
  `workspaces`, `projects` (projects/tasks/milestones/time entries/
  features — see "Feature tracking" below),
  `chat`, `clients`, `finance` (invoices/quotes), `helpcenter` (knowledge
  base), `company` (branding/profile), `observability` (VPS heartbeat/
  alerts), `vault` (credentials), `integrations`, `scheduler`
  (APScheduler-based background jobs), `sprints` (daily commitment
  tracking, added 2026-11/12).
- **`projectflow-hq`** (React 18 + Vite + TypeScript + Tailwind +
  shadcn/ui + react-router-dom v6): single-page app, pages under
  `src/pages/`, cross-cutting state in `src/contexts/` (Auth, Workspace,
  Notification), typed API clients in `src/lib/*_api.ts` — one file per
  backend domain (`project_api.ts`, `sprint_api.ts`, `chat_api.ts`, etc).
- **Database:** sqlite in dev (`db.sqlite3`, committed to the repo — unusual
  but intentional for this project, not yet documented why in
  `decisions/database-design.md`), Postgres in production (env-driven,
  `projectflow_backend/settings.py`).
- **Scheduler:** `scheduler/jobs.py` builds an APScheduler
  `BackgroundScheduler` with cron-triggered jobs (task-due reminders,
  sprint morning/close reminders as of 2026-12-07) that call Django
  management commands.

## Data flow
Frontend calls `/api/<domain>/...` REST endpoints (JWT auth via
`rest_framework_simplejwt`), workspace-scoped almost everywhere — most
querysets are filtered through a `get_visible_projects_queryset(user)` /
workspace-membership check rather than global admin-only gating. Background
jobs run independently of request/response cycle and write
`Notification` rows (`users.models.Notification`) plus, where the user has
opted in (`user.task_email_reminders`), an email via
`send_branded_email` — the frontend's `NotificationContext` +
`NotificationPanel` poll/display those rows and navigate to
`notification.metadata.link` on click.

## Deployment topology
Two independently deployed repos, `main` branch to production, `staging`
branch for pre-release. Not yet documented in detail here — see
`DevOps_and_Infrastructure/` bug logs and the deployment-related reports in
`reports/` (production-config-hardening, deployment-drift, etc.) for what's
currently known.

## Feature tracking (added 2026-12-08)
A `projects.Feature` model tracks the product's capability list per
project, in user-flow order, so a team can see "what does this app do"
without reading the codebase — distinct from `Milestone` (a date
checkpoint) and `Objective` (a workspace-level OKR goal).
- **Backend:** `projects/models.py::Feature` — `project` FK, optional
  self-referential `parent` FK (one level of grouping), `title`,
  `description`, `order` (int, user-flow position), `status`
  (`planned`/`in_progress`/`done`, manually set). `Task` gained an
  optional `feature` FK (`on_delete=SET_NULL`). Progress is **derived, not
  stored**: `FeatureSerializer.task_count` /
  `completed_task_count` count linked tasks live, same pattern as
  `ProjectSerializer.task_count`. `FeatureViewSet` follows the
  `MilestoneViewSet` permission pattern (manager-only for
  create/update/delete/reorder; any workspace member can flip `status`
  alone) plus a `POST /api/features/reorder/` action
  (`{project_id, ordered_ids}`) that bulk-sets `order` for drag-reorder.
- **Frontend:** `src/lib/features_api.ts` (CRUD + `reorderFeatures`),
  `FeaturesPanel.tsx` (new "Features" tab on `ProjectDetail.tsx`, drag
  reorder via `@dnd-kit/sortable`, inline status select, per-feature
  progress bar), `FeatureFormDialog.tsx`. `Task`/`RawTask` gained
  `feature`/`feature_title`; `CreateTaskDialog.tsx` and
  `TaskDetailsDialog.tsx` both got a Feature select so linking a task to a
  feature happens from the normal task create/edit flow, not a separate UI.
- Migration: `projects/migrations/0017_feature_task_feature.py`.
- 6 new backend tests in `projects/tests.py::FeatureTests` (permissions,
  task-linking/progress derivation, cross-project validation, reorder).

## Notification system (cross-cutting, relevant to GitHub integration work)
- Backend: `users.models.Notification` — a flat model with a `type`
  (`CharField` + choices, e.g. `task_assigned`, `mention`,
  `sprint_witness_requested`), `title`, `message`, `read`, and a free-form
  `metadata` JSON field. `metadata.link` is the only contract the frontend
  relies on structurally (used for click-to-navigate); everything else in
  `metadata` is type-specific and read nowhere generically.
- `users/notification_services.py` holds one `notify_*`/`deliver_*`
  function per notification type — each builds the title/message, calls
  `create_notification_once(...)` (dedupes via a `metadata.key` uniqueness
  check, not a DB constraint — see that function if adding a new type) and
  optionally sends an email.
- Frontend: `NotificationContext.tsx` defines the full `Notification["type"]`
  union (must be kept in sync with the backend's `Notification.TYPE_*`
  choices — nothing enforces this at build time) and
  `NotificationPanel.tsx` maps each type to an icon/color via a
  `switch` in `getNotificationStyles`. **Adding a new notification type
  requires editing three places:** `users/models.py` (TYPE_* + choices),
  `NotificationContext.tsx` (the type union), and `NotificationPanel.tsx`
  (the icon switch) — plus a migration for the model change. This pattern
  will matter directly for the planned GitHub PR-notification feature.
