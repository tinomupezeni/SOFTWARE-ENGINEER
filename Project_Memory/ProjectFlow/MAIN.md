# ProjectFlow — Memory Index

**Last updated:** 2026-12-17 (help-centre docs for the MCP desktop-alert
watcher)
**Project repo:** `/home/shadowe/Projects/ProjectFlow/` — two separate git repos:
`projectflow-hq` (frontend) and `projectflow_backend` (backend), each with
its own GitHub remote under `MutsaMyra/`.
**One-line what-it-is:** A multi-workspace project/task management and
collaboration tool (projects, tasks, time tracking, chat, invoicing,
knowledge base, VPS observability) built by Claude Code sessions as the
dev team.

Read this file first, every session, before touching the codebase. It
should be enough to understand what the project is and why it's built the
way it is without reading source. If something here is stale or wrong,
fix it in the same session you notice — don't leave it for later.

## What this project is
ProjectFlow is a Django REST + React SPA for running small dev/agency
teams: workspaces with role-based membership (guest/member/manager/admin),
projects and tasks, time tracking, team chat, a client-facing knowledge
base, invoicing/finance, and a VPS observability dashboard. It's a real
product with a `main` branch deployed to production and a `staging`
branch for pre-release work — not a prototype. Both repos are pulled
independently; they are not a monorepo and have no shared CI gate tying
their versions together yet.

## Current state
- **Core product** (projects, tasks, workspaces, chat, time tracking,
  invoicing, knowledge base, VPS observability) is live in production.
- 2026-12-17: pulled latest `staging` in both repos before this change
  (backend fast-forwarded 76558ab→40f4fe8, 71 files, incl. a new `sprints`
  app's `__pycache__`, a GitHub integrations app, documents/finance
  migrations, and `users/notification_services.py` changes; frontend
  pulled a large i18n/offline-mode/specs batch, including a new
  `HelpApiDocs.tsx` ReDoc-embedded API reference page — unrelated to the
  MCP docs work below, not investigated further this session). Then
  updated `helpcenter/content/connect-mcp-server.md`,
  `choose-how-youre-notified.md`, and `feature-overview.md` (backend repo,
  `staging`, commit `9bb0fc2`) to document `projectflow-mcp-alerts`, the
  desktop-notification watcher added to the separate `projectflow-mcp`
  client package the same day — it had no help-centre coverage at all
  before this. Bumped `seed_help_centre.py`'s `CONTENT_VERSION` to
  `help-2026-12-17-mcp-alerts` so the next deploy's auto-seed actually picks
  up the edits (confirmed by reading that command's own docstring: it only
  re-applies bundled content once per version, and never overwrites an
  article an Admin has since edited in the DB). **Not run against any
  live/staging DB this session** — the local `venv` is stale (missing
  `drf_spectacular`, a dependency added in the very `staging` pull above)
  and this was treated as a docs-only change to ship via the normal
  deploy/seed pipeline, not something to force through a broken local
  Django setup. See
  `reports/PROJECTFLOW-2026-12-17-mcp-alerts-helpcentre-docs.md`.
- **Sprint commitments feature** ("Today" / daily commitment + witness
  confirmation + weekly "Sprint Review"): backend (`sprints` app) and
  frontend (`Today.tsx`, `SprintReview.tsx`) are both built, routed, navigable
  from the sidebar, and covered by 12 passing tests as of 2026-12-07 — see
  [[../../reports/ProjectFlow-2026-12-07-sprint-commitments-feature-completion.md]].
  Committed and pushed on `staging` in both `projectflow-hq` (including
  outcome word-count hint `a8621f7`) and `projectflow_backend`, with help
  centre documentation added in `9238047`
  (`helpcenter/content/daily-sprint-commitments.md`).
- **Staging branches** (`origin/staging` in both repos) are ahead of local
  `main` with public invoice viewing without login (`InvoicePublicPage` / PDF
  download for pro+enterprise plans), sprint commitments, feature tracking,
  and updated help-centre docs (`help-2026-12-features-and-sprints`). Not yet
  merged into `main`.
- **Next planned feature** (as of 2026-12-07, not yet started): GitHub
  account integration — connect a user's GitHub account to ProjectFlow so
  that opening a PR sends them a ProjectFlow notification. See
  `decisions/github-integration.md` once that planning session produces a
  decision record.
- **Feature tracking** (2026-12-08 / 2026-12-09): a `projects.Feature` model +
  "Features" tab per project — an ordered, drag-reorderable catalogue of the
  product's capabilities, each with a manual status and progress derived from
  linked `Task`s (`Task.feature` FK). Backend (`a506958`, incl. `reorder` bulk
  action and 6 passing tests), frontend (`966cd2b`, `FeaturesPanel.tsx`,
  `FeatureFormDialog.tsx`, `features_api.ts`, and Feature select on task
  dialogs), and help-centre docs (`9238047`, `track-features.md`,
  `feature-overview.md`, `seed_help_centre.py`) are all committed and pushed
  on `staging`. See `architecture/system-architecture.md` ("Feature tracking").
- **MCP server (`projectflow-mcp`, `/home/shadowe/Projects/projectflow-mcp`)**:
  feature-tracking tools (`51dc1b4`), daily sprint-commitment & weekly review
  tools (`5dedb50`), and `requires-python >= 3.10` fix are all committed on
  `main` and **published to PyPI as `0.2.0`**.

## Map
- `architecture/` — what the system looks like now (components, data flow,
  boundaries). Derivable from code in principle, kept here so an agent
  doesn't have to re-derive it every session.
- `decisions/` — **why** it's built this way, where "why" isn't visible
  from reading the code (alternatives considered, constraints, trade-offs
  accepted). Don't duplicate code-derivable facts here.
- `implementation/` — notes on specific non-obvious mechanisms (a tricky
  hook, an integration quirk) worth remembering without re-reading the
  code each time.
- `prompts/significant-tasks.md` — prompts that produced non-obvious
  architectural output worth reusing or referencing, not a log of every
  prompt.
- `change-history/` — dated entries, one per session/change that altered
  architecture or decisions. Not a diary of every commit — only entries
  that would otherwise force a re-read of git history to understand "how
  did we get here."

## Known gaps / don't trust this for
- This memory set was created 2026-12-07, retroactively, after the sprint
  feature was already mostly built — so pre-2026-12-07 architectural
  decisions (why two separate repos, why sqlite in dev vs postgres in
  prod, the workspace/role model, the observability stack) are **not**
  documented here yet. Verify against code/existing reports until someone
  backfills `architecture/system-architecture.md`.
- No `decisions/authentication.md`, `decisions/api-design.md` or
  `decisions/database-design.md` content yet — those are still template
  placeholders.

## Related
- Bug/issue log entries for this project: see `SOFTWARE-ENGINEER`
  technical-area folders, filename prefix `ProjectFlow-` (also
  `PROJECTFLOW-` on some newer entries — casing is inconsistent in
  existing files, check both).
- Reports: see `SOFTWARE-ENGINEER/reports/`, same prefix note as above.
