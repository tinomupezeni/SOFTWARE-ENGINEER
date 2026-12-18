# restk-vps inventory (snapshot 2026-12-18)

Source: `ssh restk-vps "docker ps -a"` + `docker-compose.yml`/Caddyfile reads.
This is a point-in-time snapshot, re-verify against the live box before
migrating each stack.

## Compose projects (docker-compose project name -> what it is)
- `core` — shared infra: caddy-proxy (reverse proxy + TLS), crowdsec,
  shared-postgres, shared-redis. Network: `proxy-tier` (external, shared by
  every other project that needs Caddy to reach it).
- `projectflow` — ProjectFlow app itself (frontend, backend, scheduler, db,
  redis). Domains: `projectflow.restksolutions.com`,
  `projectflow.thuthuka.tech`.
- `crm` — CRM app (nginx, backend, celery worker/beat, db w/ pgbouncer +
  local backup container, redis). Domain: `crm.restksolutions.co.zw`.
- `savens-prod` — Savens suite (frontend, admin, rec, analytics, backend,
  resume, notifications, celery beat/worker, postgrest). No domain seen yet
  in Caddyfile excerpt read so far — re-check full Caddyfile.
- `swaposell` — Swap-o-Sell (backend, db, frontend, admin). Domain:
  `swaposell.restksolutions.co.zw`.
- `swiftpos` — SwiftPOS (website, hub-api, postgres). Domains:
  `swiftpos.restk.tech`, `swiftpos-api.restk.tech`.
- `maricho-production` — Maricho (frontend, api, db w/ pgvector, redis).
  Domain: `maricho.restk.tech`, `maricho.restksolutions.co.zw`.
- `mlms` — MLMS (agent/admin api + worker + beat + frontend x2, rabbitmq,
  minio, two postgres dbs, redis). No domain confirmed yet in the Caddyfile
  excerpt read so far — re-check.
- `lakeisha` — Lakeisha Cakery (frontend, admin-frontend, backend, db).
  Domains: `lakeishacupcakery.co.zw`, `www.lakeishacupcakery.co.zw`,
  `admin.lakeishacupcakery.co.zw`, `api.lakeishacupcakery.co.zw`.
- `tese-marketplace` — TESE Marketplace (api-gateway, customer-store,
  store-api, admin-dashboard, db-legacy w/ pgvector, redis). Domains:
  `tese.restksolutions.co.zw`, `tesemarket.com`, `www.tesemarket.com`,
  `admin.tesemarket.com`, `farmer.tesemarket.com`.
- `monitor` — Sentinel monitoring stack (restk-command-center, sentinel
  health/controller/agent containers). Domain:
  `monitor.restksolutions.co.zw`.
- `source` — `restk-command-center` build source (same container as
  `monitor`'s? — needs disambiguation at migration time).

## Other Caddy-routed domains not yet matched to a compose project
From the Caddyfile (only partially read — 290 lines total, ~18 domain
blocks): `probitasadmin.restksolutions.co.zw`, `probitas.restksolutions.co.zw`,
`restkblog.restksolutions.co.zw`, `blogadmin.hbca.tech`,
`sandtonumc.co.zw`/`www.sandtonumc.co.zw`. These likely belong to
`frugal-core`/`FRUGAL_CORE`/`restk-hub`/`savens-blog` compose projects seen
under `/home/winstontino/` but not yet cross-referenced against running
containers — do this before migrating them.

## Coolify
`coolify`, `coolify-db`, `coolify-redis`, `coolify-realtime` are also
running on restk-vps — a separate self-hosted PaaS, not yet established
whether anything in the 18-domain list is actually managed through it
rather than the static Caddyfile. Check before assuming the Caddyfile is
the complete routing picture.

## Full per-domain Caddy routing — NOT YET FULLY CAPTURED
Only the first ~100 lines of the 290-line Caddyfile were read in this
session. Read the rest before finalizing migration order or writing
rest-vps's Caddyfile site blocks.
