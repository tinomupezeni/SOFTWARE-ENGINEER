# GitHub secrets replaced the server's .env during a deploy

**Date:** 2026-12-25
**Project:** HBEC
**Environment:** Production (`hbca-vps`), idle colour
**Severity:** High
**Status:** Resolved (PR #211, on `master` via #212, `190428014`; automatic deploy to green passed 2026-12-25, run 51790061787)

## Summary
The Deploy workflow passes GitHub secrets to the server's shell. Docker Compose prefers shell variables to `.env`, so an unset secret arrived empty and stopped the deploy, and an outdated one would have replaced the server's value.

## Symptoms
- `No services found for color green`, after all 13 images were built
- `required variable SCHOOLS_TO_STUDENT_SECRET is missing a value`, although `.env` has it

## Environment Details
- **Server/Host:** `hbca-vps`, `/opt/hbec`
- **Services Affected:** none; the run stopped before touching a container
- **Related Components:** `.github/workflows/cd.yml`, job `deploy-color`
- **Time First Observed:** 2026-12-25, run 51774180430

## Investigation Steps

### 1. Initial Diagnosis
Compared blue with a snapshot from before the run (identical), then read the run's log.

### 2. Root Cause Analysis
On the server, listed green's services in a clean shell, then with the variable set to empty.

```bash
sudo -E docker compose -f docker-compose.production.yml --profile color-green config --services
```

### 3. Key Findings
- Clean shell: 10 services. Variable empty: none.
- The Google and Anthropic keys are not on GitHub either, so they would have been empty with no error.
- Most GitHub secrets date from April 2026. Manual deploys never passed them, which hid this.

## Root Cause
The secrets were meant only to create `.env` on a new server, but stayed in the shell for the rest of the script.

## Prevention / Rule
**Guardrail:** `test_a_deploy_drops_the_github_secrets_before_compose_reads_the_env_file`.

It reads the workflow's own `envs` list, so a secret added later must also be dropped.

## Solution

### Immediate Fix
The workflow unsets them before Compose runs. Green was deployed from the fix branch, pinned to `d30d3f6`.

### Long-term Fix
Merged as #211. Adding the missing secret on GitHub is not a fix: it hides the outdated ones.

## Related Issues
- `HBEC-2026-12-24-nightly-prune-deletes-live-image.md`

## References
- https://github.com/restk-solutions/HBEC/pull/211
