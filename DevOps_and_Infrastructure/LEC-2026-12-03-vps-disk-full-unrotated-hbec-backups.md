# Shared VPS disk filled to 100% by unrotated HBEC backups, blocking LEC Biotec's deploy

**Date:** 2026-12-03
**Project:** LEC Biotec (symptom); root cause belongs to HBEC's backup
automation, both hosted on the same VPS (`93.127.143.153`, `chemglee-vps`)
**Environment:** Production (shared VPS running Chemglee, HBEC, LEC Biotec,
Wifing Out Loud, and other apps as separate Docker Compose stacks)
**Severity:** High
**Status:** Resolved (workaround applied; root cause not yet fixed)

## Summary
Deploying LEC Biotec's `main` (PRs #76/#77/#78) failed: the `lec_migrate`
one-shot container exited 1 applying `quote_requests.0001_initial`, with
`OperationalError: could not extend file ...: No space left on device`. The
VPS's single 142G root filesystem was at 100%, entirely unrelated to LEC's
own footprint (LEC's own data was ~52MB) — `/home/administrator/backups/`
held 107G of daily HBEC backups (`hbec-full/*.tar.gz` since 2026-10-11,
`postgres/*.sql.gz` across four Postgres databases since 2026-11-26) with no
retention/rotation, growing by roughly 1-2.5GB per file, per day, indefinitely.

## Symptoms
- `docker compose up -d --build` reported `service "migrate" didn't
  complete successfully: exit 1` and exited (misleadingly) with its own
  script's exit code 0, because the failure was inside a piped command.
- `lec_api`, `lec_worker`, `lec_beat` never started (their compose
  dependency is `migrate: { condition: service_completed_successfully }`).
- `lec_biotech_ascend` (the web/nginx container) was recreated and kept
  serving — stale static assets, with a dead API behind it — so the site
  would have *looked* up while API-backed features silently failed, had
  this not been caught before declaring the deploy done.

## Environment Details
- **Server/Host:** `93.127.143.153` (`chemglee-vps`), root filesystem
  `/dev/vda3`, 142G, single partition.
- **Services Affected:** LEC Biotec's deploy (`lec_api`/`lec_worker`/
  `lec_beat`) could not start at all. HBEC's own stack was unaffected by
  this incident directly, but its backup job's own daily write (today's
  `hbec_backup_20261203_020001.tar.gz`, 36MB vs. an expected ~3.5GB) was
  itself silently truncated by the same full disk, hours before this was
  noticed.
- **Related Components:** `docker-compose.yml`'s `migrate` service (LEC),
  HBEC's backup cron/script (another project, not this repo).
- **Time First Observed:** 2026-12-03, during a routine deploy of merged
  `main`.

## Investigation Steps

### 1. Initial Diagnosis
`docker compose up -d --build`'s own output named the failing service and
exit code directly: `service "migrate" didn't complete successfully: exit 1`.

### 2. Root Cause Analysis
```bash
docker logs lec_migrate   # showed OperationalError: No space left on device
df -h                     # /dev/vda3 142G, 100% used, 0 available
docker system df          # only ~16GB reclaimable here — not the real hog
du -sh /var/log /home/* /opt/*
# -> /home/administrator: 107G ("backups": hbec-full 86G, postgres 21G)
ls -la /home/administrator/backups/hbec-full   # daily, since 2026-10-11, no pruning
ls /home/administrator/backups/postgres/*.sql.gz | sed -E 's/_[0-9-]+_[0-9-]+\.sql\.gz$//' | sort -u
# -> four distinct backup "families", each accumulating daily since 2026-11-26
```

### 3. Key Findings
- The VPS hosts several unrelated projects' Compose stacks on one disk with
  no quota or alerting between them — any one project's unbounded growth
  can starve every other project's deploys and, as seen here, its own next
  backup run.
- HBEC's backup job(s) write daily and never delete anything. There is no
  `find ... -mtime +N -delete` or equivalent anywhere in the chain that was
  inspected.
- `docker system df`'s "reclaimable" figures are not a reliable signal for
  "where did the disk go" on a multi-project host — the real hog here was
  entirely outside Docker's own accounting.
- A command piped through `| tail` reports `tail`'s exit code, not the
  piped command's — the first deploy attempt's wrapper logged
  `[exited with code 0]` despite the real failure being two lines above it.
  (Same root confusion as the false-pass in
  `reports/LEC-2026-12-03-rebase-merge-pr106-pr107.md` from earlier the same
  session — a second, independent hit of the identical mistake class.)

## Root Cause
HBEC's (or its deployment environment's) backup automation has no retention
policy: it keeps every daily full-system and per-database backup indefinitely
on a shared, fixed-size disk. Given enough time, this was guaranteed to
starve every other tenant on the box, including LEC Biotec's ability to
apply a one-line Django migration.

## Prevention / Rule
**Guardrail:** Add a retention step to whatever writes to
`/home/administrator/backups/` — a `find /home/administrator/backups -name
'*.tar.gz' -o -name '*.sql.gz' -mtime +N -delete` (or equivalent S3/offsite
lifecycle rule) run immediately after each backup completes, keeping a fixed
window (e.g. 7 daily + a handful of weekly/monthly). A backup job that never
deletes anything is not a guardrail away from this exact incident recurring —
it is certain to recur, just on a longer clock, unless the write side itself
enforces its own ceiling.

This is a cross-project fix: it belongs in whatever runs these HBEC backup
scripts (cron, a systemd timer, or a container entrypoint), which this
investigation did not locate or modify — only the accumulated output under
`/home/administrator/backups/` was touched.

## Solution

### Immediate Fix
Deleted everything in each backup family **older than the newest 7**,
keeping HBEC's and ProjectFlow's own most recent week of backups untouched
and deleting nothing LEC owns (LEC keeps no backups on this path). Freed
67G (142G disk: 100% → 52% used). Confirmed with the person responsible for
LEC's deploy before touching any file, since these are another project's
backups on a shared box.

```bash
ls -1t /home/administrator/backups/hbec-full/*.tar.gz | tail -n +8 | xargs -r rm -v
for p in harness_db_backup hbec_admin_backup hbec_payments_backup hbec_student_backup; do
  ls -1t /home/administrator/backups/postgres/${p}_*.sql.gz | tail -n +8 | xargs -r rm -v
done
```
Re-ran `docker compose up -d --build`: `migrate` completed, `lec_api`/
`lec_worker`/`lec_beat`/`lec_biotech_ascend` all came up healthy. Verified
with a live request against the newly-deployed endpoint
(`POST /api/v1/quote-requests/lookup`) returning the expected 404 envelope,
not a 502/503.

### Long-term Fix
Add the retention guardrail above to HBEC's backup automation (not located
in this session — the backup scripts themselves live outside both this
repo and the `ProjectFlow` repo checked, and weren't tracked down). Consider
also: per-stack disk quotas or a separate volume/partition for
`/home/administrator/backups/` so one project's backup growth cannot starve
another's deploy capacity; a disk-usage alert well before 100%.

## Prevention
- [ ] Locate HBEC's backup script/cron and add a retention/rotation step
- [ ] Consider moving `/home/administrator/backups/` to its own volume with
      a hard quota, separate from the root filesystem every stack's
      containers and images also live on
- [ ] Add a disk-usage alert (e.g. at 80%) for this host
- [x] Freed enough space for LEC's deploy to succeed (this session)

## Related Issues
- `reports/LEC-2026-12-03-rebase-merge-pr106-pr107.md` — same-session, same
  root confusion (`| tail` masking a real exit code), different manifestation

## References
- `docker-compose.yml` (this repo) — `migrate` service and its
  `condition: service_completed_successfully` gate
- VPS: `93.127.143.153` / `chemglee-vps`, Docker context `vps-tino`

---

**Resolved By:** Claude (Sonnet 5), with tinomupezeni
**Time to Resolution:** Within the same session (~20 minutes from failed
deploy to verified-healthy redeploy)
