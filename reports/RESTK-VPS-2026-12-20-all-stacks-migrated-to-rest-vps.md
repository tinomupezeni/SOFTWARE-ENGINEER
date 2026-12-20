# All Production Stacks Migrated from restk-vps to rest-vps

**Date:** 2026-12-18 to 2026-12-20
**Project:** RESTK-VPS
**Type:** Infrastructure migration
**Status:** In Progress (Phase 1 — per-stack migration — complete; DNS cutover and decommission still pending)

## Summary

Migrated all 8 live production stacks hosted on `restk-vps`
(159.198.42.231) to a new VPS, `rest-vps` (93.127.131.93): Sentinel
Monitor, TESE Marketplace, MLMS/Probitas, Savens Blog, CRM, SwiftPOS,
ProjectFlow, and Maricho. Where a usable source repository existed,
images were rebuilt from source on the new host rather than copied; where
none existed or the repo had diverged from what's actually deployed,
the exact running images were transferred instead. Every stack's real
production database was migrated via dump/restore (not just volume
copies), and each stack's Caddy routing was verified reachable before
going live. One stack (Lakeisha Cakery) was found to be already
decommissioned and was torn down rather than migrated.

## Context / Trigger

User asked to migrate every system currently running on `restk-vps` to
a newly provisioned VPS, with a full cutover planned (decommissioning
`restk-vps` once migration is verified stable) rather than running both
hosts in parallel long-term. The explicit instruction, after a user
correction partway through, was to rebuild each app's Docker images
from its actual source code on the new host wherever that source could
be found — not simply transfer already-built images — since image
transfer between the two hosts turned out to be slow and bandwidth-
constrained for larger images/databases.

## Scope

**Included:** host-level bootstrap (Docker, passwordless sudo, the
shared `core` infra stack — Caddy reverse proxy, CrowdSec, shared
Postgres/Redis), and all 8 live, in-scope application stacks and their
production databases.

**Explicitly excluded:**
- 4 domains with no DNS resolution at all
  (`tese.restksolutions.co.zw`, `projectflow.restksolutions.com`,
  `sandtonumc.co.zw`, `swaposell.restksolutions.co.zw`) — treated as
  decommissioned per user confirmation; not recreated on the new host.
- Lakeisha Cakery — briefly stood up, then torn down once the user
  confirmed the product itself is decommissioned.
- DNS cutover for the stacks whose domains still resolve to the old
  host, and the final decommission of `restk-vps` itself — both are
  deliberately deferred to a follow-up phase (see Follow-ups).

## Method

For each stack: locate its *actually running* configuration (via
`docker inspect`'s `com.docker.compose.project.config_files` label,
since several on-disk directories with plausible names turned out to be
stale/unused red herrings), determine whether a usable, in-sync source
repository exists, build or transfer accordingly, migrate the real
database via `pg_dump`/`pg_restore` (never a fresh empty schema),
verify the new containers are reachable from Caddy's own Docker
network before adding a public route, add the Caddy site block only for
live (non-decommissioned) domains, reload Caddy, then verify over
HTTPS. Every bug or drift found along the way was logged as its own
dev-log entry rather than silently worked around.

## Decisions & Findings

- **Rebuild-from-source vs. transfer, per stack, judged on real
  evidence, not uniformly:**
  - Rebuilt from a matching GitHub repo: Sentinel Monitor
    (`tinomupezeni/project-command-center`), TESE Marketplace
    (`Rest-creator/TESE-MARKET---BFF-ARCHITECTURE`), SwiftPOS
    (`restk-solutions/SwiftPOS`, diffed byte-identical to the deployed
    config), Maricho (`Rest-creator/MARITCHO`, which has its own mature
    production `deploy.sh` pipeline — build, migrate, pgvector check,
    smoke test — reused as-is rather than reinvented).
  - Rebuilt from local, non-GitHub source: ProjectFlow — no git remote
    exists for its actual backend/frontend anywhere; the real source
    was found on the operator's own machine and used directly.
  - Left on already-published images, deliberately: MLMS/Probitas (its
    repo's own docs describe a different, never-executed deployment
    target — rebuilding risked a silent behavior change) and Savens
    Blog (a real rebuildable monorepo exists, but the user chose to
    leave it as-is once already working, to avoid the extra time cost).
  - Left on already-published images, no alternative: CRM (source
    directories deleted from disk after the images were originally
    built; not found on GitHub under any accessible account).
- **Host-level storage driver mismatch.** `rest-vps` defaulted to
  Docker's newer containerd-snapshotter storage driver while
  `restk-vps` uses classic `overlay2`; switched to match for
  consistency, which required redoing every stack already brought up
  at that point (volumes/data were unaffected, only the image/container
  store was wiped).
- **Large-database transfer lesson (ProjectFlow, ~555MB dump).**
  Streaming `pg_dump` output live over an open SSH session to a remote
  file took several hours and was repeatedly interrupted by this
  session's intermittent connectivity. Dumping to a local file on the
  source host first (finished in under 2 minutes) and then transferring
  the completed file as a plain, resumable file copy proved far more
  reliable — adopted as the default approach for any large database
  for the rest of this migration.
- **DNS did not wait for manual cutover signal.** Several domains
  (`tesemarket.com`, `projectflow.thuthuka.tech`,
  `swiftpos.restk.tech`/`-api`, both Maricho domains) flipped to
  `rest-vps` on their own during the migration, independent of
  per-stack completion — ProjectFlow and Maricho were each briefly a
  real production outage when caught mid-flip with no containers yet
  serving. Both were resolved within minutes (a temporary reverse-proxy
  stopgap to the old server for ProjectFlow; the real Caddy block,
  already prepared, for Maricho). Lesson: check live DNS for a stack's
  domains before assuming there's time to finish its data migration.
- **A pre-existing bug on the old host doesn't need to be fixed to
  migrate past it.** Lakeisha's old-host 502 and SwiftPOS's permanently
  "unhealthy" (but functionally fine) Docker health check were both
  investigated, confirmed pre-existing (not introduced by migration),
  documented, and left alone as out of scope.
- **A full VPS backup already existed** (3 days old, raw Docker volume
  tarballs on `hbca-vps`, see
  `reports/RESTK-2026-12-17-full-vps-backup-to-hbca-vps.md`) but wasn't
  needed — every stack's live dump/restore succeeded with current data.

## Changes Made

- `rest-vps` now runs: the shared `core` stack (Caddy, CrowdSec, shared
  Postgres/Redis) plus all 8 application stacks, each with its own
  migrated production database and a live Caddy route for at least one
  of its real domains.
- Caddyfile on `rest-vps` grew from an empty global-options-only file to
  carry site blocks for 15 live domains across the 8 stacks.
- 5 dev-log bug entries filed in `DevOps_and_Infrastructure/` for issues
  found along the way (missing dependency, entrypoint permission bug,
  `pg_restore` ownership/grants gotcha, a healthcheck false-negative, and
  Lakeisha's pre-existing 502).
- `Project_Memory/RESTK-VPS/MAIN.md` updated after every stack with
  what was found and decided, kept current throughout rather than
  written up after the fact.

## Verification

- Every migrated stack's containers checked healthy and reachable
  directly over Caddy's own Docker network before any public route was
  added.
- Every live domain re-checked over HTTPS after its Caddy block was
  added (200/307 as expected per app).
- ProjectFlow specifically verified end-to-end via its own live MCP
  connection (the same tool used throughout this session), confirming
  identical data before and after migration via a checksum-verified
  dump/restore.
- A final DNS sweep across all 15 domains run at the end of this phase,
  recorded in `Project_Memory/RESTK-VPS/MAIN.md`, to make the remaining
  cutover work explicit rather than assumed.

## Follow-ups / Deferred

- **DNS cutover still needed** for 5 domains still resolving to
  `restk-vps`: `monitor.restksolutions.co.zw`,
  `probitasadmin.restksolutions.co.zw`,
  `probitas.restksolutions.co.zw`, `restkblog.restksolutions.co.zw`,
  `crm.restksolutions.co.zw`. All 5 stacks are already fully migrated
  and verified on `rest-vps` — only the registrar-side DNS record needs
  to move.
- **`maricho.restksolutions.co.zw` doesn't resolve at all** — not
  investigated; likely an unconfigured/unused alt-domain given
  `maricho.restk.tech` is the working primary, but worth confirming at
  the registrar before decommission.
- **Decommission of `restk-vps`** deliberately not started — blocked on
  the DNS cutover above completing and a stability soak period
  afterward, not just immediate post-cutover confirmation.
- The broken `tese` `auto_backup.sh` script (pre-existing, unrelated to
  this migration, logged separately) remains unfixed.

## References

- `Project_Memory/RESTK-VPS/MAIN.md` — the authoritative, continuously
  updated record of every stack's migration details and decisions.
- `DevOps_and_Infrastructure/RESTK-MONITOR-2026-12-18-missing-ssh2-dependency.md`
- `DevOps_and_Infrastructure/MLMS-2026-12-19-entrypoint-missing-exec-bit.md`
- `DevOps_and_Infrastructure/SWIFTPOS-2026-12-19-website-healthcheck-false-unhealthy.md`
- `reports/RESTK-2026-12-17-full-vps-backup-to-hbca-vps.md`

---

**Completed By:** Claude Code (direct execution across this session)
**Duration:** ~3 sessions spanning 2026-12-18 to 2026-12-20
