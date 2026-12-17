# restk-vps data/images not actually backed up to chemglee-vps

**Date:** 2026-12-17
**Project:** restk-vps (159.198.42.231, `server1.tesemarket.com`) / chemglee-vps (93.127.143.153)
**Environment:** Production (both VPSs host live client apps)
**Severity:** High
**Status:** Investigating (no fix applied — needs a scope decision)

## Summary

User asked to verify that all data and images from `restk-vps` are backed
up on `chemglee-vps`. They are not. Only a one-time, already-9-days-stale
manual pull of 8 of restk-vps's ~44 Docker volumes (all `tese`/`restk-hub`/
`restk-monitor` related) exists on chemglee-vps, with no cron or recurring
job behind it. Every other app hosted on restk-vps — ProjectFlow, SwiftPOS,
Maricho, Savens-Blog, Savens-prod, SwapOSell, CRM, MLMS, Lakeisha,
Shipwright, Coolify — has zero backup presence on chemglee-vps.

## Symptoms

- User's assumption ("verify ... is backed up") turned out false on
  inspection; there was no recurring pipeline to verify, only a single
  historical snapshot.

## Environment Details

- **Server/Host:** restk-vps (`159.198.42.231`, SSH alias `restk-vps` /
  `server1`) is the source; chemglee-vps (`93.127.143.153`) is the intended
  backup destination.
- **Services Affected:** Every app on restk-vps except `tese`/`restk-hub`/
  `restk-monitor` has no backup copy on chemglee-vps at all.
- **Related Components:** restk-vps hosts ~50 containers across more than a
  dozen client projects (see Docker volume list in Key Findings).
- **Time First Observed:** 2026-12-17.

## Investigation Steps

### 1. Initial Diagnosis
`ssh restk-vps "docker volume ls"` listed ~44 named volumes across
ProjectFlow, SwiftPOS, Maricho, Savens-Blog/prod, SwapOSell, CRM, MLMS,
Lakeisha, Shipwright, Coolify, plus the `tese`/`restk-hub`/`restk-monitor`
set.

### 2. Root Cause Analysis
```bash
ssh restk-vps "crontab -l"        # only auto_backup.sh (tese-only, to R2/Backblaze) + telemetry agent
ssh chemglee-vps "crontab -l"     # only chemglee's own backup-db.sh + health check + telemetry
ssh chemglee-vps "find /home/administrator -iname '*restk*'"
```
found `/home/administrator/restk-vps-backup-20261208_1610/` (a one-off,
1.2GB) and an empty, never-populated `/home/administrator/restk-vps-backups/`
sibling directory — evidence a recurring job was planned but never finished
or scheduled.

### 3. Key Findings
- restk-vps's only backup cron (`/home/winstontino/auto_backup.sh`, daily
  3am) covers `tese` only, and pushes to Cloudflare R2 + Backblaze — a
  *different* destination from chemglee-vps, not a chemglee-vps pipeline at
  all.
- chemglee-vps's single restk-vps snapshot (2026-12-08) covers only 8 of
  ~44 volumes: `tese_postgres_data`, `tese_db-data`,
  `tese-marketplace_tese_db_data`, `tese-marketplace_tese_media`,
  `tese-marketplace_tese_static`, `tese-marketplace_tese_redis_data`,
  `restk-hub_pgdata`, `restk-monitor_postgres_data`.
- No cron, systemd timer, or script anywhere on either host re-runs that
  pull. It is 9 days stale as of this writing and will only get staler.
- **Separate bug found in passing:** restk-vps's `auto_backup.sh` has been
  silently producing broken backups — every `tese_backup_*.sql.gz` from
  2026-12-10 through 2026-12-17 is exactly 20 bytes (an empty gzip stream),
  meaning `pg_dump` has been failing (or the DB name/user/host in the
  script no longer matches a real target) for at least 8 days, and the
  script's `pg_dump | gzip > file` pipeline swallows the error — no exit
  code is checked before the empty file is synced to both cloud remotes and
  the local 7-day-retention cleanup runs anyway. This is logged separately
  in its own entry: `RESTK-2026-12-17-tese-backup-script-silent-failure.md`.

## Root Cause

1. **Coverage gap:** The chemglee-vps "backup" of restk-vps was a manual,
   one-time operation that covered only the one client project (tese) the
   operator was focused on at the time, never a system designed to cover
   every app hosted on restk-vps, and was never turned into a recurring job.
2. **Staleness:** No cron/timer exists to repeat it, so the snapshot ages
   indefinitely once taken.

## Prevention / Rule

**Guardrail:** Before considering any VPS "backed up" to another host,
require an actual recurring cron/systemd-timer entry on the source or
destination host that enumerates and pulls/pushes *every* current Docker
volume (or an explicit, reviewed exclusion list) — not a one-off manual
`docker run --rm -v ... tar` snapshot. A monitoring check (e.g. alert if the
newest file under a backup destination directory is older than N days)
would also catch exactly this kind of silently-stale single snapshot.

## Solution

### Immediate Fix
None applied. This entry is a finding, not a resolution — fixing it means
deciding backup scope (which of the ~15 apps on restk-vps actually need an
chemglee-vps copy vs. their own existing cloud backup, if any) and whether
chemglee-vps (24G free as of 2026-12-17, per `Project_Memory/LEC/MAIN.md`)
has room for it, which is the user's call, not something to silently
automate.

### Long-term Fix
- Decide which restk-vps-hosted apps need a recurring backup to
  chemglee-vps (or another destination) and at what retention.
- Write and schedule a single script that enumerates
  `docker volume ls --filter` output rather than a hardcoded volume list,
  so new apps added later are covered automatically rather than silently
  missed the way this one-off was.
- Separately, fix the broken `tese` backup script itself (see sibling entry)
  so at least that one app's *existing* backup path (R2/Backblaze) is real
  again, independent of whatever chemglee-vps coverage is decided.

## Prevention
- [ ] Decide and implement full/partial recurring restk-vps → chemglee-vps
      (or other) backup coverage
- [ ] Add a staleness alert on backup destinations
- [ ] Fix `auto_backup.sh`'s silent `pg_dump` failure (separate entry)
- [ ] Documentation to update: `Project_Memory` for restk-vps/tese if one
      is created

## Related Issues
- `RESTK-2026-12-17-tese-backup-script-silent-failure.md` (found in the
  same investigation)
- `LEC-2026-12-03-vps-disk-full-unrotated-hbec-backups.md` (prior,
  unrelated chemglee-vps disk finding — same host, different root cause)

## References
- `ssh restk-vps "docker volume ls"`, `"crontab -l"`
- `ssh chemglee-vps "find /home/administrator -iname '*restk*'"`

---

**Resolved By:** Not resolved — finding only, reported to user for a scope decision
**Time to Resolution:** N/A
