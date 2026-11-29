# Compose's `env_file:` directive ignored `--env-file`'s path, breaking the first self-hosted-runner deploy

**Date:** 2026-11-29
**Project:** SWAP-O-SELL
**Environment:** Production (mywealth-vm CD pipeline)
**Severity:** High
**Status:** Resolved

## Summary
The first real deploy run on the new mywealth-vm self-hosted-runner CD
pipeline failed immediately with
`env file ... not found: stat .../.env.production: no such file or directory`,
even though `deploy-mywealth.sh` correctly passed
`--env-file "$ENV_FILE"` (an absolute path) to `docker compose`.
`docker-compose.production.yml`'s backend service separately declares
`env_file: .env.production` — a completely different mechanism from the
`--env-file` CLI flag, resolved relative to the Compose **project
directory** (the checkout root), not wherever `--env-file` points.
Since `.env.production` deliberately lives outside the checkout now (a
fixed, persistent `SWAPOSELL_CONFIG_DIR`, so it survives
`actions/checkout`'s `git clean -ffdx` between runs), the service-level
`env_file:` path pointed at a file that doesn't exist there.

## Symptoms
```
env file /mnt/disk2/actions-runner/_work/swap-o-sell/swap-o-sell/.env.production not found: stat ...: no such file or directory
```

## Environment Details
- **Server/Host:** `mywealth-vm`, self-hosted GitHub Actions runner
- **Services Affected:** the `deploy` CI job (deploy never completed)
- **Related Components:** `docker-compose.production.yml`,
  `deploy/deploy-mywealth.sh`

## Investigation Steps

### 1. Initial Diagnosis
The error path was the runner's own ephemeral checkout directory, not
the persistent config directory the script was supposed to use —
immediately pointing at a path-resolution mismatch rather than a missing
file (the file does exist, just not where Compose went looking for it).

### 2. Root Cause Analysis
Compose's `--env-file` flag only feeds `${VAR}` interpolation *within*
the Compose YAML itself. A service's own `env_file:` key is a
completely separate mechanism (injects variables into that container's
environment) and is resolved relative to the Compose project directory
by default — in this case, wherever `docker-compose.production.yml`
itself lives (the checkout), regardless of what `--env-file` was told.

## Root Cause
Two different Compose features share a similar name (`--env-file` the
flag vs. `env_file:` the service key) and have different path-resolution
rules; the deploy script's design (persistent config dir, separate from
an ephemeral checkout) only accounted for one of them.

## Prevention / Rule
**Guardrail:** when a Compose service needs its `env_file:` to live
outside the project directory, make the path itself variable-interpolated
(`env_file: "${SWAPOSELL_ENV_FILE:-.env.production}"`) and have the
caller `export` that variable to an absolute path — don't assume
`--env-file` alone covers it. Any future Compose file in this repo that
needs an external env file should follow the same pattern.

## Solution

### Immediate Fix
- `docker-compose.production.yml`: `env_file: .env.production` ->
  `env_file: "${SWAPOSELL_ENV_FILE:-.env.production}"` (default
  preserved for any other deployment that keeps the file alongside the
  compose file).
- `deploy/deploy-mywealth.sh`: `export SWAPOSELL_ENV_FILE="$ENV_FILE"`
  before invoking `docker compose`.

Verified locally with `docker compose ... config` pointing `--env-file`
and `SWAPOSELL_ENV_FILE` at a file in a throwaway directory unrelated to
the compose file's own location, confirming correct resolution before
pushing.

### Long-term Fix
None needed beyond the fix; covered going forward by the guardrail.

## Prevention
- [x] Code changes required (both fixed)
- [x] Verified locally before the next CI run

## Related Issues
- `reports/SWAP-O-SELL-2026-11-29-mywealth-vm-cd-pipeline.md`

## References
- `docker-compose.production.yml`
- `deploy/deploy-mywealth.sh`
- Commit `fd51fc7`

---

**Resolved By:** tinomupezeni (with Claude Sonnet 5)
**Time to Resolution:** ~10 minutes
