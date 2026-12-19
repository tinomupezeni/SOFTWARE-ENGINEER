# MLMS backend images' entrypoint.sh lacks the executable bit

**Date:** 2026-12-19
**Project:** RESTK-VPS (MLMS / Probitas loan management system)
**Environment:** Production (discovered migrating from restk-vps to rest-vps)
**Severity:** Medium
**Status:** Workaround Applied

## Summary
`tinotenda762/mlms-admin-api:latest` and `tinotenda762/mlms-agent-api:latest`
both bake `/app/entrypoint.sh` into the image as `ENTRYPOINT
["/app/entrypoint.sh"]` (exec form), but the file itself is `-rw-r--r--`
(no executable bit) inside the image. Starting any container from these
images on `rest-vps` failed immediately:
```
OCI runtime create failed: runc create failed: unable to start container
process: error during container init: exec: "/app/entrypoint.sh":
permission denied
```
The exact same image (`docker inspect` confirmed identical image ID/digest
on both hosts) runs fine on `restk-vps` — the difference is host-level
tolerance, not image content.

## Symptoms
- `docker compose up` for `admin-api`/`agent-api`/`admin-worker`/
  `agent-worker`/`admin-beat`/`agent-beat` fails with the permission-denied
  error above on `rest-vps`; the same images' containers have been running
  for weeks on `restk-vps` without issue.

## Environment Details
- **Server/Host:** `rest-vps` (93.127.131.93), Docker 29.10.2.
- **Services Affected:** All 6 MLMS/Probitas backend containers (admin and
  agent API, worker, beat).
- **Related Components:** `tinotenda762/mlms-admin-api`,
  `tinotenda762/mlms-agent-api` Docker Hub images.
- **Time First Observed:** 2026-12-19, during rest-vps migration.

## Investigation Steps

### 1. Initial Diagnosis
First suspected the new host's default containerd-snapshotter-based
storage driver (vs. `restk-vps`'s classic `overlay2`) — confirmed via
`docker info` that `rest-vps` defaulted to `overlayfs` (containerd
snapshotter) while `restk-vps` uses `overlay2`. Disabled it
(`/etc/docker/daemon.json`: `{"features":
{"containerd-snapshotter": false}}`, `systemctl restart docker`) to match.
This did **not** fix the entrypoint error (though it was still a real
mismatch worth fixing, logged separately — see
"DevOps_and_Infrastructure/RESTK-VPS-2026-12-19-containerd-snapshotter-default.md"
if filed).

### 2. Root Cause Analysis
```bash
docker run --rm --entrypoint sh tinotenda762/mlms-admin-api:latest \
  -c 'ls -la /app/entrypoint.sh'
# -rw-r--r-- 1 root root 763 May 14  2026 /app/entrypoint.sh

docker inspect mlms-admin-worker --format '{{.Image}}'   # on restk-vps
docker inspect tinotenda762/mlms-admin-api:latest --format '{{.Id}}'  # on restk-vps
# identical sha256 — same image, same build, on both hosts
```

### 3. Key Findings
- The file lacks `+x` in the image layer itself — this is baked in at
  build time, not something that could've been lost in transit.
- `restk-vps`'s Docker/runc combination apparently does not enforce the
  executable bit the same way for exec-form `ENTRYPOINT` resolution that
  `rest-vps`'s does — this is the surprising, non-obvious part: the same
  broken image works on one host and not the other, with no image-side
  difference.

## Root Cause
The `mlms-admin-api`/`mlms-agent-api` image's Dockerfile builds
`entrypoint.sh` without ever `chmod +x`-ing it (or a `COPY` step dropped
the bit). This should fail everywhere per POSIX `execve()` semantics; it
only happened to "work" on `restk-vps` due to some host-level leniency
that was not investigated further (out of scope — not worth chasing when
the image itself is simply wrong).

## Prevention / Rule
**Guardrail:** Add `RUN chmod +x /app/entrypoint.sh` to the Dockerfile (or
fix whichever `COPY`/build step drops the bit), and add a CI step that
runs the built image's entrypoint directly (`docker run <image>`, not just
`docker build`) before pushing `latest` — a build succeeding is not proof
the image can actually start.

This closes the gap because the permission bit is invisible to `docker
build` success/failure; only actually trying to run the container surfaces
it, and CI should do that before any host does.

## Solution

### Immediate Fix
Overrode `entrypoint:` in `docker-compose.yml` on `rest-vps` for all 6
affected services to invoke the script via `bash` explicitly
(`entrypoint: ["bash", "/app/entrypoint.sh"]`), which only requires read
permission on the target file, not execute. Containers now start cleanly.

### Long-term Fix
Fix the image's Dockerfile to `chmod +x` the entrypoint script, so the
compose-level `bash` workaround on `rest-vps` can eventually be removed
(it's harmless to leave in place either way, but shouldn't be *required*).

## Prevention
- [ ] Add `chmod +x` to the Dockerfile for `mlms-admin-api`/`mlms-agent-api`
- [ ] Add a CI smoke-boot step (not just `docker build`) before push
- [ ] Documentation to update: none
- [ ] Code changes required: yes, in whichever repo builds these two images
      (not located/fixed in this session — out of scope for the migration)

## Related Issues
- None

## References
- None

---

**Resolved By:** Claude (Sonnet 5)
**Time to Resolution:** ~20 minutes (workaround only; root image not fixed)
