# Payments containers are not given REPLICATION_HMAC_KEY

**Date:** 2026-12-24
**Project:** HBEC
**Environment:** Pre-production (release PR #187, `experimental`)
**Severity:** High
**Status:** Resolved (PR #188, merged to `master` 2026-12-24 as `df4069357`; not yet deployed)

## Summary
Payments now signs its call for Admin's payment settings, but no compose file passed it the key. After deploy it would have used built-in prices while the student backend used Admin's.

## Symptoms
- None yet. `app.link_check` would only warn, and a warning does not stop a deploy.

## Environment Details
- **Server/Host:** none; found in review, before deploy
- **Services Affected:** Payments (`payments`, `payments-blue`, `payments-green`)
- **Related Components:** `docker-compose.production.yml`, `docker-compose.yml`
- **Time First Observed:** 2026-12-24, second review of PR #187

## Investigation Steps

### 1. Initial Diagnosis
Read the release code against guide 24 (Code Review).

### 2. Root Cause Analysis
Wrote regression tests and confirmed they failed before the fix.

### 3. Key Findings
- The PR author flagged this and left the compose files to the deployer.
- The config parity check passes without the key.

## Root Cause
The code change and the environment change were split, and nothing enforced the second.

## Prevention / Rule
**Guardrail:** Compose's `${REPLICATION_HMAC_KEY:?...}` form: the stack refuses to start without the key.

A missing key now stops the deploy instead of silently changing prices.

## Solution

### Immediate Fix
Added the key to `x-payments-env` and both plain `payments` services.

### Long-term Fix
Add Payments to the config parity contract for this key.

## Related Issues
- PR #178, #179

## References
- https://github.com/Rest-creator/HBEC/pull/187
- https://github.com/Rest-creator/HBEC/pull/188
