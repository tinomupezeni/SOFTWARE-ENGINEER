# SwiftPOS — System Architecture

**Last updated:** 2026-11-30

## Components
- **Flutter mobile app** (`mobile_app/`): the till. Runs on Android (and
  Linux/Windows desktop targets). Owns its own local SQLite database
  (`lib/core/database/pos_database.dart`, WAL mode) — this is the system
  of record for checkout, stock, staff, and receipts on-device. Never
  blocks on the network; writes an `outbox_queue` entry per event and lets
  `EdgeSyncService` (`lib/core/sync/`) flush it opportunistically.
- **Hub backend** (`backend/`): FastAPI async service. Not involved in
  ringing up a sale — it's the central aggregation/monitoring point stores
  sync *to* when they have connectivity: idempotent batch ingestion
  (`POST /api/v1/sync/push`), device heartbeats, central pricing pull
  (`GET /api/v1/sync/pull`), executive multi-store KPIs, and a CRM bridge
  for customer lookups. Talks to Postgres in production (see
  `database-architecture.md`).
- **Website** (`website/`): React + TanStack Start + Tailwind + Bun.
  Marketing/landing page plus the Android APK download. Connected to
  Lovable — see `website/AGENTS.md` for what Lovable manages there (don't
  hand-edit anything that file calls out). Built via Lovable's
  `@lovable.dev/vite-tanstack-config`, whose Nitro preset defaults to
  **Cloudflare Workers** (`cloudflare-module`) — that preset only emits
  static assets, not a rendered page; `website/Dockerfile` overrides this
  with `NITRO_PRESET=node-server` to produce a real, self-hostable Node
  SSR server (`.output/server/index.mjs`) instead, which the Dockerfile
  runs directly (no nginx). Getting this wrong is a silent failure — see
  `Frontend_and_UI/SWIFTPOS-2026-11-30-website-served-nginx-default-page.md`.
  Don't revert this to a static-nginx Dockerfile without re-verifying real
  page content, not just a 200/health status.
- **contracts/**: canonical OpenAPI 3.1 + generated Dart DTOs, the single
  source of truth both the Flutter client and the hub backend are meant to
  agree with.

## Data flow
A sale happens entirely on-device: till UI → local SQLite commit →
`outbox_queue` row. When the device has connectivity, `EdgeSyncService`
POSTs queued outbox rows to the hub's `/api/v1/sync/push`, keyed by a
per-event `idempotency_key` so retries never double-count a sale or stock
movement. The hub never originates a sale and is never in the critical
path of checkout — it's a downstream aggregator for monitoring/reporting
and a source for central pricing pulls, not an online dependency for the
till.

## Deployment topology
Production: shared VPS `restk-vps` (159.198.42.231; SSH aliases
`restk-vps` / `server1`), a crowded multi-tenant Docker host (also running
SavensBlog, Maricho, Swap-O-Sell, TESE Marketplace, ProbitasCo/MLMS, a CRM,
ProjectFlow, Lakeisha Cakery, Coolify, and more) behind one shared Caddy
gateway (`caddy-proxy` container, part of the `~/core` compose stack
alongside CrowdSec and `shared-postgres`/`shared-redis`). Only ~450MB RAM
free at any time on this host (11GB total, often swapping) — be mindful of
footprint when touching it. SwiftPOS deploys as its own `docker compose`
project at `~/projects/swiftpos`: `swiftpos-postgres`, `swiftpos-hub-api`,
`swiftpos-website` (dedicated containers, not the shared Postgres/Redis).
No blue/green and no CI pipeline yet — a deliberate, simple single-stack
deploy for this first release (see
`../../../reports/SWIFTPOS-2026-11-30-first-production-deployment-hbca-vps.md`,
which also covers a same-session wrong-host deploy to `hbca-vps` that was
caught and fully reverted before this one).

Routing: the hub-api and website containers join the gateway's existing
`proxy-tier` Docker network (via `docker-compose.prod.yml`, not the base
compose file) and are reached by container name from a
`# --- SwiftPOS managed block ---` ... `# --- End SwiftPOS managed block ---`
section appended to `~/core/Caddyfile` — a single, hand-edited, flat file
(no generator script, unlike HBEC's convention), bind-mounted directly into
`caddy-proxy` as a single file. **Important:** that means editing it via
`sed -i` or `scp` (which write-then-rename) silently detaches the mount
from the container's view — always overwrite it with a plain
truncate-in-place write (e.g. `cat > file` over SSH) and verify with
`docker exec caddy-proxy cat /etc/caddy/Caddyfile` afterward, then
`caddy validate` before `caddy reload`. This host does NOT use
`render-caddyfile.sh` / `hbec_edge-net` at all — that convention belongs
only to `hbca-vps` / HBEC.

`restk.tech` DNS wildcards to this host (159.198.42.231) by default;
individual subdomains only point elsewhere if a project has its own
explicit override (e.g. `probitas.restk.tech` → `hbca-vps`). Don't assume
a new `*.restk.tech` subdomain needs a DNS change — check with `dig` first.

**Known pitfall hit this session:** after fixing the wrong-host mistake and
correctly adding the SwiftPOS blocks here, certificate issuance silently
never triggered — traced to an in-memory ACME backoff inside the
long-running (7+ week uptime) `caddy-proxy` process, left over from
Let's Encrypt validation failures against this host during the window the
domains pointed here by DNS but weren't yet in its Caddyfile. Fixed by
restarting `caddy-proxy` (brief, few-second outage for every tenant on
this shared gateway — confirmed with the user first, since it's shared
infrastructure). If a newly-added domain here returns a TLS handshake
error with no corresponding log line in `/var/log/caddy/access.log`, check
for exactly this before assuming a routing/config error.

Cross-reference
`DevOps_and_Infrastructure/SWIFTPOS-2026-11-30-compose-ports-empty-list-override-ignored.md`
for a Compose pitfall hit while building the production overlay.
