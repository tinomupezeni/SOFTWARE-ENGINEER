# SPA Fallback Served index.html for Missing Hashed Asset URLs

**Date:** 2026-12-03
**Project:** Swap-O-Sell
**Environment:** Production (mywealth-vm)
**Severity:** Medium
**Status:** Resolved

## Summary

After a deploy, users with a stale cached `index.html` referencing
previous-build hashed asset filenames (e.g. `index-abc123.js`) got a blank
screen with the browser console error: `Failed to load module script:
Expected a JavaScript-or-Wasm module script but the server responded with a
MIME type of "text/html"`. Both `swappify-social-hub/nginx.conf` and
`admin/nginx.conf` used an unscoped SPA fallback that caught requests for
assets no longer present on disk and served `index.html` (`text/html`) for
them instead of 404ing.

## Symptoms

- Blank page on load after a new deploy, for some users/browsers.
- Console error about a module script receiving `text/html` MIME type.
- Hard refresh (bypassing cache) immediately fixed it for the affected
  client — confirming the root asset files were fine, only the cached
  `index.html` was stale.

## Environment Details

- **Server/Host:** mywealth-vm, nginx containers for `frontend`
  (swappify-social-hub, port 8080) and `admin` (port 5174)
- **Services Affected:** Both static frontends
- **Related Components:** `swappify-social-hub/nginx.conf`,
  `admin/nginx.conf`, Vite hashed build output
- **Time First Observed:** 2026-12-03

## Investigation Steps

### 1. Initial Diagnosis

User reported a blank screen with the module-MIME-type console error on the
deployed site.

### 2. Root Cause Analysis

Both nginx configs used:
```
location / { try_files $uri $uri/ /index.html; }
```
with no carve-out for the `/assets/` (or `/admin/assets/`) path. This
pattern is correct for client-side route fallback, but it also silently
rewrites a request for a *missing* hashed JS/CSS chunk into a 200 response
of `index.html`. A browser holding a cached `index.html` from the previous
build requests that build's asset filenames, which no longer exist after a
new deploy overwrote `dist/assets/`, and gets HTML back where it expected a
JS module.

### 3. Key Findings

- Hard refresh fixed it instantly for the user → confirmed stale cached
  `index.html`, not a broken build.
- Neither nginx config excluded asset paths from the SPA fallback.
- Neither config set an explicit no-cache header on `index.html`, so it was
  free to be cached by the browser for an arbitrary length of time while
  referencing an older build's asset filenames.

## Root Cause

The SPA fallback (`try_files ... /index.html`) was not scoped away from the
hashed asset path, so a request for a build asset that no longer exists
(because the browser's cached HTML predates the latest deploy) silently
succeeds with the wrong MIME type instead of 404ing, and `index.html` itself
had no cache-control header forcing revalidation.

## Prevention / Rule

**Guardrail:** `/assets/` (and `/admin/assets/`) now have their own
`location` block with `try_files $uri =404;` — a missing hashed asset is a
hard 404, never routed through the SPA fallback. `index.html` is served
with `Cache-Control: no-cache`, while `/assets/` gets long-lived immutable
caching — the standard pairing so `index.html` can never reference an asset
set older than what the browser is allowed to keep.

This closes the gap structurally: even if a client's `index.html` ever goes
stale again (CDN edge, proxy, whatever), it will be forced to revalidate
before serving, and if it still somehow requests a vanished asset, that now
fails loudly (404) instead of silently returning the wrong content type.

## Solution

### Immediate Fix

User hard-refreshed; page loaded correctly, confirming the diagnosis.

### Long-term Fix

Added to `swappify-social-hub/nginx.conf`:
```nginx
location /assets/ {
    try_files $uri =404;
    add_header Cache-Control "public, max-age=31536000, immutable" always;
}
location = /index.html {
    add_header Cache-Control "no-cache" always;
}
```
Added the equivalent (`/admin/assets/`, `= /admin/index.html`) to
`admin/nginx.conf`.

## Prevention

- [x] Configuration changes made (both nginx configs)
- [ ] Monitoring/alerts to add
- [x] Documentation to update (this entry)
- [ ] Code changes required

## Related Issues

- `DevOps_and_Infrastructure/SWAP-O-SELL-2026-11-04-admin-spa-blank-page-under-admin-base-path.md`
  (different root cause: admin `base` path misconfiguration, not asset
  cache-fallback)

## References

- `swappify-social-hub/nginx.conf`
- `admin/nginx.conf`

---

**Resolved By:** Claude (session with tinomupezeni)
**Time to Resolution:** Same session
