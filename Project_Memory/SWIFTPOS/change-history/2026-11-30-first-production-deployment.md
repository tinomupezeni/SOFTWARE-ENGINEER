# 2026-11-30 — First production deployment to hbca-vps

**What changed:** SwiftPOS went from codebase-only to a live deployment on
the shared `hbca-vps` host: hub backend migrated SQLite → Postgres,
Android release signing set up for the first time (no keystore existed
before), a real signed release APK built, and the website wired to serve
it for real instead of a placeholder "not yet available" state.

**Why:** User requested checking the VPS as a deployment target, then
approved a plan covering domain, database engine, mobile signing, and
deploy style.

**Files/memory updated as a result:**
- `MAIN.md` — Current State section
- `architecture/system-architecture.md` — written for the first time
  (previously template placeholder)
- `architecture/database-architecture.md` — written for the first time
  (previously template placeholder)
- `decisions/database-design.md` — written for the first time (previously
  template placeholder)

**Full detail:** see
`../../../reports/SWIFTPOS-2026-11-30-first-production-deployment-hbca-vps.md`
and the related bug-log entry,
`../../../DevOps_and_Infrastructure/SWIFTPOS-2026-11-30-compose-ports-empty-list-override-ignored.md`.

**Outstanding at end of session:** DNS A records for `swiftpos.restk.tech`
and `swiftpos-api.restk.tech` still need to be pointed at `209.209.42.142`
by the user — the deployment is otherwise live and healthy on the host.
