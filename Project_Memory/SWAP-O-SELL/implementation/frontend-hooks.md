# SWAP-O-SELL — Frontend Hooks / Non-obvious Implementation Notes

**Last updated:** 2026-12-03

## Both nginx configs: `/assets/` paths are their own location block, never routed through the SPA fallback
The admin production image previously fell back to `index.html` for *any*
unmatched path, including requests for its own JS/CSS asset files under
`/admin/assets/...` — the server returned HTTP 200 with
`Content-Type: text/html` for a `.js` request, which the browser then
refused to execute as a module (`Unexpected token '<'`), producing a blank
page. See
`DevOps_and_Infrastructure/SWAP-O-SELL-2026-11-04-admin-spa-blank-page-under-admin-base-path.md`.

That first fix only addressed the admin app, and only the "unmatched path"
shape of the bug. A second, related shape hit the storefront on
2026-12-03: after a deploy, a client with a *stale cached* `index.html`
(referencing a previous build's hashed asset filenames, which no longer
exist in the new container) got the same MIME-type error, because the SPA
fallback also silently serves `index.html` for a missing-on-disk asset
path, not just an unmatched route. Fixed in both
`swappify-social-hub/nginx.conf` and `admin/nginx.conf`: `/assets/` (and
`/admin/assets/`) now have `try_files $uri =404;` (hard 404, never falls
back to `index.html`) plus long-lived immutable caching, and `index.html`
itself gets `Cache-Control: no-cache` so it can't outlive the assets it
references. If re-touching either nginx config, keep `/assets/` as its own
location block ahead of the catch-all SPA fallback — never let
`try_files ... /index.html` be the only rule in the file. See
`DevOps_and_Infrastructure/SWAP-O-SELL-2026-12-03-spa-fallback-served-stale-index-for-asset-urls.md`.

## Favicon resolution falls back to the domain root, not just the current app
Any app with no explicit `<link rel="icon">` (the admin SPA, historically)
will have the browser implicitly fetch `/favicon.ico` from the domain
root — which, behind a shared reverse proxy routing `/admin/*` and `/*` to
different containers, actually resolves to whatever the storefront serves
at its root, not anything admin-specific. The storefront still had the
original Lovable.dev scaffold favicon sitting in
`swappify-social-hub/public/favicon.ico`, so the admin app silently
inherited it. Fixed by giving the admin app (and replacing the storefront)
its own explicit icon. See
`Frontend_and_UI/SWAP-O-SELL-2026-11-04-admin-inherits-lovable-favicon-via-domain-root-fallback.md`.

## `ProductDetail.tsx` has no static/demo fallback by design
Do not reintroduce a `sampleProducts`-style static fallback here — a
missing/failed API response must render an explicit loading/not-found
state. This was a deliberate removal during the UUID migration, not an
oversight to "fix" by restoring it.
