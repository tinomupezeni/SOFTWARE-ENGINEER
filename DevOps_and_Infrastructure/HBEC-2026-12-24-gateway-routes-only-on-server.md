# Two live sites were routed by a change that was never committed

**Date:** 2026-12-24
**Project:** HBEC
**Environment:** Production (`hbca-vps`)
**Severity:** Critical
**Status:** Investigating (PR #194 merged to `experimental` 2026-12-25 as `e931aff8f`; not on `master`, not deployed)

## Summary
The server's `render-caddyfile.sh` had uncommitted routes for `lms.hbca.tech` and `probitas.restk.tech`. An HBEC deploy would have replaced the script, and the next cutover would have taken both sites offline.

## Symptoms
- None yet; no HBEC deploy had run since the change

## Environment Details
- **Server/Host:** `hbca-vps`, `/opt/hbec`
- **Services Affected:** see Summary
- **Related Components:** `scripts/deploy/render-caddyfile.sh`, `hbec-gateway`; also used by the hbca-classroom, VLabs and Probitas cutover scripts
- **Time First Observed:** 2026-12-24

## Investigation Steps

### 1. Initial Diagnosis
Read-only check of production before switching the Deploy workflow back on.

### 2. Root Cause Analysis
Compared the server's files, images and logs with the repo.

### 3. Key Findings
- The repo's version drops four sites when run against the live gateway file.
- `manual-deploy-color.sh` (`git reset --hard`) and `cd.yml` (tar extraction) both overwrite the script.

## Root Cause
Four projects share one gateway script that lives in the HBEC repo, and two were added by editing the server.

## Prevention / Rule
**Guardrail:** the script refuses to remove a live site unless `ALLOW_SITE_REMOVAL=1`; tested in `scripts/deploy/test_deploy_checks.py`.

It holds for any project added later in the same way.

## Solution

### Immediate Fix
Committed the server's version; its output is identical to the live file.

### Long-term Fix
Move the shared gateway out of the HBEC repo.

## Related Issues
- None

## References
- https://github.com/restk-solutions/HBEC/pull/194
