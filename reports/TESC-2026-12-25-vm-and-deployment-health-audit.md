# TESC VM and Deployment Health Audit

**Date:** 2026-12-25
**Project:** TESC
**Type:** Audit
**Status:** Completed

## Summary
Reviewed the TESC codebase and deployment configuration, restored passwordless SSH key access to both `tesc-prod` (`10.50.200.35`) and `tesc-staging` (`10.50.1.37`), and audited all public HTTPS endpoints, internal HTTP ports, Docker services, database/cache health, Celery workers, backups, and host integrity. Both production and staging are up and publicly accessible (including `https://tesc-staging.zchpc.ac.zw/`), but the audit uncovered three serious open issues requiring remediation: an active cryptominer on `tesc-staging`, a silent image rollback and missing HA node on `tesc-prod` left over from the Dec 7 dual-daemon incident, and `DEBUG=True` enabled on both live backends.

## Context / Trigger
User requested reading the TESC codebase, SSHing into the TESC VM(s), and verifying that both staging and production are running with staging accessible on `tesc-staging.zchpc.ac.zw`.

## Scope
**Included:**
- Codebase review (`docker-compose*.yml`, `nginx/nginx.conf`, `scripts/bluegreen-*.sh`, `backend/core/{urls,settings}.py`, `project_docs/04` and `09`, `Project_Memory/TESC/`).
- Public HTTPS and internal HTTP probes across all four domains and legacy direct ports.
- Read-only SSH inspection of `tesc-prod` (`10.50.200.35`) and `tesc-staging` (`10.50.1.37`) after SSH key access was restored.
- Container state, image tags vs SHA markers, nginx config test, DB/Redis/migration/Celery checks, backup status, HA cluster state, and basic host process/persistence checks.

**Excluded:**
- Mutating either VM (cryptominer cleanup, image rebuilds, HA container restart, `.env` changes) — held pending explicit user approval.
- Modifying the local TESC repo checkout (`feat/hide-demo-institution-reports`, 6 uncommitted modified files in `frontend/src/pages/`).
- Authenticated end-to-end user journeys.

## Method
1. Probed DNS, public HTTPS/HTTP endpoints (`tesc.zchpc.ac.zw`, `tesc-inst.zchpc.ac.zw`, `tesc-staging.zchpc.ac.zw`, `tesc-inst-staging.zchpc.ac.zw`), static asset hashes, and `/api/academic/institutions/` (read-only).
2. Probed `http://10.50.200.35:80` with `Host:` headers and legacy ports (`8000`, `8081`, `8082`) on both VMs.
3. After the user installed `~/.ssh/id_ed25519.pub` via `ssh-copy-id`, inspected systemd Docker units, `docker ps -a`, `docker images`, git state/markers, `nginx -t`, `check_compose_colors.py`, Django `showmigrations --plan`, live DB row counts, Redis `PING`, Celery logs, backup directories, watchdog logs, Patroni/etcd health, and host CPU/cron/temp directories.

## Decisions & Findings

### Verified Healthy State
- **Public HTTPS & Staging Reachability:** All four domains return `200`, JS/CSS assets return `200`, and `/api/academic/institutions/` returns `200` with `30` institutions. HTTP redirects to HTTPS (`301`) on `tesc-staging.zchpc.ac.zw`.
  - `https://tesc.zchpc.ac.zw/` (Prod Main, blue): `index-ib48d3kx.js` (`Last-Modified: 10 Nov 2026 10:32:30 GMT`, ETag `6af2f2be-475`).
  - `https://tesc-inst.zchpc.ac.zw/` (Prod Inst, blue): `index-WK8bG7bN.js` (`Last-Modified: 11 Nov 2026 12:43:03 GMT`, ETag `6af462d7-1df`).
  - `https://tesc-staging.zchpc.ac.zw/` (Staging Main, green): `index-ib48d3kx.js` (`Last-Modified: 10 Nov 2026 10:32:30 GMT`, ETag `6af2f2be-475`).
  - `https://tesc-inst-staging.zchpc.ac.zw/` (Staging Inst, green): `index-D02zRclW.js` (`Last-Modified: 11 Nov 2026 14:53:05 GMT`, ETag `6af48151-1df`).
- **Nginx & Routing:** Direct `Host:`-header probes against `http://10.50.200.35/` match all four public endpoints identically. `docker exec tesc-main-nginx-1 nginx -t` passes and `python3 scripts/check_compose_colors.py` passes on `tesc-prod`.
- **Database, Migrations & Cache:** `tesc-main-db-1` accepts connections (`118,251` students, `30` institutions). Both `backend-blue` and `backend-green` report `0` pending migrations. `tesc-main-redis-1` returns `PONG`.
- **Celery Workers:** Both workers are up and processing tasks (`send_otp_task` succeeded `2026-12-25 09:03:53` on blue; `2026-12-18 08:24:09` on green).
- **Backups:** Daily `147M` SQL dumps (`tesc_db_backup_20261218_020001.sql` through `tesc_db_backup_20261225_020001.sql`) exist on both `tesc-prod` (`/home/user/Documents/TESC-main/backups`) and `tesc-staging` (`~/tesc_backups`).
- **Disk (`tesc-prod`):** `/` at `58%` (`68G/125G`), `/data` at `19%` (`174G/1007G`).
- **Watchdog Alerts (transient):** `~/tesc_watchdog.log` on `tesc-prod` recorded intermittent `HTTP 000` timeouts on `tesc.zchpc.ac.zw` and `tesc-staging.zchpc.ac.zw` between `2026-12-25T09:45:27Z` and `2026-12-25T10:50:25Z`; endpoints have been reachable since.
- **Disk (`tesc-staging`):** `/` (`/dev/xvda3`) is at `87%` (`103G/125G`, `17G` free).

### Issues Discovered (logged separately)
1. **Critical — Active cryptominer on `tesc-staging`:** See `DevOps_and_Infrastructure/TESC-2026-12-25-staging-vm-cryptominer-compromise.md`.
2. **High — Silent image rollback (`fb2ad45`/`4b2edec` vs `c92dae1`/`9a6636d`), missing `tesc-ha-db`/`tesc-etcd` on `tesc-prod`, and missing `RequiresMountsFor` drop-in:** See `DevOps_and_Infrastructure/TESC-2026-12-25-prod-dual-daemon-rollback-and-ha-node-missing.md`.
3. **High — `DEBUG=True` enabled on both `backend-blue` and `backend-green`:** See `DevOps_and_Infrastructure/TESC-2026-12-25-prod-django-debug-enabled.md`.

### Additional Observations
- Legacy pre-blue-green containers (`fcf6985`) remain running and exposed on ports `8000`, `8081`, `8082` on both `tesc-prod` and `tesc-staging`, and Redis is exposed on `0.0.0.0:6379` on both hosts (previously logged in `TESC-2026-11-05-redis-exposed-no-auth-and-stale-pre-bluegreen-stack.md`).
- Local workspace `/home/shadowe/Projects/TESC` is on `feat/hide-demo-institution-reports` (5 commits ahead of `origin/tesc-vm`) with 6 modified files in `frontend/src/pages/` and untracked `frontend/src/components/common/` and `.sha_green`.

## Changes Made
No changes were made to `tesc-prod`, `tesc-staging`, or `/home/shadowe/Projects/TESC`. Added documentation in `SOFTWARE-ENGINEER`:
- `DevOps_and_Infrastructure/TESC-2026-12-25-staging-vm-cryptominer-compromise.md`
- `DevOps_and_Infrastructure/TESC-2026-12-25-prod-dual-daemon-rollback-and-ha-node-missing.md`
- `DevOps_and_Infrastructure/TESC-2026-12-25-prod-django-debug-enabled.md`
- `Project_Memory/TESC/MAIN.md` (refreshed stale architecture/deployment state)
- `Project_Memory/TESC/architecture/system-architecture.md` (refreshed stale environment topology)

## Verification
- Public HTTPS probes (`curl`): all 4 domains `200`, assets `200`, `/api/academic/institutions/` `200` (`30` institutions).
- Direct internal HTTP probes (`10.50.200.35:80` with `Host:` headers): matched all 4 public ETags/sizes.
- SSH inspection succeeded passwordlessly on both `tesc-prod` and `tesc-staging` after key installation.
- `nginx -t`: OK; `check_compose_colors.py`: passed; `showmigrations --plan`: `0` pending on blue and green; `pg_isready`: accepting connections; `redis-cli ping`: `PONG`.

## Follow-ups / Deferred
Await user direction on executing remediation in priority order:
1. Incident response on `tesc-staging`: remove malicious crontab entries, kill PID `815`, clean `/var/tmp/*`, audit entry vector, rotate credentials, and lock down Redis (`0.0.0.0:6379`).
2. `tesc-prod` recovery: rebuild/deploy `c92dae1` under snap Docker, recreate `tesc-etcd`/`tesc-ha-db`, install `RequiresMountsFor` systemd drop-in, and add image-SHA + HA checks to `tesc_watchdog.sh`.
3. Security hardening: set `DEBUG=False` in `tesc-prod` `.env` and roll both colors with a `settings.DEBUG is False` gate in deploy/cutover scripts.
4. Investigate `tesc-staging` disk usage (`87%`) and the `2026-12-25 09:45Z–10:50Z` watchdog `HTTP 000` window.

## References
- `DevOps_and_Infrastructure/TESC-2026-12-25-staging-vm-cryptominer-compromise.md`
- `DevOps_and_Infrastructure/TESC-2026-12-25-prod-dual-daemon-rollback-and-ha-node-missing.md`
- `DevOps_and_Infrastructure/TESC-2026-12-25-prod-django-debug-enabled.md`
- `DevOps_and_Infrastructure/TESC-2026-12-07-prod-docker-mount-race-and-dual-daemon.md`
- `DevOps_and_Infrastructure/TESC-2026-11-05-redis-exposed-no-auth-and-stale-pre-bluegreen-stack.md`
- `reports/TESC-2026-11-24-ha-database-cluster-implementation-report.md`

---

**Completed By:** Antigravity
**Duration:** ~15 minutes
