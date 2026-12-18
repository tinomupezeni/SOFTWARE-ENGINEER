# Monitor dashboard crashes on alerting path: missing `ssh2` dependency

**Date:** 2026-12-18
**Project:** RESTK-VPS (project-command-center, the Sentinel monitoring dashboard)
**Environment:** Production (discovered while rebuilding the image from source on the new rest-vps during a VPS migration)
**Severity:** Medium
**Status:** Workaround Applied (not fixed — pre-existing in the repo, logged for visibility)

## Summary
The `project-command-center` dashboard (container `restk-command-center`)
throws an unhandled `ERR_MODULE_NOT_FOUND` for the `ssh2` package whenever
its alerting server-side module is invoked. The page itself (login,
dashboard shell) still serves fine over HTTP — this only breaks whatever
feature exercises `alerting.server`.

## Symptoms
- `docker logs restk-command-center` shows:
  ```
  [unhandledRejection] Error [ERR_MODULE_NOT_FOUND]: Cannot find package
  'ssh2' imported from /app/.output/server/_ssr/alerting.server-*.mjs
  ```
- Homepage (`/`) and `/login` redirect/render correctly (HTTP 307 → 200),
  so this wasn't noticed in casual use.

## Environment Details
- **Server/Host:** Found on `rest-vps` (93.127.131.93) while rebuilding the
  image fresh from `tinomupezeni/project-command-center` as part of the
  restk-vps → rest-vps migration; the same bug is latent in the image
  already running on `restk-vps` (`project-command-center-restk-command-center:latest`),
  since it's the same source.
- **Services Affected:** Sentinel monitoring dashboard's alerting feature.
- **Related Components:** `project-command-center` repo, Nuxt/Nitro SSR build.
- **Time First Observed:** 2026-12-18, during rest-vps migration.

## Investigation Steps

### 1. Initial Diagnosis
Rebuilt the dashboard from source (`docker compose build` from the cloned
repo) and brought it up on rest-vps; `docker logs` immediately showed the
unhandled rejection on startup/first request.

### 2. Root Cause Analysis
```bash
grep -n "ssh2" package.json Dockerfile   # no output — not declared anywhere
```

### 3. Key Findings
- `ssh2` is imported by a server-side alerting module (`alerting.server-*.mjs`)
  but is not listed in `package.json` dependencies at all.
- This means the dependency was either removed at some point without
  removing its usage, or was always missing and the alerting feature has
  never actually worked in production.

## Root Cause
Code path references a package that isn't declared as a dependency, so any
environment doing a clean `npm install`/production build (rather than
reusing a `node_modules` that happened to have it from some other install)
will hit this at runtime instead of at build/lint time.

## Prevention / Rule
**Guardrail:** Add a CI step that runs `node --check` / a production
`npm ci --omit=dev` install followed by a smoke boot of the server output,
so a module resolution failure surfaces in CI rather than silently at
runtime in whichever feature happens to hit it first.

This closes the gap because the failure only ever showed up when the
alerting code path executed at runtime — a build-time dependency-resolution
check would have failed immediately on `ssh2` not being installable.

## Solution

### Immediate Fix
None applied — the dashboard is otherwise fully functional (homepage,
login, container monitoring, which is its primary purpose for this
migration). Not blocking the rest-vps migration.

### Long-term Fix
In the `project-command-center` repo: either add `ssh2` to
`package.json` dependencies if the alerting feature (presumably SSH-based
remote checks) is meant to work, or remove the dead import if it's
unused/abandoned.

## Prevention
- [ ] Add `ssh2` to package.json, or remove the dead alerting-server import
- [ ] Monitoring/alerts to add: none needed beyond the guardrail above
- [ ] Documentation to update: none
- [ ] Code changes required: yes, in `project-command-center` (not this session's scope)

## Related Issues
- None

## References
- Repo: `tinomupezeni/project-command-center`

---

**Resolved By:** Claude (Sonnet 5)
**Time to Resolution:** N/A — logged, not fixed (out of scope for the migration task)
