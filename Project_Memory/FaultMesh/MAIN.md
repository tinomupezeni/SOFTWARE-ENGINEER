# FaultMesh — Memory Index

**Last updated:** 2026-12-18
**Project repo:** /home/shadowe/Projects/FaultMesh (git initialized this
session, local only — no remote configured yet)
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
- **Dashboard auth**: **hardened this session (2026-12-18)** — replaced
  the `?key=<api-key>` query-param auth (which leaked the API key into
  every access log line) with a signed httponly JWT session cookie set
  via a one-time `/dashboard/login`. `src/faultmesh/dashboard_auth.py`.
  Verified end-to-end against a real migrated Postgres instance, not just
  unit tests (30/30 full suite green). `SECRET_KEY` must be overridden to
  a real random value before any real deployment — the default is a known
  dev placeholder, same convention as `dev-key-1`. The dashboard's
  *features* (read-only issues list + detail/timeline pages) are still
  the original minimal 3-page skeleton — only the auth mechanism changed.
- **Desktop/push notifications**: **built this session** —
  `clients/desktop-alerts` (`faultmesh-alerts` CLI), deliberately mirroring
  `projectflow_mcp.alerts`'s config/state/notify/systemd-timer pattern:
  polls `GET /v1/issues` on a timer, fires `notify-send` for a brand-new
  issue or a recurring one (event count increased since last poll). TDD,
  13 passing tests on the diffing logic, no live FaultMesh/systemd needed
  to run them. One installed instance watches one project (one API key);
  multi-site monitoring means running it once per site with separate
  config. The underlying MCP query interface (pull-based) still exists
  unchanged alongside this new push path.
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
- Git repo exists now (initialized this session, first commit `ea49481`)
  but has **no remote** — it only lives on this machine. Nothing has been
  pushed anywhere; don't assume a backup/remote copy exists.
- Still missing (per the 2026-12-17 audit): no Node-specific SDK
  integration (e.g. Express) beyond the generic JS client + browser
  `window` hook; no real deployment hardening (TLS, reverse proxy, secrets
  management) for hbca.tech/tesc.zchpc.ac.zw or any other real site.
  Dashboard auth is fixed (2026-12-18) but the dashboard's feature set is
  still minimal (read-only issues/timeline only).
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
