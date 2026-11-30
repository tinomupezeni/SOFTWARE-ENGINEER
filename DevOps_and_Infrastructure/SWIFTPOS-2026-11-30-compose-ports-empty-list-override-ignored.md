# Docker Compose `ports: []` override does not clear base port mappings

**Date:** 2026-11-30
**Project:** SwiftPOS
**Environment:** Production (hbca-vps)
**Severity:** Medium
**Status:** Resolved

## Summary
A production overlay file (`docker-compose.prod.yml`) tried to remove the
host-published ports from `hub-api` and `website` (so only the shared Caddy
gateway could reach them over the internal Docker network) by setting
`ports: []` in the override. Compose did not clear the base file's port
mappings, and the real `8080:80` publish from the base file collided with
an unrelated container already bound to that host port on the shared VPS,
causing `docker compose up` to fail with "port is already allocated."

## Symptoms
- `docker compose -f docker-compose.yml -f docker-compose.prod.yml up -d`
  failed: `Error response from daemon: failed to set up container
  networking: driver failed programming external connectivity on endpoint
  swiftpos-website: Bind for 127.0.0.1:8080 failed: port is already
  allocated`
- `docker compose ... config` showed the merged `website` service still
  carrying `ports: [{published: "8080", target: 80, ...}]` despite the
  override file explicitly setting `ports: []` for that service.

## Environment Details
- **Server/Host:** hbca-vps (209.209.42.142), shared multi-tenant Docker host
- **Services Affected:** swiftpos-hub-api, swiftpos-website
- **Related Components:** docker-compose.yml, docker-compose.prod.yml
- **Time First Observed:** 2026-11-30, first production deploy attempt

## Investigation Steps

### 1. Initial Diagnosis
Re-ran `docker compose -f docker-compose.yml -f docker-compose.prod.yml config`
and inspected the rendered `website` service definition directly rather than
assuming the override applied.

### 2. Root Cause Analysis
```bash
docker compose -f docker-compose.yml -f docker-compose.prod.yml config | sed -n '/^  website:/,/^  [a-z]/p'
```
This showed the base file's `ports: ["8080:80"]` entry present unchanged in
the merged config, confirming the override's `ports: []` had no effect.

### 3. Key Findings
- Compose's merge for the `ports` key operates per-entry (matching on
  target/published), not as a whole-list replace — an empty list in an
  override has nothing to match against, so it leaves every base entry
  untouched instead of clearing them.
- This is unlike most other list/mapping keys in Compose overrides, where
  an empty value does replace the base.
- The real collision was with `127.0.0.1:8080`, already bound by an
  unrelated pre-existing container on this shared host (confirmed via
  `ss -tlnp` before the deploy), unrelated to SwiftPOS itself.

## Root Cause
`ports: []` in a Compose override file is not a valid way to unpublish a
port defined in a base file; Compose's merge semantics for `ports` require
either omitting the port from the base file entirely, or targeting the
exact same `published`/`target` pair to override it in place — it does not
support clearing via an empty list.

## Prevention / Rule
**Guardrail:** Any Compose override intended to add/remove host port
publishing must be verified with `docker compose -f <base> -f <override>
config` before `up` — never assume an empty-list override took effect.
Structurally, host ports needed only for local development should live in
`docker-compose.override.yml` (auto-loaded when no `-f` flags are passed),
with the base `docker-compose.yml` publishing none at all; a production
overlay then has nothing to clear.

This closes the gap because it removes the need for a "clear an existing
list" override entirely — the base file is already minimal, so dev
convenience is additive rather than something prod must subtract from.

## Solution

### Immediate Fix
Removed the `ports:` keys from `hub-api` and `website` in the base
`docker-compose.yml`, moved them into a new `docker-compose.override.yml`
(auto-loaded for local dev only), and simplified `docker-compose.prod.yml`
to no longer attempt to clear ports — it now only adds the two services to
the shared `hbec_edge-net` network.

```bash
docker compose -f docker-compose.yml -f docker-compose.prod.yml down
docker compose -f docker-compose.yml -f docker-compose.prod.yml up -d
```

### Long-term Fix
Documented the pattern (base = no ports, override = dev ports, prod overlay
= network only) directly in comments in both compose files for future
reference.

## Prevention
- [x] Configuration changes made (base/override/prod split)
- [ ] Monitoring/alerts to add — N/A, deploy-time failure, not runtime
- [x] Documentation to update — comments added in docker-compose*.yml
- [ ] Code changes required — N/A

## Related Issues
- None prior; first production deploy of SwiftPOS's hub API / website.

## References
- `/home/shadowe/Projects/POS/docker-compose.yml`
- `/home/shadowe/Projects/POS/docker-compose.override.yml`
- `/home/shadowe/Projects/POS/docker-compose.prod.yml`

---

**Resolved By:** Claude (session with tinomupezeni)
**Time to Resolution:** ~15 minutes
