# tese auto_backup.sh silently producing empty (broken) backups since at least 2026-12-10

**Date:** 2026-12-17
**Project:** restk-vps / tese (tesemarket.com)
**Environment:** Production
**Severity:** High
**Status:** Investigating (found while checking restk-vps backup coverage; not fixed)

## Summary

`/home/winstontino/auto_backup.sh` on restk-vps, which `pg_dump`s the
`tese_db` database and syncs media to Cloudflare R2 + Backblaze daily at
3am, has been producing empty (20-byte, gzip-header-only) database backup
files every day since at least 2026-12-10 — 8 consecutive days as of this
writing — and uploading those empty files to both cloud remotes without
any error being surfaced.

## Symptoms

- `/home/winstontino/backups/tese_backup_YYYYMMDD_HHMM.sql.gz` is exactly
  20 bytes for every run from 2026-12-10 through 2026-12-17 (checked via
  `ls -la`). A 20-byte gzip file is an empty input stream — `pg_dump`
  produced no rows/schema at all, or failed before writing anything.
- No cron failure email or log flags this, because the script never checks
  `pg_dump`'s exit status before piping into `gzip` and uploading.

## Environment Details

- **Server/Host:** restk-vps (`159.198.42.231`)
- **Services Affected:** `tese_db` (Postgres) backup; media backup
  (`rclone sync`) was not independently verified in this session and may or
  may not still be working — only the DB dump was checked.
- **Related Components:** `/home/winstontino/auto_backup.sh`, cron entry
  `0 3 * * * /bin/bash /home/winstontino/auto_backup.sh`.
- **Time First Observed:** 2026-12-17, while investigating restk-vps backup
  coverage per a separate user request (see
  `RESTK-2026-12-17-vps-backup-coverage-gap.md`). The failure itself likely
  started on or before 2026-12-10 (the oldest surviving local file, given
  the script's own 7-day retention cleanup — it may have started earlier
  and the evidence already rotated out).

## Investigation Steps

### 1. Initial Diagnosis
```bash
ssh restk-vps "ls -la /home/winstontino/backups"
```
showed every `tese_backup_*.sql.gz` at exactly 20 bytes, in contrast to
healthy-looking multi-hundred-MB backups for other apps (`harness_db`,
`hbec_admin`, etc.) sitting in a neighboring `backups/postgres/` directory
on the same host.

### 2. Root Cause Analysis
Read the script itself:
```bash
ssh restk-vps "cat /home/winstontino/auto_backup.sh"
```
Its DB backup line is:
```bash
pg_dump -h "$DB_HOST" -U "$DB_USER" "$DB_NAME" | gzip > "$BACKUP_DIR/$FILENAME"
```
No `set -e`/`set -o pipefail`, no check of `pg_dump`'s exit code, and no
inspection of the output file's size before it's synced out. A failing
`pg_dump` (wrong password, `tese_db`/`tese_user` renamed or recreated
differently, `pg_hba.conf` change, etc.) still lets the pipeline "succeed"
from the shell's point of view and produces a technically-valid, completely
empty `.gz` file. The exact credential/connectivity failure itself was not
diagnosed in this session — only the symptom (empty output) was confirmed;
diagnosing *why* `pg_dump` is failing needs running it manually with
verbose/error output, which was not done here to avoid touching production
state further without being asked.

### 3. Key Findings
- Confirmed 8 consecutive daily failures (2026-12-10 through 2026-12-17),
  all externally indistinguishable from success (cron sends no error email
  because the exit code is 0, the file exists, the upload runs).
- Media sync (`rclone sync ... tese-media`) was not checked for a parallel
  failure in this session.

## Root Cause

The backup script trusts `pg_dump`'s pipeline unconditionally — any failure
mode that still emits a stream (even an empty one) to `gzip` is invisible
to both the script and anyone not manually checking file sizes.

## Prevention / Rule

**Guardrail:** After `pg_dump`, check `${PIPESTATUS[0]}` (or run
`pg_dump ... | gzip > file; test $? -eq 0` under `set -o pipefail`) and
additionally assert the resulting file is above a sane minimum size (e.g.
a few KB) before syncing it anywhere or deleting older local copies. Fail
loudly (non-zero exit, so cron emails root/the owner) rather than silently
uploading an empty file. This closes exactly this class of "backup ran,
reported success, backed up nothing" failure.

## Solution

### Immediate Fix
None applied this session — diagnosing and fixing the underlying
`pg_dump` failure, and hardening the script per the guardrail above, were
left undone pending the user's direction, since this touches a live
production backup script and credentials that weren't this session's
original task.

### Long-term Fix
1. Manually run the `pg_dump` command from the script by hand on restk-vps
   to see the actual error (likely an auth or database/role mismatch).
2. Fix the underlying cause (credentials, `pg_hba.conf`, or a renamed
   `tese_db`/`tese_user`).
3. Harden `auto_backup.sh` with the exit-code + minimum-size check above so
   this fails loudly instead of silently next time.
4. Consider whether any of the last 8 days' worth of real `tese` data needs
   recovering from an older, still-valid backup (pre-2026-12-10, if one
   survives on R2/Backblaze beyond the 7-day local retention) once the
   script is fixed.

## Prevention
- [ ] Diagnose and fix the `pg_dump` failure itself
- [ ] Harden `auto_backup.sh` to fail loudly (exit-code + size check)
- [ ] Verify the `rclone` media sync side hasn't also silently broken
- [ ] Check whether any pre-2026-12-10 cloud backup still exists to recover
      the gap, if the data has in fact changed in that window

## Related Issues
- `RESTK-2026-12-17-vps-backup-coverage-gap.md` (the broader restk-vps →
  chemglee-vps coverage investigation this was found during)

## References
- `/home/winstontino/auto_backup.sh` on restk-vps
- `/home/winstontino/backups/tese_backup_*.sql.gz` (20 bytes each,
  2026-12-10 through 2026-12-17)

---

**Resolved By:** Not resolved — finding only, reported to user
**Time to Resolution:** N/A
