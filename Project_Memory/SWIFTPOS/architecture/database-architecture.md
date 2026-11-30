# SwiftPOS — Database Architecture

**Last updated:** 2026-11-30

There are **two separate databases** in this system — don't conflate them:

## 1. On-device till database (the system of record for sales)
`mobile_app/lib/core/database/pos_database.dart` — local SQLite, WAL mode,
one instance per till device. Holds products, sales, stock, staff, and the
`outbox_queue` of pending sync events. This is what makes checkout
offline-first: it's never touched by anything described below, and
nothing in the hub's own database migration affects it.

## 2. Hub backend database (central aggregation, not transactional POS data)
`backend/app/database.py` + `backend/app/models/models.py`. SQLAlchemy 2.0
async, engine chosen entirely by the `DATABASE_URL` env var — no
code branches on the backend other than sqlite's `connect_args`. Schema is
created via `Base.metadata.create_all` in `app/main.py`'s `lifespan` at
startup; there is **no Alembic / migration tooling** in this project yet —
the schema is simple enough (8 tables, no history of breaking changes)
that this hasn't been needed. If that changes, add Alembic rather than
hand-rolling migrations.

**Engine:** Postgres 16 in production (migrated 2026-11-30, see
`../decisions/database-design.md`), SQLite by default for local dev
(`sqlite+aiosqlite:///./swiftpos_hub.db`). Both work against the same
model definitions — verified by running the actual FastAPI app against a
disposable Postgres container and confirming all 8 tables
(`stores`, `devices`, `ingestion_events`, `sales`, `sale_items`,
`stock_movements`, `central_products`, `exchange_rate_policies`) appear
correctly via `\dt`.

**Tables (brief):**
- `stores`, `devices` — store/till registry, device heartbeat state
- `ingestion_events` — idempotency log for the sync push endpoint (keyed
  by `idempotency_key`), modeled after the ZimPhos FeedRun/Outbox pattern
- `sales`, `sale_items` — remote copies of tills' completed sales, synced
  in, not originated here
- `stock_movements` — remote copies of stock events (GRN receipts, sales,
  adjustments)
- `central_products` — central catalog pushed back out to tills via the
  pull endpoint
- `exchange_rate_policies` — USD/ZWG rate history

**Production credentials/volume:** on `hbca-vps`, Postgres data lives in a
named Docker volume (`hub-data`, mapped to
`/var/lib/postgresql/data`) — Docker's data-root on that host is already on
`/sdb-disk` (734G free), not the host's root filesystem (87% full), so this
doesn't need a separate bind-mount override. Credentials are in `.env` on
the host (not in git); see `.env.example` in the repo root for the shape.

Cross-reference `DevOps_and_Infrastructure/` for any future Postgres-level
bug/issue entries for this project rather than duplicating them here.
