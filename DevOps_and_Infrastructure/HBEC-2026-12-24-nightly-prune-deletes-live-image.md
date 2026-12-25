# The nightly image cleanup deleted the live Payments image

**Date:** 2026-12-24
**Project:** HBEC
**Environment:** Production (`hbca-vps`)
**Severity:** High
**Status:** Resolved (PR #194, on `master` via #207; on green as `d30d3f6` since 2026-12-25; blue's image tag restored)

## Summary
`prune-images.py` kept only the three newest images of each service and force-deleted the rest, including `hbec-payments:sha-4b4d5ae`, which live blue runs.

## Symptoms
- `docker image inspect` finds no tag for the image `hbec-payments-blue` was started from

## Environment Details
- **Server/Host:** `hbca-vps`, `/opt/hbec`
- **Services Affected:** see Summary
- **Related Components:** `scripts/deploy/prune-images.py` (cron, 03:00), `/opt/hbec/backups/prune.log`
- **Time First Observed:** 2026-12-24

## Investigation Steps

### 1. Initial Diagnosis
Read-only check of production before switching the Deploy workflow back on.

### 2. Root Cause Analysis
Compared the server's files, images and logs with the repo.

### 3. Key Findings
- The log shows the tag being deleted. The running container still holds the image by id.
- Compose could not recreate the container: the tag is gone and the server cannot pull it.

## Root Cause
The cron script did not know about colours. `image-tags.sh prune` had been given that protection, but this second script had not.

## Prevention / Rule
**Guardrail:** `test_an_image_in_use_or_named_by_a_colour_is_never_pruned`.

Any new cleanup must ask Docker what is in use first.

## Solution

### Immediate Fix
The script skips images in use or named by `.sha_blue` / `.sha_green`, and no longer forces deletion.

### Long-term Fix
Tag the image again on the server; use one cleanup script, not two.

## Related Issues
- None

## References
- https://github.com/restk-solutions/HBEC/pull/194
