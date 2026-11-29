# Shared Article Links Show Site Logo/Tagline Instead of Post Preview

**Date:** 2026-11-29
**Project:** SAVENS-BLOG
**Environment:** Production
**Severity:** Medium
**Status:** Resolved

## Summary
Sharing an article link (e.g. on WhatsApp) always unfurled as the generic
"REST-K | RESTK Solutions Pvt Ltd" site logo/tagline, never the actual
post's title, excerpt, or featured image - for every article, with no
variation.

## Symptoms
- Pasting any `/article/<slug>` link into WhatsApp (or any other
  link-unfurling client) shows the REST-K planet logo, the generic site
  title, and the generic site description instead of the post's own
  title/excerpt/image.

## Environment Details
- **Server/Host:** restkblog.restksolutions.co.zw (frontend + backend,
  both behind Caddy on the shared `restk-vps`)
- **Services Affected:** `apps/web` (SPA), `apps/api-core` (backend)
- **Related Components:** `apps/web/index.html`,
  `apps/web/src/app/routes.tsx` (`/article/:slug`),
  `apps/web/src/features/articles/pages/Article.tsx`
- **Time First Observed:** Reported by user 2026-11-29

## Investigation Steps

### 1. Initial Diagnosis
Checked `apps/web/index.html` - it has a single, fixed `<title>` and
`<meta name="description">` for the whole SPA, no per-route Open Graph
tags, and no `react-helmet`/equivalent anywhere in `apps/web/src`.

### 2. Root Cause Analysis
The article page (`Article.tsx`) fetches post data and renders it
entirely client-side via React Router - there is no server-side
rendering or static per-route HTML. Link-unfurling crawlers
(WhatsApp, Facebook, Twitter/X, Slack, Telegram, LinkedIn, Discord)
never execute a page's JavaScript; they only read whatever HTML the
server returns for that URL. For every route, including `/article/*`,
that HTML is the exact same static `index.html` shell with the site's
fixed title/description/icon - so every article looked identical when
shared, regardless of which post it was.

### 3. Key Findings
- This is not fixable purely client-side (e.g. updating `document.title`
  after fetch) - unfurling bots don't run JS at all.
- The SPA has no SSR/prerendering layer, so the fix has to happen at the
  server/proxy level for crawler traffic specifically, without changing
  the experience for real (human) visitors, who should keep getting the
  normal client-rendered SPA.
- While implementing the fix, hit the *same* X-Forwarded-Proto
  redirect-loop bug previously fixed for `/upload`, `/search`, etc. (see
  `SAVENS-BLOG-2026-11-29-upload-and-other-routes-infinite-redirect-loop.md`)
  in a new spot: the new backend route is only reachable via an
  *internal* nginx `rewrite ... last` (never a fresh request back out
  through Caddy), so adding it to Caddy's direct-to-backend allowlist
  alone wasn't sufient - nginx's own `proxy_set_header
  X-Forwarded-Proto $scheme` inside the frontend container re-derives
  the header from nginx's own plain-HTTP listener instead of passing
  through the (correct) header Caddy already set on the original
  request, so Django's `SECURE_SSL_REDIRECT` 301-looped on every hit.

## Root Cause
Primary: the SPA is 100% client-rendered with a single static
`index.html`, so crawlers that don't execute JS always see the same
generic site-wide meta tags for every route, article pages included.

Secondary (hit while fixing the primary issue): nginx's
`X-Forwarded-Proto $scheme` pattern breaks for any route whose only path
to the backend is an *internal* nginx rewrite rather than a fresh
request through Caddy, because `$scheme` reflects nginx's own (plain
HTTP) listening scheme, not the original client scheme Caddy already
determined and forwarded.

## Prevention / Rule
**Guardrail:** Any new backend-proxied route added to
`apps/web/nginx.conf` must set `proxy_set_header X-Forwarded-Proto
$http_x_forwarded_proto;` (pass through), never `$scheme` - a code-review
checklist item / grep-based CI check for `X-Forwarded-Proto \$scheme` in
this file would catch a regression of either bug at review time instead
of production.

This closes the gap because it's the exact literal pattern (`$scheme`
instead of passthrough) that caused both the original upload/search loop
and this one - a direct lint-style check for it is more durable than
relying on the Caddy allowlist alone, since that allowlist only helps
routes a crawler/browser *requests directly*, not routes nginx reaches
via its own internal rewrite.

## Solution

### Immediate Fix
1. Added `ArticleSocialPreviewView` (`apps/api-core/posts/views/blog.py`,
   route `/social-preview/article/<slug>/`) - server-renders
   `og:title`/`og:description`/`og:image`/`twitter:*` tags from the
   post's real data, plus a `meta http-equiv="refresh"` to the real SPA
   route for any human who opens the link directly. Added
   `FRONTEND_URL` setting to build the absolute URLs it needs.
2. `apps/web/nginx.conf`: `/article/:slug` now detects known crawler
   User-Agents and internally rewrites just those requests to the new
   backend route; every other visitor is unaffected and still gets the
   normal SPA `try_files` fallback.
3. Hit the redirect loop (see Key Findings) - fixed two ways, both
   needed:
   - Added `/social-preview*` to the live Caddyfile's
     `@other_backend_routes` matcher on `restk-vps` (for any request
     that reaches `/social-preview/` directly, bypassing the frontend
     container).
   - Changed the new nginx location's `X-Forwarded-Proto` from `$scheme`
     to `$http_x_forwarded_proto` (for the actual crawler path, which
     reaches this location via nginx's own internal rewrite and never
     goes back out through Caddy, so the allowlist change alone didn't
     cover it).
4. Verified live with `curl -A "WhatsApp/2.23.20.0" .../article/<slug>`
   returning the correct per-article tags, and `curl -A "Mozilla/5.0"`
   on the same URL still returning the normal SPA shell.

### Long-term Fix
If/when this SPA moves to SSR (Next.js, Remix, or similar), this whole
crawler-detection layer becomes unnecessary - every route would render
real per-page meta tags for everyone, not just detected bots. Not
undertaken now; out of scope for this fix.

## Prevention
- [ ] Configuration changes needed - N/A (already applied)
- [ ] Monitoring/alerts to add - consider alerting on backend 3xx rates
      spiking on any new route, which would have caught this redirect
      loop automatically
- [x] Documentation to update - cross-referenced from
      `Project_Memory/SAVENS-BLOG/MAIN.md`
- [x] Code changes required - done, see Immediate Fix

## Related Issues
- `SAVENS-BLOG-2026-11-29-upload-and-other-routes-infinite-redirect-loop.md`
  (same root-cause family, different route)

## References
- `apps/web/src/app/routes.tsx`
- `apps/web/src/features/articles/pages/Article.tsx`
- `apps/api-core/posts/views/blog.py`
- `apps/web/nginx.conf`
- Live Caddyfile on `restk-vps`: `/home/winstontino/core/Caddyfile`

---

**Resolved By:** Tinotenda Mupezeni (with Claude Code)
**Time to Resolution:** ~1 hour
