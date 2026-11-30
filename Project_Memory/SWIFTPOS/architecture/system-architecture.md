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
- **Website** (`website/`): React + Vite + Tailwind + Bun, built as static
  assets served by nginx. Marketing/landing page plus the Android APK
  download. Connected to Lovable — see `website/AGENTS.md` for what Lovable
  manages there (don't hand-edit anything that file calls out).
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
Production: shared VPS `hbca-vps` (209.209.42.142), a multi-tenant Docker
host also running HBEC, vlabs, probitas, and hbca-classroom stacks behind
one shared Caddy gateway (`hbec-gateway` container). SwiftPOS deploys as
its own `docker compose` project at `~/projects/swiftpos` on that host:
`swiftpos-postgres`, `swiftpos-hub-api`, `swiftpos-website`. No blue/green
and no CI pipeline yet — a deliberate, simple single-stack deploy for this
first release (see
`../../../reports/SWIFTPOS-2026-11-30-first-production-deployment-hbca-vps.md`).

Routing: the hub-api and website containers join the gateway's existing
`hbec_edge-net` Docker network (via `docker-compose.prod.yml`, not the base
compose file) and are reached by container name from two static blocks in
`/opt/hbec/scripts/deploy/render-caddyfile.sh` — a script owned by the
HBEC project, shared across every tenant on this gateway, edited directly
to add SwiftPOS's `swiftpos.restk.tech` / `swiftpos-api.restk.tech` blocks.
Domain ownership and DNS live outside this host — see the report above for
the outstanding DNS step. Cross-reference
`DevOps_and_Infrastructure/SWIFTPOS-2026-11-30-compose-ports-empty-list-override-ignored.md`
for a Compose pitfall hit while building the production overlay.
