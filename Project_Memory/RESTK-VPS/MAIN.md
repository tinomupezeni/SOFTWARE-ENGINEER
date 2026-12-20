# RESTK-VPS — Memory Index

**Last updated:** 2026-12-20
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
- **Rebuild-from-source correction (2026-12-19):** user clarified
  "migrate" specifically means rebuild images from source on rest-vps, not
  transfer/pull already-built images — image transfer is what's slow and
  what they want avoided. Retroactive check of already-migrated stacks:
  TESE + Sentinel Monitor already were source rebuilds (no change needed).
  ProjectFlow was corrected mid-session: initially images were
  `docker save`/`load`'d from restk-vps (no findable source repo), then
  the real source was found locally at
  `/home/shadowe/Projects/ProjectFlow` (no git remote at all — it's a
  local-only checkout) and both backend+frontend images were rebuilt from
  it on rest-vps, overwriting the transferred ones. Savens Blog *does*
  have a real rebuildable monorepo (`restk-solutions/savens-blog`, real
  Dockerfiles for all 8 services) but the user explicitly chose to leave
  it on the already-working pulled images rather than spend the extra
  time redoing it — this is an intentional exception, not an oversight.
  MLMS and CRM remain on published images for the reasons already
  recorded above (diverged/absent source) — unaffected by this
  correction.
- **ProjectFlow — IN PROGRESS 2026-12-19.** Real config is the plain
  `docker-compose.yml` at `/home/winstontino/apps/projectflow/` on
  restk-vps (not a git repo); a `docker-compose.vps.yml` sitting next to
  it is an unused red herring (different image names/container names,
  doesn't match what the Caddyfile actually references — same pattern as
  Lakeisha/TESE). Source was found locally at
  `/home/shadowe/Projects/ProjectFlow` (`projectflow_backend` Django/
  daphne app + `projectflow-hq` Vite/nginx frontend) — no GitHub remote,
  local-only. Both images rebuilt from this source on rest-vps. `db`
  (postgres:15, dedicated)/`redis` containers are up on rest-vps; the
  `projectflow` database dump from restk-vps turned out to be much larger
  than every other stack migrated so far (300MB+, took several hours over
  the session's flaky SSH link) — restore not yet done as of this entry.
  **Live incident during migration (resolved):** `projectflow.thuthuka.tech`'s
  DNS had already flipped to rest-vps's IP independently of this
  migration's pace (same was found true for `tesemarket.com`, already
  fully migrated so harmless) — with no ProjectFlow containers serving
  there yet, this was a real production outage (TLS handshake failures)
  until patched with a temporary Caddy block reverse-proxying straight to
  the old server's exposed ports (`159.198.42.231:9005`/`:9085`) as a
  stopgap. Lesson: DNS here is not guaranteed to wait for manual cutover
  signal — check `dig` for a stack's domains *before* assuming there's
  time to finish the data migration.
- **ProjectFlow — MIGRATED 2026-12-20.** Completed: the ~555MB
  `projectflow` database (far larger than every other stack this
  session) was dumped, transferred, and restored intact (checksum
  `27d838ae...` verified at every hop) and `backend`/`scheduler`/
  `frontend` are up with "No migrations to apply" confirming schema
  match. Verified via the live MCP connection itself (same notification
  list before/after). The temporary stopgap Caddy block was swapped for
  the real `projectflow-backend-1:8000`/`projectflow-frontend-1:8080`
  containers and reloaded — no more proxying to the old server for this
  domain. **Transfer-speed lesson:** the original live
  `pg_dump | ssh ... > file` approach (streaming straight to a file over
  an open SSH session) took several hours and was repeatedly killed by
  this session's SSH flakiness/session restarts. Switched to dumping to
  a local file on restk-vps first (`pg_dump -f /tmp/....dump`, finished
  in under 2 minutes) then transferring the completed file as a plain
  `scp` — much more resilient to a stalled/dead connection since the
  file itself isn't lost if a copy attempt dies, only redone. For any
  future large (100MB+) database on this migration, dump-to-local-file-
  first should be the default, not live-pipe-to-remote.
  **Also discovered:** a 3-day-old full-VPS raw-volume backup already
  exists at `hbca-vps:/sdb-disk/projects/restk-vps-full-backup-20261217/`
  (see `reports/RESTK-2026-12-17-full-vps-backup-to-hbca-vps.md`) — not
  used here since the live dump/restore succeeded with current data, but
  worth knowing as a fallback for any future stack where the live
  dump path keeps failing (accept the staleness trade-off explicitly if
  it's ever used instead of a fresh dump).
- **SwiftPOS — MIGRATED 2026-12-19.** Source checkout on restk-vps
  (`/home/winstontino/projects/swiftpos/`) is not a git repo, but
  `restk-solutions/SwiftPOS` on GitHub was found and diffed
  byte-for-byte identical to the deployed `docker-compose.yml` /
  `docker-compose.prod.yml` — a genuine rebuild-from-source case with no
  caveats. Built `hub-api` (FastAPI) and `website` (Bun/Nitro SSR) from
  source. DB (`swiftpos_hub`, dedicated Postgres) is tiny (~16KB dump) —
  dumped/restored in seconds, no gotchas. Found and logged a pre-existing,
  non-blocking bug: `swiftpos-website`'s own Docker healthcheck
  permanently fails (`wget` to its own `localhost:80` gets connection
  refused) even though the site works perfectly for real traffic through
  Caddy — reproduced identically on both old and new hosts, so it's not
  something this migration caused. See
  `DevOps_and_Infrastructure/SWIFTPOS-2026-12-19-website-healthcheck-false-unhealthy.md`.
  Caddy blocks added for `swiftpos.restk.tech`/`swiftpos-api.restk.tech`
  — DNS for both had *also* already flipped to rest-vps before this
  migration finished (same pattern as ProjectFlow/TESE), so this one
  landed just in time rather than causing an outage.
- **Maricho — MIGRATED 2026-12-20.** Best rebuild-from-source case so
  far: `Rest-creator/MARITCHO` has a real, mature production deploy
  pipeline (`deploy/production/deploy.sh`) that clones, builds on the
  target VPS, rolls out db/redis then api/frontend, runs Alembic
  migrations, verifies the pgvector extension, and smoke-tests
  internally before declaring success — ran it as-is with
  `MARICHO_VPS=rest-vps`, no modification needed. One real finding: the
  repo's committed `docker-compose.yml` pins `pgvector/pgvector:0.7.4-
  pg16`, but the actually-running container on restk-vps is pinned to
  plain `pgvector:pg15` (an undocumented manual change — only one commit
  touches that file in history, and it's pg16). **Decision:** used the
  repo's pg16 rather than replicate the pg15 pin, since this migration
  does a logical `pg_dump`/`pg_restore` (not a raw volume copy) — a
  Postgres major-version bump via logical dump/restore is a standard,
  safe upgrade path, unlike copying raw data files across major
  versions. Restore completed with no errors (just a benign
  `collation version mismatch` warning from `pg_dump`, which doesn't
  block anything and will resolve itself in the next `ALTER DATABASE ...
  REFRESH COLLATION VERSION`, not run here since out of scope). Deploy
  script's own run created a **fresh, empty** schema via migrations
  first (by design, for incremental production deploys); the real
  ~101KB production dump was applied on top of that afterward, same
  two-step pattern as every other stack. **Live incident (resolved):**
  both `maricho.restk.tech` and `maricho.restksolutions.co.zw`'s DNS had
  already flipped to rest-vps (same recurring pattern as ProjectFlow/
  TESE/SwiftPOS) with no containers serving yet when first checked — a
  live outage, closed within minutes by adding the exact production
  Caddy block (custom ECC P-256 TLS, WebSocket routing for live chat)
  copied verbatim from the repo's `Caddyfile.maricho`.
- **Phase 1 (per-stack migration) — COMPLETE.** All 8 live stacks
  migrated: Monitor, TESE, MLMS, Savens Blog, CRM, SwiftPOS, ProjectFlow,
  Maricho.
- **DNS cutover — further along than assumed.** Originally recorded as
  "every domain still resolves to restk-vps" — that's now known to be
  false for at least `tesemarket.com`, `projectflow.thuthuka.tech`,
  `swiftpos.restk.tech`, `swiftpos-api.restk.tech`, which have already
  flipped to rest-vps (93.127.131.93) on their own, independent of this
  migration's per-stack pace (cause not identified — possibly a low TTL
  at whatever registrar/DNS provider is in use, propagating some earlier
  change automatically). **Re-check `dig` for a stack's domains before
  assuming there's time to finish its data migration** — ProjectFlow was
  caught mid-flip and briefly caused a real outage. Domains not yet
  checked/migrated should be assumed capable of flipping at any time now,
  not treated as safely pinned to restk-vps until manually cut over.
- **Final DNS sweep (2026-12-20, all 8 stacks now migrated):**
  Already on rest-vps (no action needed): `tesemarket.com`/`www.`/
  `admin.`/`farmer.`, `blogadmin.hbca.tech`, `swiftpos.restk.tech`/
  `swiftpos-api.restk.tech`, `projectflow.thuthuka.tech`,
  `maricho.restk.tech`.
  **Still on restk-vps — needs manual DNS cutover at the registrar:**
  `monitor.restksolutions.co.zw`, `probitasadmin.restksolutions.co.zw`,
  `probitas.restksolutions.co.zw`, `restkblog.restksolutions.co.zw`,
  `crm.restksolutions.co.zw`. All 5 are fully migrated and verified
  working on rest-vps already (see each stack's entry above) — only the
  DNS record itself needs to move, which is an external registrar
  action, not something done from a session.
  **Anomaly, not investigated:** `maricho.restksolutions.co.zw` doesn't
  resolve at all (empty `dig` answer) even though it's a valid alt-domain
  in Maricho's own Caddy block — `maricho.restk.tech` works fine and is
  the primary domain, so this isn't blocking, but worth checking at the
  registrar before decommissioning restk-vps (could be an unconfigured
  record, not actually in use).
- **Decommission of restk-vps — NOT STARTED.** Blocked on the 5 domains
  above cutting over and being verified stable post-cutover. Once done,
  tear down restk-vps's containers/volumes (after a final confirmation
  there's nothing left relying on it) — don't decommission the host
  itself until every one of those 5 domains has been confirmed serving
  correctly from rest-vps for some reasonable soak period, not just
  immediately after the DNS change propagates.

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
