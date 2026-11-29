# admin Container Crashes on Deploy: Stale Host Bind-Mount for nginx.conf

**Date:** 2026-11-29
**Project:** SAVENS-BLOG
**Environment:** Production (restk-vps)
**Severity:** Medium
**Status:** Resolved

## Summary
Once the frontend/admin CI build was fixed (see
`SAVENS-BLOG-2026-11-29-frontend-admin-ci-build-silently-broken.md`),
the next deploy run failed because `infra/docker-compose.deploy.yml`
bind-mounted `../apps/admin/nginx.conf` from the VPS host into the
`admin` container, but that file was never copied to the VPS by the
deploy workflow (only `docker-compose.deploy.yml` and `Caddyfile` are
scp'd) - and is no longer needed at all now that `nginx.conf` is baked
into the image by the (now-fixed) Dockerfile.

## Symptoms
- Deploy job's "Deploy to VPS via SSH" step failed with:
  ```
  Error response from daemon: failed to create task for container:
  ... error mounting "/home/***/apps/admin/nginx.conf" to rootfs at
  "/etc/nginx/conf.d/default.conf": ... not a directory
  ```
- `savens-frontend` started fine; `savens-admin` failed to start,
  `docker compose up -d` returned non-zero.

## Environment Details
- **Server/Host:** restk-vps, `~/savens-blog/infra/`
- **Services Affected:** `savens-admin` container only
- **Related Components:** `infra/docker-compose.deploy.yml`
- **Time First Observed:** 2026-11-29, during the first successful
  frontend/admin CI build's deploy

## Investigation Steps

### 1. Initial Diagnosis
Read the full `appleboy/ssh-action` log for the deploy step; the
Docker daemon error named the exact missing host path:
`/home/***/apps/admin/nginx.conf`.

### 2. Root Cause Analysis
```bash
grep -B3 -A15 "^  admin:" infra/docker-compose.deploy.yml
```
showed:
```yaml
admin:
  volumes:
    - ../apps/admin/nginx.conf:/etc/nginx/conf.d/default.conf:ro
```
The deploy workflow's scp step only copies
`infra/docker-compose.deploy.yml,infra/Caddyfile` to `~/savens-blog/`
on the VPS - never `apps/admin/nginx.conf`. Docker's bind-mount
behavior auto-creates a directory at a missing host path, so the mount
target became a directory while the container expected a file,
producing the "not a directory" error. The equivalent `frontend`
service has no such bind-mount at all - `nginx.conf` is baked into its
image - so this was an admin-only inconsistency.

### 3. Key Findings
- This bind-mount was presumably there from before `admin`'s Dockerfile
  baked in `nginx.conf` itself, and nobody removed it once that
  changed (or it predates the image ever including the file at all).
- Since this session's Dockerfile fix (see linked issue) makes
  `nginx.conf` part of the image for both `frontend` and `admin`
  identically, the mount is now pure dead weight, not a thing that
  needs its source file provisioned.

## Root Cause
Stale `volumes:` entry in `docker-compose.deploy.yml` bind-mounting a
host file (`apps/admin/nginx.conf`) that the deploy pipeline never
provisions on the VPS, and that the image no longer needs externally
supplied at all.

## Prevention / Rule
**Guardrail:** Before adding or keeping a bind-mount of an
application-owned config file (nginx.conf, as opposed to
environment-specific files like `.env` or TLS certs) in
`docker-compose.deploy.yml`, confirm the *image* doesn't already bake
that file in - a `docker-compose config --volumes` check against each
service's Dockerfile's `COPY` list, or just periodically diffing
service definitions against their Dockerfiles for duplicated config
sources, would catch an orphaned mount like this one.

This closes the gap because it's exactly this mismatch (host-provided
path for a file the image already owns) that caused the crash; nothing
else in the compose file follows this now-redundant pattern since
`frontend` already demonstrates the correct, image-owns-its-config
approach.

## Solution

### Immediate Fix
Removed the `volumes:` block entirely from the `admin` service in
`infra/docker-compose.deploy.yml`, matching `frontend`'s existing
pattern (no equivalent mount).

### Long-term Fix
None needed - this was a one-line stale-config removal, fully resolved
by the immediate fix.

## Prevention
- [ ] Configuration changes needed - N/A (done)
- [ ] Monitoring/alerts to add - N/A
- [ ] Documentation to update - N/A
- [x] Code changes required - done, see Immediate Fix

## Related Issues
- `SAVENS-BLOG-2026-11-29-frontend-admin-ci-build-silently-broken.md`

## References
- `infra/docker-compose.deploy.yml`

---

**Resolved By:** Tinotenda Mupezeni (with Claude Code)
**Time to Resolution:** ~5 minutes
