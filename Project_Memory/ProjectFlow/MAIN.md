# ProjectFlow — Memory Index

**Last updated:** 2026-12-09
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
  tools, and `requires-python >= 3.10` fix are all committed on `main` at
  version `0.2.0`; `dist/` wheel and sdist are rebuilt and awaiting manual
  `uv publish` with a PyPI token.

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
