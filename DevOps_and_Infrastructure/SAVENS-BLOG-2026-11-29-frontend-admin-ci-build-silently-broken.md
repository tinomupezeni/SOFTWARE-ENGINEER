# frontend/admin Docker Images Have Been Failing to Build in CI Silently

**Date:** 2026-11-29
**Project:** SAVENS-BLOG
**Environment:** CI (GitHub Actions)
**Severity:** High
**Status:** Resolved

## Summary
`build-all`'s `frontend` and `admin` matrix entries in
`.github/workflows/deploy.yml` had been failing on every run since the
pipeline was added - both Dockerfiles expect a pre-built `dist/`
directory that neither the Dockerfile nor the workflow ever creates
(`dist/` is gitignored). In practice this meant every push to `main`
only ever actually rebuilt 6 of the 8 production images; frontend/admin
deploys were happening manually and out-of-band (see `QUICK-DEPLOY.md`,
`full-deploy.sh` in the repo root), with nobody tracking that the
official pipeline for those two services was dead.

## Symptoms
- Pushing a frontend-only change (a CSS fix) and expecting CI/CD to
  deploy it; `gh run list` showed the `admin` and (cascaded by matrix
  cancellation) `frontend`/other matrix jobs failing immediately.
- `docker build ./apps/web` / `./apps/admin` fails instantly with
  `COPY dist /usr/share/nginx/html: "/dist": not found`.

## Environment Details
- **Server/Host:** GitHub Actions runners (build), not VPS-specific
- **Services Affected:** `apps/web`, `apps/admin` Docker images
- **Related Components:** `.github/workflows/deploy.yml`,
  `apps/web/Dockerfile`, `apps/admin/Dockerfile`
- **Time First Observed:** 2026-11-29, while deploying an unrelated
  ShareDialog CSS fix

## Investigation Steps

### 1. Initial Diagnosis
`gh run list --workflow=deploy.yml --limit 3` showed the two most
recent prior runs (back to 2026-05 and 2026-06) were *also* failures -
this wasn't a new regression from today's push.

### 2. Root Cause Analysis
```bash
gh api repos/.../actions/jobs/<admin-job-id>/logs
```
showed the exact failure:
```
#8 [4/5] COPY dist /usr/share/nginx/html
#8 ERROR: failed to calculate checksum ...: "/dist": not found
```
Both Dockerfiles' own comments said *"Requires 'npm run build' to be
run locally first (Turbo handles this)"* - the workflow never does
this; it just runs `docker build-push-action` with `context:
./apps/web` (or `./apps/admin`) directly, which has no build step and
no access to the monorepo root (needed anyway, since both apps depend
on `@savens/ui`/`@savens/types` workspace packages via `pnpm`).

### 3. Key Findings
- The workflow's `build-all` job has run green-looking "success" badges
  historically only because the *other* 6 services (which don't depend
  on `dist/`) always succeeded, while frontend/admin failures were
  presumably accepted/ignored and worked around via manual deploys.
- Fixing this requires a multi-stage Dockerfile (Node+pnpm+turbo build
  stage, then the existing nginx serving stage) with the monorepo root
  as build context, since `apps/web`/`apps/admin` alone can't resolve
  their workspace dependencies.

## Root Cause
`apps/web/Dockerfile` and `apps/admin/Dockerfile` were single-stage,
nginx-only Dockerfiles that assumed a pre-built `dist/` would already
be present in the build context - true only for a manual local
`pnpm build` + `docker build` workflow, never true for the GitHub
Actions matrix job that built these images automatically.

## Prevention / Rule
**Guardrail:** Any Dockerfile that `COPY`s a build output directory
(`dist/`, `build/`, etc.) must build that output itself in an earlier
stage (multi-stage build) rather than assume it exists in the context -
a CI step (or even a simple `docker build --no-cache` smoke test
per-service on every PR, not just on `main` push after the fact) would
have caught this before merge instead of after N months of silent
drift between "what CI claims to deploy" and "what's actually running
in production".

This closes the gap because the failure mode (missing build output)
cannot recur once the Dockerfile builds its own output; a smoke-test-on-PR
guardrail catches it even if a future Dockerfile reintroduces the
same assumption some other way.

## Solution

### Immediate Fix
Rewrote both Dockerfiles as multi-stage: a `node:22-alpine` + `pnpm`
(via corepack) + `turbo`-aware build stage that copies the monorepo's
workspace manifests, installs with `pnpm install --frozen-lockfile
--filter <app>...`, copies source, and runs `pnpm --filter <app>
build`; followed by the original nginx stage, now `COPY
--from=build`. Updated `deploy.yml`'s matrix so `frontend` and `admin`
build with `context: .` (repo root) and an explicit `dockerfile:`
field, instead of a per-service context. Verified both images build
and serve correctly with `docker build -f apps/<app>/Dockerfile .`
locally, confirmed the fix bundle is actually present in the built JS,
before pushing.

### Long-term Fix
Consider a PR-triggered (not just push-to-main) build-only smoke test
for all 8 matrix services, so a broken image build is caught before
merge rather than discovered the next time someone pushes a frontend
change and watches `main`'s pipeline fail.

## Prevention
- [ ] Configuration changes needed - N/A (fixed)
- [ ] Monitoring/alerts to add - alert on `main`'s workflow conclusion
      so a red run doesn't go unnoticed for months again
- [ ] Documentation to update - `QUICK-DEPLOY.md`/`full-deploy.sh`'s
      manual-deploy instructions are now stale given CI can build these
      images itself; worth revisiting but out of scope here
- [x] Code changes required - done, see Immediate Fix

## Related Issues
- `SAVENS-BLOG-2026-11-29-admin-container-stale-nginx-conf-bind-mount.md`
- `SAVENS-BLOG-2026-11-29-deploy-ssh-command-timeout-too-short.md`

## References
- `.github/workflows/deploy.yml`
- `apps/web/Dockerfile`, `apps/admin/Dockerfile`

---

**Resolved By:** Tinotenda Mupezeni (with Claude Code)
**Time to Resolution:** ~30 minutes
