# SWIFTPOS-2026-12-19-website-healthcheck-false-unhealthy

## Symptoms
`swiftpos-website` container shows `Status: unhealthy` in `docker ps` /
`docker inspect` continuously (46,554+ consecutive failing health checks on
the original `restk-vps` deployment, reproduced immediately on a from-scratch
rebuild on `rest-vps`), even though the site serves real production traffic
correctly end-to-end — `curl`/Caddy `reverse_proxy swiftpos-website:80`
return normal 200 responses with the actual page HTML throughout.

## Investigation Steps
- Confirmed via Caddy's own network (`docker exec caddy-proxy wget ...
  http://swiftpos-website:80/`) that the site genuinely works: full HTML
  response, no errors.
- Checked `docker inspect swiftpos-website --format '{{json .State.Health}}'`
  on both the original and the freshly rebuilt container — identical failure
  pattern: `wget: can't connect to remote host: Connection refused`.
- Checked `docker logs swiftpos-website` — the Nitro/Node SSR server reports
  `Listening on: http://localhost/ (all interfaces)` with no errors, and
  continues serving requests from other containers without issue throughout.
- Reviewed `website/Dockerfile`'s `HEALTHCHECK`: `wget --quiet --tries=1
  --spider http://localhost:80/`, run from inside the same container the
  server is running in.

## Root Cause
Not fully resolved — the external, cross-container route to the app (via
Caddy's docker network) works reliably, but the health check's own
*self*-request from inside the container consistently gets connection
refused. This points to the Nitro `node-server` preset's listener not
actually binding where `wget`'s `localhost` resolves inside the container
(e.g. an IPv6-only bind vs. `wget` preferring IPv4, or binding only to the
container's external-facing interface and not loopback) — but this wasn't
conclusively isolated since the app functions correctly for real traffic and
chasing it further was out of scope for the migration.

## Prevention / Rule
A health check should be verified against the actual bind, not assumed
correct because the app "listens on all interfaces" per a log line — verify
with `docker exec <container> wget --spider http://127.0.0.1:<port>/` *and*
`http://[::1]:<port>/` explicitly, since "all interfaces" can still exclude
one loopback family depending on the runtime's listen call.

## Solution
Not fixed — pre-existing on `restk-vps`, reproduced as-is on `rest-vps`
during migration. Since the site functions correctly for real traffic
(Caddy reaches it fine), this is a false-unhealthy status only, not a
functional outage, and was left unfixed as out of scope for the migration
itself. The `docker ps`/`docker inspect` health status for this container
should not be trusted as a liveness signal until this is fixed; Caddy routes
to it regardless of Docker's reported health since the compose file does not
condition routing on it.

## Long-term Fix
Investigate the Nitro `node-server` preset's actual bind address inside the
container (e.g. with `ss -tlnp` from inside), and either fix the health
check to target the address it actually binds, or fix the app to bind
consistently to both IPv4 and IPv6 loopback. Not attempted this session.
