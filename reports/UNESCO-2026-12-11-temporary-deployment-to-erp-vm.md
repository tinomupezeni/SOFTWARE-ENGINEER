# Temporary Deployment of UNESCO Zimbabwe Website to erp-vm

**Date:** 2026-12-11
**Project:** UNESCO
**Type:** Deployment
**Status:** Completed

## Summary
Temporarily deployed the UNESCO Zimbabwe Laravel + MySQL Docker stack (`unesco-country/`) to `erp-vm` (`10.50.14.12`) on port `8080` after both previously configured deployment VMs (`10.50.1.44` and `10.50.100.93`) were found unreachable.

## Context / Trigger
The user asked to check which VM the UNESCO website was deployed on, verify whether it was still up, and — once the previous VMs proved unreachable — assess whether `erp-vm` (`10.50.14.12`) had capacity and deploy the website there temporarily.

## Scope
- **Included:**
  - Checking existing repo docs and deployment scripts for VM targets.
  - Verifying reachability of `10.50.1.44` and `10.50.100.93` vs. `10.50.x.x` subnet routing.
  - Auditing `erp-vm` (`10.50.14.12`) CPU, RAM, disk, running containers, and listening ports.
  - Cloning `UNESCO` to `/home/user/unesco-country` on `erp-vm`, configuring `.env` and `docker-compose.override.yml`, building Docker/Composer/Vite assets, running migrations, and verifying live HTTP endpoints.
- **Excluded:**
  - Modifying `deploy.sh` or `deploy.ps1` in the `UNESCO` git repo (since `erp-vm` is a temporary host).
  - Running `php artisan db:seed` (left clean pending user confirmation of admin credentials/content).
  - Reverse proxy / domain / TLS setup (direct HTTP on port `8080` for temporary hosting).

## Method
1. Verified `10.50.x.x` subnet reachability from the local network (`10.50.1.37` responded in ~2 ms) to distinguish a dead VM from a local routing/VPN issue.
2. Audited `erp-vm` resources (4 vCPUs, 6.7 GiB RAM free, 40 GB disk free) and port map (`8000` in use by `zchpc_api`; `8080` and `3306` free).
3. Used a host-local `docker-compose.override.yml` with `!override` (Docker Compose v5.7.2) so `unesco-app` binds `0.0.0.0:8080->8000/tcp` without colliding with `zchpc_api`, and `unesco-mysql` binds `127.0.0.1:3306->3306/tcp` instead of `0.0.0.0:3306`.
4. Built PHP 8.4 image, ran `composer install --optimize-autoloader`, built Vite assets via `--profile dev run --rm --no-deps node`, started MySQL + app, and verified HTTP 200 on live endpoints.

## Decisions & Findings
- **Legacy VMs down:** Both `user@10.50.1.44` (`deploy.sh`, updated 2026-07-22) and `dns@10.50.100.93` (`deploy.ps1`, 2026-07-16) returned `No route to host` / `Destination Host Unreachable`, while other `10.50.x.x` hosts were reachable.
- **Port conflict avoided:** `zchpc_api` occupies port `8000` on `erp-vm`, so UNESCO was placed on port `8080` via `docker-compose.override.yml` (`!override`).
- **MySQL cold-start healthcheck timing:** `unesco-mysql` (`mysql:8.0`) took ~80s for first-time InnoDB/data directory initialization, exceeding the 50s (`10s * 5`) healthcheck window in `docker-compose.yml` (no `start_period`). Once initialization completed, `unesco-mysql` became healthy and `docker compose up -d --wait` started `unesco-app` cleanly.

## Changes Made
- **On `erp-vm` (`10.50.14.12`):**
  - Cloned `https://github.com/tinomupezeni/UNESCO.git` (`main`) to `/home/user/unesco-country`.
  - Created `/home/user/unesco-country/unesco-country/.env` (`APP_NAME="UNESCO Zimbabwe"`, `APP_ENV=production`, `APP_DEBUG=false`, `APP_URL=http://10.50.14.12:8080`, generated `APP_KEY`).
  - Created `/home/user/unesco-country/unesco-country/docker-compose.override.yml` overriding ports to `8080:8000` (app) and `127.0.0.1:3306:3306` (mysql).
  - Started `unesco-mysql` and `unesco-app` containers; ran all Laravel migrations and cached config/routes/views.
- **In `SOFTWARE-ENGINEER`:**
  - Created `Project_Memory/UNESCO/MAIN.md`.
  - Created this report.

## Verification
- `docker ps` on `erp-vm`: `unesco-app` (`0.0.0.0:8080->8000/tcp`) Up, `unesco-mysql` (`127.0.0.1:3306->3306/tcp`) Up (healthy); all pre-existing `zchpc_*`, `erp-staging-*`, and `tesc-etcd` containers remain healthy.
- External HTTP checks from workstation:
  - `GET http://10.50.14.12:8080/` → `HTTP 302` → `http://10.50.14.12:8080/en`
  - `GET http://10.50.14.12:8080/en` → `HTTP 200` (`UNESCO Zimbabwe - Building Peace Through Cooperation`)
  - `GET http://10.50.14.12:8080/fr` → `HTTP 200`
  - `GET http://10.50.14.12:8080/admin/login` → `HTTP 200`
  - `GET http://10.50.14.12:8080/build/assets/app-CMQJJPml.css` → `HTTP 200`

## Follow-ups / Deferred
- Seed or create an admin user (`php artisan db:seed` or Filament user creation) if `/admin` login is needed on this temporary instance.
- Migrate off `erp-vm` once a dedicated VM is provisioned, and update `unesco-country/deploy.sh` + `deploy.ps1` accordingly.
- Consider adding `start_period: 60s` to the `mysql` healthcheck in `unesco-country/docker-compose.yml`.

## References
- `/home/shadowe/Projects/UNESCO/unesco-country/docker-compose.yml`
- `/home/shadowe/Projects/UNESCO/unesco-country/deploy.sh`
- `Project_Memory/UNESCO/MAIN.md`

---

**Completed By:** Antigravity
**Duration:** ~20 minutes
