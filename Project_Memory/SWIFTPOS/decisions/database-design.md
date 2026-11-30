# SwiftPOS — Database Design Decisions

**Last updated:** 2026-11-30

## Hub backend: Postgres over SQLite for production — 2026-11-30
**Chose:** Migrate the hub backend's database from SQLite
(`sqlite+aiosqlite`) to Postgres 16 for the production deployment on
`hbca-vps`, keeping SQLite as the local-dev default.
**Alternatives considered:** Keep SQLite for the first production release
(zero migration work, matches what was already written and tested).
**Why:** `hbca-vps` is a shared, resource-constrained host (root disk at
87% at the time) running several other production stacks, all of which use
per-project Postgres containers rather than SQLite; matching that
convention gives more headroom for growth and avoids SQLite's known
limitations under concurrent writes from multiple syncing stores/devices,
which this hub backend will eventually need to handle at scale. No code
changes were required beyond adding `asyncpg` and pointing `DATABASE_URL`
at Postgres — the ORM layer (`backend/app/database.py`) was already
engine-agnostic.
**Still valid?** Yes, as of 2026-11-30 (first production deployment). This
does **not** affect the till's own on-device SQLite database, which is a
separate database entirely — see `../architecture/database-architecture.md`.

## No migration tooling (Alembic) yet — 2026-11-30 (reaffirmed, not newly decided)
**Chose:** Continue relying on `Base.metadata.create_all` at startup rather
than introducing Alembic, even when switching to Postgres for production.
**Alternatives considered:** Add Alembic alongside the Postgres migration,
since that's the more typical production pattern.
**Why:** The schema is simple (8 tables, no accumulated history of breaking
schema changes) and `create_all` is idempotent/additive — it was verified
directly against a fresh Postgres instance and created all 8 tables
correctly with no manual intervention. Introducing a migration framework
for a schema this young would be process overhead without a concrete
problem it solves yet.
**Still valid?** Yes, but revisit the first time a production schema change
needs to preserve existing data (an `ALTER` rather than a fresh
`CREATE TABLE`) — `create_all` cannot do that, and Alembic should be
introduced at that point, not retrofitted after a bad manual migration.
