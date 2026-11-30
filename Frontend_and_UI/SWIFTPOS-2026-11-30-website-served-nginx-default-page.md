# Website served nginx's default page instead of the real site in production

**Date:** 2026-11-30
**Project:** SwiftPOS
**Environment:** Production (restk-vps)
**Severity:** High
**Status:** Resolved

## Summary
After deploying the website container to production, `swiftpos.restk.tech`
served nginx's own stock "Welcome to nginx!" page instead of the actual
SwiftPOS site. The repo's `website/Dockerfile` built the site as a static
nginx image, but the TanStack Start app is configured (via Lovable's
`@lovable.dev/vite-tanstack-config`) to build for a Cloudflare Workers
runtime by default, which only emits static assets into `.output/public`
— not a rendered `index.html`. nginx's `COPY` of that directory therefore
never overwrote the base image's own default `index.html`, since the
build output didn't contain one.

## Symptoms
- `curl https://swiftpos.restk.tech/` returned the literal nginx default
  welcome page ("If you see this page, nginx is successfully installed
  and working...").
- Caddy routing, container health, and internal connectivity all checked
  out fine (`docker exec caddy-proxy wget http://swiftpos-website:80/`
  showed the same nginx default page, ruling out a reverse-proxy issue).
- `docker exec swiftpos-website ls -la /usr/share/nginx/html/` showed most
  files with the current build's timestamp, but `index.html` (and
  `50x.html`) still carried the base `nginx:alpine-slim` image's original
  build date — the giveaway that `COPY --from=builder /app/.output/public
  /usr/share/nginx/html` never touched those two files.

## Environment Details
- **Server/Host:** restk-vps (159.198.42.231)
- **Services Affected:** swiftpos-website
- **Related Components:** `website/Dockerfile`, `website/vite.config.ts`
  (via `@lovable.dev/vite-tanstack-config`), Nitro/TanStack Start build
- **Time First Observed:** 2026-11-30, first time the production URL was
  actually opened/curled after deployment

## Investigation Steps

### 1. Initial Diagnosis
Ruled out Caddy/routing first (confirmed healthy internal routing via
`docker exec caddy-proxy wget http://swiftpos-website:80/`, which returned
the same wrong content — proving the problem was inside the website
container itself, not the gateway).

### 2. Root Cause Analysis
```bash
docker exec swiftpos-website cat /usr/share/nginx/html/index.html   # literal nginx default page
docker exec swiftpos-website ls -la /usr/share/nginx/html/           # index.html dated to base image build, not our build
```
Rebuilt locally with `bun run build` and inspected `.output/public/` -
confirmed it contained only static assets (`assets/`, `downloads/`,
`_headers`, `robots.txt`, icons) and **no `index.html`**. Checked
`vite.config.ts`: it uses `@lovable.dev/vite-tanstack-config`, whose
comment block states nitro defaults to a Cloudflare target, and the Nitro
build log explicitly printed
`[nitro] ◐ Building [Nitro] (preset: cloudflare-module, ...)`.

### 3. Key Findings
- A Cloudflare Workers (`cloudflare-module`) Nitro build is designed to
  render pages per-request inside the Workers runtime; it intentionally
  does not prerender a static `index.html` into `.output/public`.
- `docker COPY` of a directory merges into an existing destination
  directory without deleting files the source doesn't have - so nginx's
  own default `index.html`/`50x.html` silently survived, with no build or
  deploy error anywhere to signal the mismatch.
- Rebuilding with `NITRO_PRESET=node-server` instead produces a real,
  self-hostable Node server (`.output/server/index.mjs`) that correctly
  renders the page per-request and serves the same static assets -
  verified locally (`node .output/server/index.mjs`, confirmed real page
  HTML, correct APK download size, and a 200 on `/`).

## Root Cause
`website/Dockerfile` assumed the TanStack Start build produces a fully
static site servable by nginx. It does not, by this project's own default
build configuration (Cloudflare Workers target) - the build only produces
per-request-rendering server code plus static assets, and nginx silently
masked the mismatch instead of failing.

## Prevention / Rule
**Guardrail:** Any Dockerfile that serves a framework's build output
statically must be verified by actually curling the built, running
container for real page content (not just a 200/health status) before
first production deploy - a static-serve Dockerfile for an SSR-targeted
build will "succeed" at every build/health-check step while silently
serving the base image's own default page.

This closes the gap because the earlier verification steps in this
project's own deploy process (container health checks, internal
`wget`/`curl` for `/health`) all passed despite this bug - none of them
inspected actual page *content*, only HTTP status codes.

## Solution

### Immediate Fix
Changed `website/Dockerfile` to build with `NITRO_PRESET=node-server` and
run `node .output/server/index.mjs` directly instead of nginx; removed
the now-unused `website/nginx.conf`.

```bash
docker compose -f docker-compose.yml -f docker-compose.prod.yml build --no-cache website
docker compose -f docker-compose.yml -f docker-compose.prod.yml up -d --force-recreate website
```

### Long-term Fix
None needed structurally — the Node SSR server is the correct, supported
way to self-host this Lovable-managed TanStack Start app outside
Cloudflare Workers.

## Prevention
- [x] Configuration changes made (Dockerfile rewritten)
- [ ] Monitoring/alerts to add — a content-aware smoke test (e.g. grep the
      homepage for an expected string) after each deploy would have caught
      this immediately; not built this session
- [x] Documentation to update —
      `Project_Memory/SWIFTPOS/architecture/system-architecture.md`
- [ ] Code changes required — N/A beyond the Dockerfile

## Related Issues
- Found immediately after
  `SWIFTPOS-2026-11-30-caddy-in-memory-acme-backoff-after-wrong-host-deploy.md`
  was resolved, during the user's own first real visit to the live site.

## References
- `website/Dockerfile`
- `website/vite.config.ts`
- `reports/SWIFTPOS-2026-11-30-corrected-deployment-restk-vps.md`

---

**Resolved By:** Claude (session with tinomupezeni)
**Time to Resolution:** ~25 minutes from report to verified fix
