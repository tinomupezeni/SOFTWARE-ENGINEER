# FaultMesh — Memory Index

**Last updated:** 2026-12-17
**Project repo:** /home/shadowe/Projects/FaultMesh (not a git repo yet — see
Known gaps)
**One-line what-it-is:** Self-hosted, multi-tenant error/trace/metric
ingestion service with Python + JS/TS collector SDKs and an MCP server
interface, so agents (and eventually humans via a dashboard) can query
errors across every site/service the user deploys from one central place.

Read this file first, every session, before touching the codebase. It
should be enough to understand what the project is and why it's built the
way it is without reading source. If something here is stale or wrong,
fix it in the same session you notice — don't leave it for later.

## What this project is
FaultMesh is the user's answer to "I want pop-up alerts and a central
query point for errors across all my deployed sites (hbca.tech,
tesc.zchpc.ac.zw, etc.), both backend and frontend." It's a v0.1,
non-trivial, tested system: a FastAPI ingestion API backed by Postgres
(real alembic migrations, not `create_all`), a redaction + fingerprinting
pipeline that groups events into `Issue`s, and an MCP server
(`faultmesh-mcp`) exposing 10 tools (`search_errors`, `get_issue`,
`get_service_health`, `get_deployment_errors`, `annotate_issue`, etc.) so
an agent — not just a human — can investigate incidents. It's meant to
eventually replace the standalone `alertmanager` repo's role for
application-level (not pure infra-metric) alerting, per an explicit user
decision on 2026-12-17.

## Current state
- **Ingestion API + Postgres schema**: solid, tested, versioned via
  alembic. Not the risk area.
- **Python collector SDK** (`sdk/python`): solid — FastAPI + stdlib
  `logging` integrations, non-blocking contract, outage-survival tested.
- **JS/TS collector SDK** (`sdk/js`): **new as of 2026-12-17** — built this
  session, TDD, 15 passing tests (`npm test`). Mirrors the Python SDK's
  non-blocking/retry/drop-oldest contract using the platform `fetch`
  (zero runtime deps). Ships a `window` integration
  (`installWindowCapture`) for uncaught errors + unhandled promise
  rejections. No Node-specific integration (e.g. Express) yet — only the
  generic client + browser window hook.
- **CORS**: **added this session** — the ingestion API had zero CORS
  config before, which would have silently broken the JS SDK from any
  real site. Fixed via `cors_allow_origins` (default `"*"`, env-overridable)
  in `config.py` + `CORSMiddleware` in `main.py`. See the dev-log entry
  below.
- **MCP server**: most complete piece relative to the original design doc
  (`Research.md`) — all 10 planned tools implemented with audit logging.
- **Dashboard**: minimal, explicitly flagged by its own README as using a
  temporary `?key=` query-param auth hack — not production-ready.
- **Desktop/push notifications**: **does not exist**. FaultMesh is
  currently 100% pull (an agent must call MCP tools to find out anything).
  The user wants pop-up alerts like `projectflow-mcp-alerts` already does
  for ProjectFlow tasks — this is a planned next piece, not yet started.
- **Deployment**: local dev only (`docker compose up -d db`). No TLS,
  reverse proxy config, or real-site deployment exists yet. Docker compose
  has a hardcoded dev API key (`dev-key-1:test-project`) — fine for local
  dev, must not be copied verbatim into any real deployment.
- **Relationship to `alertmanager`**: a separate repo
  (`/home/shadowe/Projects/alertmanager`, Prometheus + Alertmanager +
  Grafana + Caddy) handles infra-level metric alerting. Per the user's
  2026-12-17 decision, FaultMesh is meant to replace Alertmanager's role
  for app-level error/trace monitoring — these are not meant to coexist
  long-term the way "new service alongside" would have implied; see
  `Project_Memory/alertmanager/MAIN.md` for that repo's own state.

## Map
This memory set has no `architecture/`, `decisions/`, or `implementation/`
subfolders yet — everything currently known fits in this file. Create
those folders the session non-code-derivable *why* or a tricky mechanism
needs to be preserved (e.g. once the push-notification design or the
dashboard auth rework happens) — don't pre-create empty placeholders.
- `prompts/significant-tasks.md` — not yet created; add if a prompt in
  this project produces non-obvious architectural output worth reusing.
- `change-history/` — not yet created; add a dated entry only once an
  architecture/decision change would otherwise force a future reader to
  dig through (nonexistent) git history to understand it.

## Known gaps / don't trust this for
- **FaultMesh has no git repository at all** (`git status` → "not a git
  repository"). This session made real code changes (JS SDK, CORS fix)
  that are sitting as plain files with no version history or ability to
  push/back up. Flagged to the user; not resolved as of this writing —
  don't assume these changes are committed anywhere.
- First-ever Project_Memory entry for this repo — verify anything
  load-bearing against the actual code before trusting it blindly, same
  as any first-session memory file.
- The "replace Alertmanager entirely" decision is the user's stated
  preference as of 2026-12-17, but no migration/sunset plan for
  Alertmanager exists yet — treat this as a direction, not a completed
  transition.

## Related
- Bug/issue log entries for this project: see `SOFTWARE-ENGINEER`
  technical-area folders, filename prefix `FAULTMESH-`.
- Reports: see `SOFTWARE-ENGINEER/reports/`, filename prefix `FAULTMESH-`.
- Sibling project memory: `Project_Memory/alertmanager/MAIN.md` (the repo
  FaultMesh is meant to replace for app-level alerting).
