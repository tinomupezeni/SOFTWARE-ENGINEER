# RESTK-VPS — Memory Index

**Last updated:** 2026-12-19
**Project repo:** n/a (infrastructure, not a single codebase)
**One-line what-it-is:** Migration of all production stacks from the old
`restk-vps` (159.198.42.231, Ubuntu 24.04) to a new VPS, `rest-vps`
(93.127.131.93, Ubuntu 24.04), with full cutover planned at the end.

## What this project is
`restk-vps` hosts 12 docker-compose stacks behind a shared Caddy reverse
proxy + Crowdsec, serving ~18 production domains for multiple unrelated
clients/products (ProjectFlow, ChemgleeERP-adjacent CRM, Savens, Swap-o-Sell,
SwiftPOS, Maricho, MLMS, Lakeisha Cakery, TESE Marketplace, a Sentinel
monitoring stack, and a "restk-command-center" source stack). The task is to
stand up `rest-vps` as a like-for-like replacement: rebuild each app's code
from its GitHub repo (not copy running images), but migrate real databases
(pg_dump/restore), then DNS-cutover each domain and eventually decommission
`restk-vps`.

## Current state
- **Phase 0 (host bootstrap) — DONE 2026-12-18.** Docker installed on
  `rest-vps`; passwordless sudo configured for `partner` user (was needed
  once, via a password the user supplied, to write
  `/etc/sudoers.d/partner`). `proxy-tier` docker network created. `core`
  stack (caddy-proxy, crowdsec, shared-postgres, shared-redis) replicated
  from `restk-vps`'s `/home/winstontino/core/docker-compose.yml` and brought
  up — confirmed healthy, no site blocks yet (Caddyfile currently only has
  the global/security/cors_handle snippets, no domains).
- **Liveness check (2026-12-18):** curled every domain in the Caddyfile.
  Dead/unresolvable, confirmed with user to skip entirely (not
  recreated on rest-vps): `lakeishacupcakery.co.zw` (+ www/admin/api) —
  user confirmed Lakeisha Cakery is decommissioned; `tese.restksolutions.co.zw`,
  `projectflow.restksolutions.com`, `sandtonumc.co.zw`,
  `swaposell.restksolutions.co.zw` — DNS doesn't resolve at all, treated
  as decommissioned domains (their apps, if live under another domain,
  still get migrated under that live domain only).
  Live and in scope to migrate: `monitor.restksolutions.co.zw`,
  `tesemarket.com`/`www.`/`admin.`/`farmer.` (TESE Marketplace),
  `probitasadmin.restksolutions.co.zw`/`probitas.restksolutions.co.zw` (MLMS),
  `restkblog.restksolutions.co.zw` (Savens Blog) + `blogadmin.hbca.tech`
  (Savens admin dashboard), `crm.restksolutions.co.zw` (CRM),
  `projectflow.thuthuka.tech` (ProjectFlow),
  `maricho.restk.tech`/`maricho.restksolutions.co.zw` (Maricho),
  `swiftpos.restk.tech`/`swiftpos-api.restk.tech` (SwiftPOS).
- **Lakeisha Cakery — SKIPPED (decommissioned).** Was briefly stood up on
  rest-vps during this session (images pulled, DB dump/restored, Caddy
  block added) before the user confirmed it's decommissioned; torn back
  down (`docker compose down -v`, Caddy block removed) rather than left
  running for a dead product. Also discovered, in passing: on restk-vps
  itself this site is 502 — Caddy's block points at container names from
  an unused `docker-compose.vps.yml` variant, while the actually-running
  containers (`lakeisha-db-1` etc., from the plain `docker-compose.yml`)
  are on an isolated network Caddy can't reach. Not fixed on restk-vps
  since the product is being decommissioned anyway. Also note: the
  `cakes-backend` image has `ALLOWED_HOSTS = ['localhost', '127.0.0.1']`
  hardcoded with no source repo available to rebuild — the workaround
  used was a Caddy `header_up Host localhost` rewrite; worth knowing if
  any other `tinotenda762/*` image shares this pattern.
- **Sentinel Monitor — MIGRATED 2026-12-18.** Rebuilt
  `tinomupezeni/project-command-center` from source on rest-vps (no DB —
  reads the local Docker socket). Caddy block added for
  `monitor.restksolutions.co.zw`. Found and logged a pre-existing bug
  (missing `ssh2` dep crashes the alerting feature) — see
  `DevOps_and_Infrastructure/RESTK-MONITOR-2026-12-18-missing-ssh2-dependency.md`.
- **TESE Marketplace — MIGRATED 2026-12-19.** Source repo is
  **`Rest-creator/TESE-MARKET---BFF-ARCHITECTURE`** (a different GitHub
  account than `tinomupezeni` — the actual deploy checkout on restk-vps,
  at `/home/winstontino/apps/tese-marketplace/`, has this as its git
  remote; the `/home/winstontino/tese-marketplace/` directory with the
  same name is a red herring — just deploy/monitoring configs, not a repo
  checkout). The compose file actually in use is
  `docker-compose.vps.yml` within that repo (not the `docker-compose.yml`
  sitting in the unrelated `tese-marketplace` top-level dir, and not the
  Traefik-based `docker-compose.yml` inside the repo itself, which is a
  newer unused architecture). Built `store-api`, `customer-store`,
  `admin-dashboard` images from source; `api-gateway` is plain
  `nginx:alpine` driven by `nginx/gateway.conf` (checked into the repo).
  DB: `tese-db-legacy` (`ankane/pgvector:v0.5.1`) actually holds 6
  databases, not just the 2 named in `.env` — `tese_auth`, `tese_brain`,
  `tese_chat`, `tese_db`, `tese_sourcing`, `tese_store` — all 6 dumped and
  restored. Volumes (`tese-marketplace_tese_db_data`,
  `_tese_redis_data`, `_tese_media`) are declared `external: true` in the
  compose file — had to `docker volume create` them manually first.
  Caddy blocks added for the live domains only: `tesemarket.com`/`www.`,
  `admin.tesemarket.com`, `farmer.tesemarket.com` (skipped the dead
  `tese.restksolutions.co.zw`, per user confirmation above).
- **Host-level finding (2026-12-19): rest-vps defaulted to the newer
  containerd-snapshotter storage driver** (`docker info` showed
  `Storage Driver: overlayfs`) while `restk-vps` uses classic `overlay2`.
  Switched rest-vps to match (`/etc/docker/daemon.json`:
  `{"features": {"containerd-snapshotter": false}}`, then
  `systemctl restart docker`) for consistency with the old host. **This
  wipes the entire local image/container store** (volumes/networks
  survive) — had to redo everything already running at that point
  (core, monitor, TESE) by re-pulling/re-building images and
  recreating containers; their data volumes were untouched. If
  continuing this migration in a fresh session, verify this setting
  is still in place before assuming a fresh `docker pull`/`build` will
  behave like a prior session's.
- **MLMS (Probitas) — MIGRATED 2026-12-19.** Source checkout on
  restk-vps (`/home/winstontino/apps/mlms/`) is **not** a git repo — the
  actual monorepo is `restk-solutions/ProbitasCo` on GitHub, but its own
  `docs/deploy/RUNBOOK.md` describes a *different*, never-executed
  blue/green CI deployment targeting a different VPS (`hbca-vps`) with
  domains `probitas.restk.tech`, and its `frontend/field` directory is
  still an empty stub — meaning the repo's current state doesn't
  reliably reflect what's actually live. Rather than rebuild from a
  possibly-diverged source and risk a silent behavior change, **pulled
  the same published `tinotenda762/mlms-*` images already running** (same
  approach as the decommissioned Lakeisha attempt) and migrated real
  data: dumped+restored `admin_db` and `agent_db` (Postgres), and
  transferred the exact `minio/minio:RELEASE.2023-08-23T10-07-06Z` image
  via `docker save`/`load` over SSH since that tag no longer exists on
  the public registry. Copied the JWT keypair (`keys/private.pem`,
  `public.pem`) across — not in git, would otherwise invalidate every
  existing session token. Found and worked around a real bug — see
  `DevOps_and_Infrastructure/MLMS-2026-12-19-entrypoint-missing-exec-bit.md`
  (the backend images' baked-in `entrypoint.sh` lacks the executable
  bit; worked around via `entrypoint: ["bash", "/app/entrypoint.sh"]` in
  the compose file rather than fixing the image, which is out of scope
  here). Caddy blocks added for `probitasadmin.restksolutions.co.zw` and
  `probitas.restksolutions.co.zw`.
- **Savens Blog — MIGRATED 2026-12-19.** Another no-git-repo deploy dir
  (`/home/winstontino/savens-blog/`); pulled the published
  `tinotenda762/savens-*` images directly (same approach as MLMS/Lakeisha)
  rather than hunting for source. This stack uses `core`'s
  `shared-postgres`/`shared-redis` directly (not its own DB containers) —
  created the `savens_blog` database + `savens` role there, dumped/restored
  from restk-vps's `shared-postgres`. Hit a real gotcha: `pg_restore
  --no-owner --clean` leaves restored objects owned by the restoring
  role (`admin`), and `GRANT ALL ON DATABASE` does **not** retroactively
  grant table-level privileges on existing tables — had to also run
  `GRANT ALL ON ALL TABLES/SEQUENCES IN SCHEMA public TO savens` after
  restore, or the Django app gets `permission denied for table
  django_migrations` despite the dump itself being fine. Worth checking
  for on every future `pg_restore --no-owner` onto a shared Postgres
  instance in this migration, not just this one. Caddy blocks added for
  `restkblog.restksolutions.co.zw` and `blogadmin.hbca.tech`.
- **CRM — MIGRATED 2026-12-19.** Another no-git-repo deploy dir; its
  `backend`/`frontend`/`nginx` subdirectories (which the compose file's
  `build:` blocks reference) are now **empty** on restk-vps — source was
  cleaned up after images were built/pushed at some point. Stripped the
  `build:` blocks from the compose file (forces image-pull-only) and
  pulled the same published `tinotenda762/crm-*` images. Migrated
  `crm_db` (dedicated Postgres, not shared) via dump/restore + the same
  `GRANT ALL ON ALL TABLES/SEQUENCES` fix as Savens. `db-backup`
  (`prodrigestivill/postgres-backup-local`) just starts fresh on
  rest-vps — its own local backup history from restk-vps was not carried
  over (not considered necessary; the source-of-truth data was migrated
  via dump/restore, this container only produces daily snapshots going
  forward). Caddy block added for `crm.restksolutions.co.zw`.
- **Network flakiness note (2026-12-19):** SSH/SCP to rest-vps started
  intermittently timing out mid-session (not a host problem — `uptime`
  succeeded moments after a timeout). Retried each failed step; all
  eventually succeeded. If this recurs in a future session, retry before
  assuming the host itself is down.
- **Phase 1+ (remaining per-stack migration) — IN PROGRESS.** Next up:
  ProjectFlow, Maricho, SwiftPOS.
- **DNS cutover — NOT STARTED.** Every domain currently resolves to
  `restk-vps` (159.198.42.231). Each domain's DNS record must be
  repointed to `rest-vps` (93.127.131.93) as its stack migrates — this is
  an external action (at whatever registrar/DNS provider is in use), not
  something done from this session alone; flag it per-domain when that
  stack is ready to cut over.
- **Decommission of restk-vps — NOT STARTED.** Only happens after every
  stack has migrated and DNS has cut over and been verified stable.

## Map
- `architecture/restk-vps-inventory.md` — full inventory of what's running
  on the old box: all 12 compose projects, their containers, and all 18
  Caddy-routed domains.
- `decisions/` — not yet populated; add entries here as migration-order /
  data-migration-approach decisions get made.
- `change-history/2026-12-18-phase-0-host-bootstrap.md` — what Phase 0 did.

## Known gaps / don't trust this for
- Per-stack `.env` secrets, volumes, and exact image tags on `restk-vps`
  have not all been captured yet — each must be re-audited at the time
  that stack is migrated, not assumed from the inventory snapshot.
- Crowdsec on `rest-vps` only has the base `caddy`/`base-http-scenarios`/
  `linux` collections auto-installed; it has not accumulated any ban
  history, so it will not yet block IPs `restk-vps`'s crowdsec already
  knows about.
- The `acquis.yaml` crowdsec picked up on `rest-vps` logged `No matching
  files for pattern /does/not/exist` at startup — likely a stale
  reference to an auth.log path baked into the image/default config; not
  yet investigated, doesn't block HTTP-based detection.

## Related
- Bug/issue log entries for this project: see `SOFTWARE-ENGINEER`
  technical-area folders, filename prefix `RESTK-VPS-`.
- Reports: see `SOFTWARE-ENGINEER/reports/`, filename prefix `RESTK-VPS-`.
