# Deploy Step Times Out Mid-Pull When All Images Rebuild

**Date:** 2026-11-29
**Project:** SAVENS-BLOG
**Environment:** CI (GitHub Actions) -> restk-vps
**Severity:** Medium
**Status:** Resolved

## Summary
Once all 8 service images actually rebuilt in the same CI run (which,
per `SAVENS-BLOG-2026-11-29-frontend-admin-ci-build-silently-broken.md`,
basically never happened before this session), the deploy step's
`docker compose pull` on the VPS routinely took longer than
`appleboy/ssh-action`'s default 10-minute `command_timeout`, aborting
the whole deploy script mid-pull with no containers ever stopped -
twice in a row.

## Symptoms
- Deploy job's SSH step log ends abruptly with
  `2026/11/29 14:3x:xx Run Command Timeout` partway through a
  `docker compose pull` image-layer download, with `down`/`up` never
  reached.
- Production remained on its previous images (no outage), but CI
  reported the run as a hard failure.

## Environment Details
- **Server/Host:** restk-vps (outbound bandwidth to Docker Hub is the
  limiting factor, not CPU/disk)
- **Services Affected:** CI/CD pipeline only; no production impact
  (failed mid-pull, before `down`)
- **Related Components:** `.github/workflows/deploy.yml`'s "Deploy to
  VPS via SSH" step (`appleboy/ssh-action@v1.0.3`)
- **Time First Observed:** 2026-11-29, twice in a row immediately
  after fixing the frontend/admin build issue (which, for the first
  time, made every one of the 8 images actually need re-pulling in a
  single run)

## Investigation Steps

### 1. Initial Diagnosis
`gh run view <id> --log-failed` showed large images (e.g. a ~79MB
layer) taking 30-90s+ each to download, well within what should
normally complete, but cumulatively across 8 services' worth of pulls
the full `docker compose pull` exceeded 10 minutes.

### 2. Root Cause Analysis
`appleboy/ssh-action@v1.0.3` defaults `command_timeout` to `10m` when
not explicitly set. Nothing in `deploy.yml` overrode it. Before this
session, `frontend`/`admin` never actually got new images pushed (see
linked issue), so a typical deploy only ever needed to pull a handful
of genuinely-changed images - never enough to approach 10 minutes.
Fixing the build issue made every deploy pull all 8 images every time,
which this VPS's bandwidth can't reliably finish inside the default
window.

### 3. Key Findings
- This wasn't a latent bug waiting to be hit at random - it was a
  direct, immediate consequence of fixing the CI build issue in the
  same session; worth noting so a future reader doesn't mistake the
  timeline as coincidental.

## Root Cause
`appleboy/ssh-action`'s default 10-minute `command_timeout` was
sufficient only because the frontend/admin build bug (separately
fixed this session) meant most deploys never had to re-pull most
images; once that bug was fixed, the deploy step's real pull time
exceeded the default timeout.

## Prevention / Rule
**Guardrail:** Any long-running remote script step (image pulls,
migrations, etc.) run via `appleboy/ssh-action` must set an explicit
`command_timeout` sized to a worst-case full run (all services
re-pulled), not left at the action's default - a CI linter rule
flagging an `appleboy/ssh-action` step with a `docker compose pull`
and no explicit `command_timeout` would catch this category directly.

This closes the gap because the specific failure was "default timeout
too short for the actual worst-case workload," and an explicit,
intentionally-sized timeout removes the silent default as a variable
entirely.

## Solution

### Immediate Fix
Added `command_timeout: 30m` to the "Deploy to VPS via SSH" step in
`.github/workflows/deploy.yml`. Verified the very next run completed
`pull` + `down` + `up` well within the new window.

### Long-term Fix
If VPS bandwidth remains the binding constraint as more services are
added, consider `docker compose pull --quiet` (less verbose output,
marginal) or pulling only the services whose images actually changed
(requires either tagging per-commit or diffing manifest digests before
pulling) rather than unconditionally pulling all 8 every deploy.

## Prevention
- [ ] Configuration changes needed - N/A (done)
- [ ] Monitoring/alerts to add - alert if a deploy run's duration trends
      up significantly, as an early warning before the timeout is hit
      again
- [ ] Documentation to update - N/A
- [x] Code changes required - done, see Immediate Fix

## Related Issues
- `SAVENS-BLOG-2026-11-29-frontend-admin-ci-build-silently-broken.md`

## References
- `.github/workflows/deploy.yml`

---

**Resolved By:** Tinotenda Mupezeni (with Claude Code)
**Time to Resolution:** ~10 minutes
