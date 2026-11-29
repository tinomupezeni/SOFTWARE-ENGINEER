# Several backend routes (upload, search, images, feed, ...) stuck in an infinite HTTPS redirect loop

**Date:** 2026-11-29
**Project:** SAVENS-BLOG
**Environment:** Production (`restkblog.restksolutions.co.zw`, hosted on
the shared `restk-vps` — the same Caddy instance also serves ~15
unrelated client projects: Lakeisha, TESE, MLMS, CRM, ProjectFlow,
Maricho, swap-o-sell, Sandton UMC, Sentinel, and more)
**Severity:** Critical
**Status:** Resolved

## Summary
`POST /upload/image/` (and every other backend route not explicitly
listed in the live Caddy config — `/search/`, `/images/`, `/feed/`,
`/ai/`, `/user/`, `/users/`, `/follow/`, `/messages/`, `/accounts/`,
`/analytics/`, `/recommendations/`, `/health/`) was stuck in an infinite
301 redirect to itself on the live production blog, discovered while
building `savens-blog-mcp` (an MCP server to publish guides to the
blog). `/blog/`, `/login/`, `/blogs/`, `/signup/`, `/profiles/`,
`/api/`, and `/admin/` all worked correctly the entire time — this was
never a global outage, only specific routes, which is exactly what made
it non-obvious.

## Symptoms
- `curl -X POST https://restkblog.restksolutions.co.zw/upload/image/`
  returns `301 Moved Permanently` with `Location:` pointing at the
  *exact same URL* — looping forever (a real HTTP client eventually
  fails with "too many redirects").
- Cache-busting with a fresh random query string made no difference —
  ruling out a caching-layer artifact.
- `/blog/posts/`, `/login/` on the same domain worked correctly
  (`401`/`400` as expected) the whole time.

## Environment Details
- **Server/Host:** `restk-vps`, domain `restkblog.restksolutions.co.zw`
- **Services Affected:** inline image uploads for blog posts (the
  original symptom); also search, the notifications/discovery-adjacent
  routes, user/follow/messages, analytics, recommendations, and the
  bare `/health/` check — any route proxied through the generic nginx
  regex block rather than Caddy's explicit per-route list.
- **Related Components:** `restk-vps`'s live Caddy config
  (`/home/winstontino/core/Caddyfile`, bind-mounted into the
  `caddy-proxy` container — a **shared, hand-maintained ops file, not
  the one in any project's repo**), `apps/web/nginx.conf` (the
  `savens-frontend` container's nginx, baked in at image-build time),
  Django's `SECURE_SSL_REDIRECT`/`SECURE_PROXY_SSL_HEADER`.

## Investigation Steps

### 1. Initial Diagnosis
First reproduced with a raw `curl -X POST .../upload/image/`, confirming
an exact self-redirecting 301 independent of request body or a fresh
cache-busting query string.

### 2. Root Cause Analysis
Isolated layer by layer, from the outside in, each step controlling for
one variable at a time:
1. Confirmed the repo's committed nginx config (`apps/web/nginx.conf`,
   identical to the live file inside the running `savens-frontend`
   container — `diff` showed zero differences) looked correct: the
   regex location block covering `/upload/` etc. does set
   `proxy_set_header X-Forwarded-Proto $scheme;`, same as the working
   routes.
2. `docker exec caddy-proxy nginx -s reload` inside the frontend
   container (to rule out stale in-memory worker config) made no
   difference — ruling that theory out cleanly (confirmed via fresh
   worker PIDs post-reload).
3. Hit the Django backend directly (bypassing both Caddy and nginx)
   with headers manually controlled: with `X-Forwarded-Proto: https`
   set, **every** route (including `/upload/image/`) returned a correct
   `401`/`404` — no redirect. Without that header, **every** route
   redirected. This proved Django itself has no path-specific bug —
   the issue is entirely about which header value actually reaches it
   on the real request path.
4. Fetched the **live** Caddyfile directly from the `caddy-proxy`
   container's bind mount (`/home/winstontino/core/Caddyfile` on the
   VPS host) and diffed it against the repo's `infra/Caddyfile` — found
   they are **completely different files**. The repo's copy is stale
   and unused; the real config is hand-maintained directly on the
   shared VPS, serving many other unrelated projects on the same Caddy
   instance.
5. The live Caddyfile explicitly proxies `/blogs*`, `/blog/*`,
   `/login*`, `/signup*`, `/profiles*`, `/api/*`, `/admin/*` **directly**
   to `savens-backend:8000`. Every other path (including `/upload/*`)
   falls through to the domain's catch-all
   `handle { reverse_proxy savens-frontend:80 }` — an *extra* hop
   through the frontend container's nginx, which then re-proxies to the
   same backend via its own `X-Forwarded-Proto $scheme` — but since the
   Caddy→nginx hop itself is plain HTTP internally, nginx's `$scheme`
   is "http", **overwriting** the header Caddy had already set
   correctly on the original hop. Routes Caddy proxies directly never
   take this detour and never hit the bug.

## Root Cause
The live, hand-maintained Caddy config for this domain explicitly lists
only a subset of the backend's actual routes. Every route *not* on that
list silently takes a second hop through the frontend's nginx before
reaching the backend, and that second hop's `proxy_set_header
X-Forwarded-Proto $scheme;` clobbers the correct value Caddy (the actual
TLS terminator) had already set on the first hop — making Django's
`SECURE_SSL_REDIRECT` middleware permanently (and incorrectly) treat
every such request as insecure, triggering its own redirect, forever,
since the redirect target suffers the identical problem on retry.

## Prevention / Rule
**Guardrail:** before trusting any project's deployment-config repo
files (Caddyfile, nginx.conf, docker-compose) as ground truth on a
shared VPS, diff them against what's actually bind-mounted/running —
`docker inspect <container> --format '{{json .Mounts}}'` to find the
real path, then `diff` it against the repo. A shared ops file edited
directly on the host, outside any project's own version control, is
exactly the kind of drift that makes "the committed config looks fine"
a misleading signal.

A more specific guardrail for this exact class of bug: any route that
needs to go from Caddy to a Django backend should be proxied to it
**directly**, never routed through an intermediate nginx hop that
recomputes `X-Forwarded-Proto` from its own connection scheme — that
hop will always get it wrong when the intermediate service itself isn't
the TLS terminator.

## Solution

### Immediate Fix
Added one new Caddy route (a named matcher, since `handle` doesn't
accept multiple bare path arguments directly) inside the existing
`restkblog.restksolutions.co.zw { ... }` block, proxying every
previously-uncovered backend path prefix straight to
`savens-backend:8000`, matching the pattern already used for
`/blog/*` etc.:
```caddyfile
@other_backend_routes path /upload* /images* /search* /ai* /feed* /user* /users* /follow* /messages* /accounts* /analytics* /recommendations* /health*
handle @other_backend_routes {
    reverse_proxy savens-backend:8000
}
```
Backed up the live file first (`Caddyfile.bak-20261129130615`,
alongside the host's existing backup history), validated with
`caddy validate --config /etc/caddy/Caddyfile`, then reloaded with
`caddy reload` (zero-downtime — confirmed by testing every other
Caddy-hosted domain on the same instance immediately after:
`tesemarket.com` still `200`; `swaposell.restksolutions.co.zw`
returning no response was independently confirmed as a pre-existing,
unrelated DNS gap — that domain doesn't resolve to anything at all
right now, consistent with swap-o-sell's production deploy target
having moved to `mywealth-vm` earlier the same session — not caused by
this change).

### Verification
- `POST /upload/image/`, `/search/`, `/feed/` all now return correct
  Django responses (`401`/`404`) instead of looping.
- `/blog/posts/`, `/login/` (previously-working routes) unaffected.
- End-to-end: `savens-blog-mcp`'s `publish_guide` tool successfully
  created a real draft post (id 15, `mcp-publish-test-safe-to-delete`)
  with an inline image uploaded and confirmed reachable
  (`200`, `image/png`).

### Long-term Fix
Covered by the guardrail above. Worth separately deciding whether to
bring the live Caddyfile under version control (even just a periodic
sync into the repo, since it's currently undocumented drift that every
project sharing this VPS is exposed to) — not done as part of this fix,
flagged as a follow-up.

## Prevention
- [x] Configuration changes required (Caddyfile route added)
- [ ] The live, shared Caddyfile on `restk-vps` still isn't tracked in
      any repo — consider bringing it under version control given how
      many projects depend on it and how easily it drifts from what any
      one project's own repo assumes.

## Related Issues
- Found while building/testing `savens-blog-mcp` (new project, same
  session) — see `Project_Memory/SAVENS-BLOG-MCP/MAIN.md`.

## References
- `/home/winstontino/core/Caddyfile` (live, on `restk-vps` — not in any repo)
- `apps/web/nginx.conf` (savens-blog repo — correct, not the cause)
- `apps/api-core/posts/views/blog.py::ImageUploadView`
- `apps/api-core/savens/settings.py` (`SECURE_SSL_REDIRECT`, `SECURE_PROXY_SSL_HEADER`)

---

**Resolved By:** tinomupezeni (with Claude Sonnet 5)
**Time to Resolution:** ~1 hour
