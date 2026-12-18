# RESTK-VPS — Memory Index

**Last updated:** 2026-12-18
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
- **Phase 1+ (remaining per-stack migration) — IN PROGRESS.** Migrating
  sequentially through the "live and in scope" list above.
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
