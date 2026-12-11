# UNESCO — Memory Index

**Last updated:** 2026-12-11
**Project repo:** `/home/shadowe/Projects/UNESCO` (`https://github.com/tinomupezeni/UNESCO.git`)
**One-line what-it-is:** Multilingual Laravel 11+ / Filament CMS website for the UNESCO Zimbabwe country office (`unesco-country/`).

Read this file first, every session, before touching the codebase. It
should be enough to understand what the project is and why it's built the
way it is without reading source. If something here is stale or wrong,
fix it in the same session you notice — don't leave it for later.

## What this project is
A redesign of the UNESCO country-specific website (UNESCO Zimbabwe) built with Laravel, Blade, Tailwind CSS, Vite, Filament admin, and MySQL 8.0, packaged via Docker Compose in `unesco-country/`.

## Current state
- **Temporarily deployed on `erp-vm` (`10.50.14.12`)** at `/home/user/unesco-country/unesco-country`, publicly fronted via Nginx HTTPS at **`https://unesco.zchpc.ac.zw`** (upstream `http://10.50.14.12:8080`, `APP_URL=https://unesco.zchpc.ac.zw`).
- Uses `docker-compose.override.yml` on `erp-vm` (`!override`) to publish `8080:8000` (avoiding `zchpc_api` on `8000`) and bind MySQL to `127.0.0.1:3306:3306`.
- Previous deployment targets (`user@10.50.1.44` in `deploy.sh` and `dns@10.50.100.93` in `deploy.ps1`) were unreachable (`No route to host`) as of 2026-12-11.
- Database migrations ran cleanly on a fresh MySQL volume; `DatabaseSeeder` has **not** yet been run (no seeded admin user yet unless created/seeded).

## Map
- `architecture/` — (not yet populated)
- `decisions/` — (not yet populated)
- `implementation/` — (not yet populated)
- `prompts/` — (not yet populated)
- `change-history/` — (not yet populated)

## Known gaps / don't trust this for
- `unesco-country/deploy.sh` and `unesco-country/deploy.ps1` still point to the unreachable legacy IPs (`10.50.1.44` and `10.50.100.93`); `erp-vm` is a temporary host.
- `unesco-country/docker-compose.yml` MySQL healthcheck lacks `start_period`, causing cold MySQL 8.0 init (>50s) to trip `unhealthy` on first `docker compose up -d --wait`.
- No domain / TLS / reverse proxy is wired on `erp-vm` (direct HTTP on port `8080`).

## Related
- Bug/issue log entries for this project: see `SOFTWARE-ENGINEER` technical-area folders, filename prefix `UNESCO-`.
- Reports: see `SOFTWARE-ENGINEER/reports/`, filename prefix `UNESCO-`.
  - `reports/UNESCO-2026-12-11-temporary-deployment-to-erp-vm.md`
