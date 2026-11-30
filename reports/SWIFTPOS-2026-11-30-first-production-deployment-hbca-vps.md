# SwiftPOS — First Production Deployment to hbca-vps

**Date:** 2026-11-30
**Project:** SwiftPOS
**Type:** Deployment / Architecture Decision
**Status:** Superseded — see
`SWIFTPOS-2026-11-30-corrected-deployment-restk-vps.md`

> **This deployment target was wrong.** `hbca-vps` was the wrong host —
> `restk.tech` DNS actually wildcards to a different host, `restk-vps`
> (159.198.42.231); `hbca-vps` only serves `probitas.restk.tech` via an
> explicit override. The user caught this immediately after this report
> was written. Everything described below on `hbca-vps` was fully
> reverted the same session (containers removed, Caddy config restored
> from backup, images deleted, project directory removed) and redeployed
> correctly to `restk-vps` — see the superseding report for that account
> and for a related Caddy pitfall (in-memory ACME backoff) hit during the
> correction. This report is kept for the record of the decisions made
> (database migration, Android signing, deploy style) which carried over
> unchanged to the corrected deployment; only the *target host* and its
> routing details below are wrong.

## Summary
Deployed SwiftPOS's hub backend and marketing/download website to the
shared `hbca-vps` host for the first time, migrating the hub API's
database from SQLite to Postgres, generating a real Android release
signing identity, and building the first signed release APK to serve from
the website. The stack was live and healthy on the host; **this host
later turned out to be the wrong one** — see the superseding report.

## Context / Trigger
User asked to check the `hbca-vps` host in preparation for deploying
SwiftPOS and wiring up the app download, then asked to proceed with a plan
once domain, database, mobile-signing, and deploy-style decisions were
made.

## Scope
Included: Postgres migration for the hub API, Android release keystore +
Gradle signing config, a signed release APK, website download-section
wiring to the real APK, Docker Compose structure for the VPS, Caddy
gateway routing for two new subdomains, and getting all three containers
running healthy on the host.

Explicitly excluded (deferred, by user's own choice in the planning
discussion): CI/CD pipeline (GitHub Actions + GHCR + blue/green) — this
first release uses a simple single-stack `docker compose` deploy instead,
matching the project's current maturity. DNS record creation was excluded
because this session had no credentials for the registrar
(`registrar-servers.com`).

## Method
1. Inspected the target VPS (`hbca-vps`, 209.209.42.142) before deciding
   anything: OS, disk/RAM headroom, existing Docker stacks, the shared
   Caddy gateway, and its `render-caddyfile.sh` convention for routing.
2. Surfaced four decisions genuinely requiring the user's input (domain
   naming, SQLite-vs-Postgres, APK signing approach, deploy style) via
   AskUserQuestion rather than assuming defaults, since each had
   non-obvious tradeoffs.
3. Clarified for the user, before building anything, the distinction
   between the till's on-device SQLite (offline-first, untouched by this
   work) and the hub's own database (the one being migrated) — this
   shaped what "if it's offline will this work" actually meant.
4. Made each change locally first and verified it in isolation (Postgres
   connectivity test via a throwaway container, Dockerfile builds, APK
   signature verification with `apksigner`) before touching the shared
   VPS.
5. Treated the shared `render-caddyfile.sh` script and the shared
   `hbec_edge-net` Docker network as production infrastructure belonging
   to another project (HBEC) — asked the user explicitly before editing
   that file, took a timestamped backup before changing it, and relied on
   the script's own validate-before-reload behavior as a safety net.

## Decisions & Findings
- **Domain:** `swiftpos.restk.tech` (website) / `swiftpos-api.restk.tech`
  (hub API) — the user's own choice, consistent with the existing
  `probitas.restk.tech` tenant already on this gateway.
- **Database:** migrate hub API from SQLite to Postgres before deploying,
  to match house convention and give headroom for growth; the till's own
  local SQLite is unaffected (see `architecture/database-architecture.md`).
  No Alembic was needed — the schema is created via
  `Base.metadata.create_all` at startup, verified directly against the new
  Postgres instance (8 tables created correctly).
- **Android signing:** generate a real release keystore now rather than
  shipping unsigned/debug, since an Android install-warning/no-upgrade-path
  app was judged worse than the cost of keystore custody up front.
- **Deploy style:** simple single-stack `docker compose` for this first
  release, not the house blue/green + GitHub Actions + GHCR pattern used by
  HBEC/vlabs/probitas — explicitly deferred as future work once the
  project's deploy cadence justifies the extra machinery.
- **Caddy routing:** added SwiftPOS's two site blocks directly into the
  shared `render-caddyfile.sh` (owned by HBEC), after confirming with the
  user this was acceptable, rather than inventing a separate Caddy import
  mechanism that isn't part of this host's existing convention.
- **Networking:** SwiftPOS's `hub-api` and `website` containers join the
  shared `hbec_edge-net` network (where the gateway already lives) via a
  `docker-compose.prod.yml` overlay, rather than publishing host ports —
  see the related bug-log entry for the port-merge pitfall hit while
  building this overlay.

## Changes Made
- `backend/requirements.txt`: added `asyncpg`.
- `backend/app/database.py`: unchanged (already read `DATABASE_URL` from
  env and only special-cased sqlite connect args) — no code change needed
  beyond the dependency and the compose environment variable.
- `docker-compose.yml`: added a `postgres` service, pointed `hub-api` at it,
  removed host port publishing from the base file (see bug-log entry).
- `docker-compose.override.yml` (new): restores host ports for local dev.
- `docker-compose.prod.yml` (new): joins `hub-api`/`website` to
  `hbec_edge-net` for the VPS deploy.
- `.env.example` (new): Postgres credentials template.
- `mobile_app/android/app/build.gradle.kts`: added a conditional `release`
  signing config read from `android/key.properties` (gitignored), falling
  back to debug signing when that file is absent.
- `mobile_app/android/key.properties.example` (new): documents the expected
  keys.
- Generated `~/keystores/swiftpos-release.jks` (release keystore, 30-year
  validity) and the matching `key.properties` — kept outside the repo,
  password recorded alongside the keystore file, **not** committed anywhere.
- Built `mobile_app/build/app/outputs/flutter-apk/app-release.apk` (56MB),
  verified signed with the new release certificate via `apksigner verify`.
- `website/src/routes/index.tsx`: replaced the placeholder "Download not
  yet available" state with a real link to the APK and its actual size/
  SHA-256 checksum.
- `website/public/downloads/`: added the real APK + its checksum file
  (gitignored — the binary itself is deployed by direct transfer to the
  VPS, not via git, to avoid a 58MB binary in repo history).
- `/opt/hbec/scripts/deploy/render-caddyfile.sh` on hbca-vps: added
  `swiftpos.restk.tech` and `swiftpos-api.restk.tech` site blocks (static,
  no blue/green, since this project isn't using that pattern yet). Backed
  up the prior version with a timestamped copy before editing.
- `~/projects/swiftpos/` on hbca-vps: repo contents (code transferred
  directly, not `git clone`, since no GitHub auth is configured on this
  host for manual pulls — only the CI runners used by other projects have
  that) plus the production `.env` and the APK/checksum files.

## Verification
- Local: built `hub-api` and `website` images, ran them against a real
  Postgres container, confirmed `/health` returns 200 and all 8 tables
  exist (`\dt` in psql).
- Local: verified the release APK's signer certificate matches the new
  keystore (`apksigner verify --print-certs`), not the Flutter debug key.
- Local: `bun run build` on the website succeeds and the APK/checksum land
  correctly in `.output/public/downloads/`.
- VPS: all three containers (`swiftpos-postgres`, `swiftpos-hub-api`,
  `swiftpos-website`) report healthy; `docker exec hbec-gateway wget
  http://swiftpos-hub-api:8000/health` and
  `http://swiftpos-website:80/health` both succeed from inside the shared
  gateway container, confirming the network wiring is correct independent
  of public DNS.
- VPS: Caddy's own `caddy validate` passed and `caddy reload` succeeded
  after the render-caddyfile.sh edit, confirming the new site blocks don't
  break the existing multi-tenant config.

## Follow-ups / Deferred
- **DNS (blocking public access):** `swiftpos.restk.tech` and
  `swiftpos-api.restk.tech` currently resolve to a different IP
  (`159.198.42.231`) than `hbca-vps` (`209.209.42.142`) — `restk.tech` has
  a wildcard/base record pointing elsewhere, and only explicitly-added
  subdomains (like `probitas`) override it. The user needs to add two A
  records at their DNS provider (`registrar-servers.com`) pointing both
  subdomains at `209.209.42.142`. Once that propagates, Caddy will
  auto-issue TLS the same way it does for the other `*.restk.tech` sites.
- CI/CD (GitHub Actions + GHCR + blue/green), deferred by explicit user
  choice — revisit once deploy frequency justifies it.
- Installation QR code for the APK download dialog — the website copy
  mentions this is not yet available; no blocker, just not built this
  round.
- `applicationId` on the Android app is still the scaffold default
  (`com.antigravity.pos.pos`) — left unchanged since renaming it is
  disruptive and wasn't part of what was asked; worth a deliberate decision
  before any Play Store submission.

## References
- `DevOps_and_Infrastructure/SWIFTPOS-2026-11-30-compose-ports-empty-list-override-ignored.md`
- `Project_Memory/SWIFTPOS/architecture/system-architecture.md` (updated
  same session)
- `Project_Memory/SWIFTPOS/architecture/database-architecture.md` (updated
  same session)
- `Project_Memory/SWIFTPOS/decisions/database-design.md` (updated same
  session)

---

**Completed By:** Claude (session with tinomupezeni)
**Duration:** ~2 hours (single session)
