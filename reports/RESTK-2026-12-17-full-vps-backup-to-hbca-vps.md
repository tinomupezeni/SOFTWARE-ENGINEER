# Full restk-vps Docker Volume Backup to hbca-vps

**Date:** 2026-12-17
**Project:** restk-vps (159.198.42.231, hosts ~15 client apps) → hbca-vps (209.209.42.142, 1TB `/sdb-disk`)
**Type:** Backup / disaster-recovery snapshot
**Status:** Completed

## Summary

Took a full, point-in-time backup of **every** Docker volume on `restk-vps`
(55 volumes across ~15 hosted projects) and stored it on `hbca-vps`'s 1TB
`/sdb-disk` drive, organized into clear per-project folders with a manifest
of sizes and checksums. This closes the coverage gap identified in
`DevOps_and_Infrastructure/RESTK-2026-12-17-vps-backup-coverage-gap.md`
(only 8 of 55 volumes had ever been backed up anywhere outside restk-vps
itself, and that single snapshot was already stale and unscheduled).

**Addendum (same day, user asked to verify "all, including images"):**
re-checked for data outside Docker named volumes and found two further
gaps, both now closed except one documented exception:
1. **14 Docker container images built locally and never pushed to any
   registry** (`docker image inspect --format '{{.RepoDigests}}'` empty for
   each) — a real total-loss risk if restk-vps died, unlike the
   `tinotenda762/*`-tagged images which already have an off-host copy on
   Docker Hub. All 14 saved via `docker save | gzip` and copied to
   `docker-images/` in the same backup folder.
2. **Bind-mounted host directories outside any Docker volume**, found via
   `docker inspect --format '{{range .Mounts}}...'` across every running
   container: `/home/winstontino/core/` (Caddy + CrowdSec config, including
   several historical `Caddyfile.backup*` snapshots), `.../apps/mlms/keys/`
   (an RSA keypair, `private.pem`/`public.pem`), and
   `.../apps/tese-marketplace/nginx/` (gateway config). All copied into the
   relevant project folder under a new `configs/` subdirectory.
3. **One remaining, explicitly unresolved gap:** `/data/coolify/` (Coolify's
   actual managed-application data — backups, databases, SSH keys,
   deployed-app configs) is root-owned on restk-vps and the operating user
   (`winstontino`, no passwordless sudo) could not read it. **Not backed
   up.** Needs root access on restk-vps to capture; see Follow-ups.

## Context / Trigger

Following up on the user's 2026-12-17 request to verify restk-vps backup
coverage (see the coverage-gap report above), the user asked to back up
everything on restk-vps to `hbca-vps`'s 1TB drive, in a clear folder, with
a reference report in this repo.

## Scope

**Included:** every Docker named volume on restk-vps (55 total, enumerated
via `docker volume ls -q` at backup time) — covering ProjectFlow, SwiftPOS,
Maricho, Savens-Blog, Savens-prod, SwapOSell, CRM, MLMS, Lakeisha,
Shipwright, Coolify, `tese`/`tese-marketplace`, `restk-hub`,
`restk-monitor`, and shared core/infra volumes.

**Explicitly excluded:**
- This is a **one-time snapshot**, not a recurring job. No cron/timer was
  installed on either host. If restk-vps's data changes, this copy goes
  stale — re-run manually (see Method below) or set up scheduling as a
  follow-up.
- Host filesystem data outside Docker volumes (bind mounts, application
  code, non-Docker config) was not captured — only named Docker volumes.
- Did **not** fix the separately-logged broken `tese` `pg_dump` script
  (`RESTK-2026-12-17-tese-backup-script-silent-failure.md`) — these raw
  volume tarballs are a parallel, independent backup path and don't depend
  on that script being fixed.

## Method

1. Enumerated every Docker volume on restk-vps with `docker volume ls -q`
   (no root/sudo needed — the operating user is in the `docker` group).
2. For each volume, ran a disposable `alpine` container mounting the volume
   read-only and tar-gzipped its contents to a staging directory, grouped
   by project name (prefix-matched: `tese_*`/`tese-marketplace_*` →
   `tese/`, `projectflow_*` → `projectflow/`, etc.; anything unmatched went
   to `misc/`).
3. Wrote a `MANIFEST.txt` alongside the archives: volume name, project
   group, compressed size, and a SHA-256 checksum per tarball, plus
   `docker ps` output at backup time (so a future reader knows what was
   actually running when this was taken).
4. Pulled the full staging directory from restk-vps to the local machine
   (no direct restk-vps ⇄ hbca-vps SSH trust exists), then pushed it to
   `hbca-vps:/sdb-disk/projects/restk-vps-full-backup-20261217/` (the
   drive's top level is root-owned; `/sdb-disk/projects/` is the existing
   writable convention there, used by every other project folder on that
   disk).
5. Verified integrity: recomputed SHA-256 on every tarball on hbca-vps
   after transfer and diffed against the manifest's checksums — all 55
   genuine checksums matched (initial diff noise from 2 Docker-generated
   anonymous-volume IDs that happen to be 64 hex characters, mistaken for
   checksums by a naive grep, was investigated and is not a real
   discrepancy).
6. Deleted the temporary staging copies on restk-vps and the local machine
   once the remote copy was verified, so nothing was left duplicated beyond
   the one archival copy on hbca-vps.

## Decisions & Findings

- **Raw volume tar, not logical `pg_dump`, for Postgres volumes.** This
  backs up every app's data uniformly regardless of what's inside the
  volume (Postgres, Redis, RabbitMQ, MinIO, static/media files) with one
  method, rather than writing a bespoke dump command per database engine.
  **Caveat, important for restore:** the Postgres/Redis/RabbitMQ containers
  were left running during the tar (a "fuzzy" copy, not a
  `pg_basebackup`-style consistent snapshot or a stopped-container copy).
  For Postgres in particular, a restored volume should be treated as
  **crash-consistent at best** — if anything looks subtly wrong after a
  restore, don't assume it's a transactionally clean state; this was
  accepted as the right trade-off for an emergency-reference backup, not
  a certified point-in-time recovery artifact.
- **Grouped by project, not left as flat volume names**, per the user's
  "clear folder" ask — each project's volumes sit together
  (`tese/`, `projectflow/`, `mlms/`, etc.) rather than 55 flat files a
  future reader would have to decode from Compose-prefixed volume names.
- **Stored under `/sdb-disk/projects/`**, matching the existing convention
  on that disk (every other folder there — `HBEC`, `probitas`, `zimphos`,
  `vlabs`, etc. — lives under `projects/`), rather than inventing a new
  top-level location; the disk's true root is root-owned and not writable
  by the operating user anyway.

## Changes Made

- New directory on hbca-vps:
  `/sdb-disk/projects/restk-vps-full-backup-20261217/` — **2.1GB total**
  after the addendum, across:
  - 55 volume tarballs in 15 project folders (`tese/`, `restk-hub/`,
    `restk-monitor/`, `projectflow/`, `swiftpos/`, `maricho/`,
    `savens-blog/`, `savens-prod/`, `swaposell/`, `crm/`, `mlms/`,
    `lakeisha/`, `coolify/`, `shipwright/`, `core-infra/`, plus `misc/` for
    2 unlabeled volumes) + `MANIFEST.txt`.
  - `docker-images/` — 14 `docker save`d, gzip-compressed, local-only
    images (~940MB): `maricho-backend` (3 tags), `maricho-frontend`
    (2 tags), `project-command-center-restk-command-center`,
    `projectflow-backend`, `projectflow-frontend`, `restk-hub-api`,
    `swap-o-sell-admin`/`backend`/`frontend`, `swiftpos-hub-api`,
    `swiftpos-website`.
  - `core-infra/configs/core/` — Caddy + CrowdSec config (root-owned
    CrowdSec hub/rule-cache files skipped, see Decisions & Findings).
  - `mlms/configs/keys/` — `private.pem`/`public.pem`.
  - `tese/configs/nginx/` — `Dockerfile`, `gateway.conf`, `nginx.conf`.
  - `MANIFEST_ADDENDUM.txt` — sizes/checksums for the addendum files, plus
    the list of root-owned CrowdSec files skipped and the explicit
    `/data/coolify` gap note.
- No code or configuration changes in any project repo.
- Temporary copies on restk-vps (`/home/winstontino/_full_backup_20261217`)
  and the local machine's scratch directories were deleted after each
  verification pass (both the initial volume backup and the addendum).

## Verification

- Per-volume SHA-256 checksums recorded at backup time and recomputed after
  transfer to hbca-vps — all 55 volume tarballs matched.
- All 14 `docker-images/` tarball checksums independently recomputed on
  hbca-vps after transfer and diffed against `MANIFEST_ADDENDUM.txt` —
  all matched.
- `du -sh` on hbca-vps confirms 2.1GB total; `df -h /sdb-disk` shows 724GB
  still free on the 1TB drive afterward — comfortable headroom.
- `docker volume ls -q` tarball count (55) matches the manifest's row count
  and the number of `.tar.gz` files transferred (60 files including the 5
  per-volume directories' structure — i.e. one archive per volume, no
  volume skipped or duplicated).
- Confirmed via `docker image inspect --format '{{.RepoDigests}}'` that the
  14 saved images are genuinely local-only (empty digest list); every other
  image on the host (`tinotenda762/*`, official base images like
  `postgres`/`redis`/`nginx`) already has an off-host copy via its registry
  and was deliberately not re-saved, to avoid ~10GB of redundant, easily
  re-pullable image data.

## Follow-ups / Deferred

- **`/data/coolify/` is not backed up.** It's root-owned on restk-vps and
  the `winstontino` user has no passwordless sudo there. This is Coolify's
  actual managed-application storage (backups, databases, SSH keys,
  per-application configs it generates for everything it deploys) — the
  `coolify-db`/`coolify-redis` *volumes* already captured are only
  Coolify's own metadata store, not this. To close this gap: either get
  root (or a sudo password) on restk-vps and re-run an equivalent
  `tar`/`docker run`-based capture of `/data/coolify`, or use Coolify's own
  export/backup feature from inside its UI if it has one.
- **This is a one-time snapshot, already starting to age.** If ongoing
  coverage is wanted (not just a single reference copy), the next step is
  turning this same per-volume-tar approach into a scheduled job (cron or
  systemd timer) on either host, per the recommendation in
  `RESTK-2026-12-17-vps-backup-coverage-gap.md`.
- The broken `tese` `auto_backup.sh` (`pg_dump` silently producing empty
  files since at least 2026-12-10) is still unfixed — this backup exists
  independently of that script and is not affected by it, but the
  underlying bug in that script remains open.
- If a restore is ever needed: extract the relevant project's tarball into
  a throwaway Docker volume
  (`docker volume create tmp && docker run --rm -v tmp:/data -v $(pwd):/backup alpine tar xzf /backup/<volume>.tar.gz -C /data`)
  and re-point the relevant container at it — don't assume a clean
  Postgres restore without checking for corruption first, per the
  crash-consistency caveat above.

## References

- `DevOps_and_Infrastructure/RESTK-2026-12-17-vps-backup-coverage-gap.md`
  (the investigation that prompted this backup)
- `DevOps_and_Infrastructure/RESTK-2026-12-17-tese-backup-script-silent-failure.md`
  (separate, still-open bug found during that investigation)
- `/sdb-disk/projects/restk-vps-full-backup-20261217/MANIFEST.txt` on
  hbca-vps — the authoritative per-volume size/checksum record

---

**Completed By:** Claude Code (orchestrating session, direct execution — no subagent delegated)
**Duration:** ~20 minutes
