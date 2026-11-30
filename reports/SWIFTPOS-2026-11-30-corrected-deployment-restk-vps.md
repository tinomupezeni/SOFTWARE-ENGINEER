# SwiftPOS — Corrected Production Deployment to restk-vps

**Date:** 2026-11-30
**Project:** SwiftPOS
**Type:** Deployment correction
**Status:** Completed

## Summary
Corrected a wrong-host deployment from earlier the same session: SwiftPOS
had been deployed to `hbca-vps`, but `restk.tech` DNS actually wildcards
to a different shared host, `restk-vps` (159.198.42.231). Fully reverted
the `hbca-vps` deployment, then redeployed the same stack (Postgres hub
API, website with the signed release APK) to `restk-vps`, wired it into
that host's differently-structured Caddy gateway, and resolved an
unrelated Caddy in-memory ACME backoff that blocked certificate issuance
even after the Caddy config was correct. Both `swiftpos.restk.tech` and
`swiftpos-api.restk.tech` are now live and verified over HTTPS.

## Context / Trigger
The user caught the mistake immediately after the first deployment report
was written: "issues is we deployed in wrong vps its supposed to be
restk-vps not hbca-vps."

## Scope
Included: full revert of the `hbca-vps` deployment (containers, volumes,
images, Caddy config), redeploying the identical application stack to
`restk-vps`, adapting the production Compose overlay and Caddy routing to
that host's different conventions, and resolving the certificate issuance
failure that surfaced once routing was correct.

Excluded: no application-level changes — the Postgres migration, Android
signing, and website download wiring from the original (wrong-host) report
all carried over unchanged. DNS still was not touched (and, as it turned
out, didn't need to be — see Decisions & Findings).

## Method
1. Confirmed the correct host with `dig +short probitas.restk.tech` vs.
   `dig +short swiftpos.restk.tech` — the former resolved to `hbca-vps`
   (an explicit per-domain override), the latter to `restk-vps` (the
   actual `restk.tech` wildcard target), proving the earlier assumption
   ("add explicit DNS records pointing at hbca-vps") was built on a
   misread of how this domain's DNS actually works, not a missing DNS
   step at all.
2. Reverted `hbca-vps` completely and verified the revert (grep for
   `swiftpos` in the restored Caddyfile returned zero matches, images
   removed) before starting the corrected deploy, rather than leaving
   stale state on the wrong host.
3. Inspected `restk-vps` before changing anything: OS/disk/RAM headroom
   (notably much tighter than `hbca-vps` - ~450MB RAM free of 11GB, with
   active swap usage), the existing Caddy gateway's structure (a single
   hand-edited `Caddyfile` with `# --- <Project> managed block ---`
   delimiters per tenant, not a generated file), and its shared
   `shared-postgres`/`shared-redis` containers (used by some but not all
   tenants - dedicated per-project databases are equally conventional
   here, so SwiftPOS kept its own dedicated Postgres rather than adding a
   dependency on the shared one).
4. Treated the single-file Caddy bind mount with the documented care it
   needs: fetched the live file fresh immediately before editing (not
   reusing an earlier stale copy - one was caught and discarded this way,
   see Decisions & Findings), validated the rendered config with
   `caddy validate` before applying, wrote the change back with a
   truncate-in-place `cat > file` over SSH rather than `scp` (which writes
   via rename and would detach the bind mount), and kept a timestamped
   backup.
5. When certificates still didn't issue after a correct, validated
   reload, investigated with evidence before acting (checked for cert
   files, lock files, and log activity - found none of the three) rather
   than guessing, and asked the user explicitly before restarting the
   shared `caddy-proxy` container once a restart was identified as the
   only fix, since it briefly affects every other tenant on that gateway.

## Decisions & Findings
- **No DNS change was actually needed.** The original report's "add A
  records" follow-up was based on an incomplete read of
  `restk.tech`'s DNS: the domain wildcards to `restk-vps` by default, and
  only specific subdomains (like `probitas`) have their own override
  pointing elsewhere. Once deployed to the right host, the existing DNS
  already worked.
- **Dedicated Postgres over the host's `shared-postgres`:** kept SwiftPOS
  on its own Postgres container rather than the host-wide shared one,
  consistent with how most other tenants on this host are already set up
  (per-project `*-db` containers: `crm-db`, `maricho-production-db`,
  `lakeisha-db`, etc.), and avoiding adding SwiftPOS's schema into a
  shared instance's blast radius.
- **Caddy editing convention on this host is categorically different from
  `hbca-vps`:** a flat, hand-edited file with managed-block comments, no
  generator script, no blue/green color variables. Documented explicitly
  in `Project_Memory/SWIFTPOS/architecture/system-architecture.md` so a
  future agent doesn't reach for the HBEC pattern here by habit.
- **In-memory ACME backoff is a real, reproducible hazard** on a
  long-running Caddy process after a failed validation attempt against a
  domain - not specific to this mistake, but this mistake is exactly the
  kind of situation that triggers it (DNS pointing at a host before that
  host's Caddy config knows about the domain). See the dedicated bug-log
  entry.

## Changes Made
- Reverted on `hbca-vps`: `docker compose down -v` for the swiftpos
  project, removed `swiftpos-hub-api`/`swiftpos-website` images, restored
  `/opt/hbec/scripts/deploy/render-caddyfile.sh` from its pre-edit backup
  and re-ran it (validated + reloaded), removed the leftover backup file
  and `~/projects/swiftpos/` directory.
- `docker-compose.prod.yml`: retargeted from `hbec_edge-net` to
  `proxy-tier` (the network `caddy-proxy` actually lives on on
  `restk-vps`), committed and pushed.
- Transferred the repo + production `.env` + release APK/checksum to
  `~/projects/swiftpos` on `restk-vps` (same direct-transfer method as
  before, not `git clone` - no GitHub auth configured on this host
  either).
- Built and started `swiftpos-postgres`, `swiftpos-hub-api`,
  `swiftpos-website` on `restk-vps` - no port conflicts this time (the
  base compose file no longer publishes host ports at all, per the
  earlier bug-log fix).
- Appended a `# --- SwiftPOS managed block ---` section to
  `~/core/Caddyfile` on `restk-vps` for `swiftpos.restk.tech` and
  `swiftpos-api.restk.tech`, following that host's existing per-tenant
  convention. Took a timestamped backup first.
- `docker restart caddy-proxy` on `restk-vps` to clear the in-memory ACME
  backoff (confirmed with the user first; see the bug-log entry).

## Verification
- `docker exec caddy-proxy cat /etc/caddy/Caddyfile` on `hbca-vps` showed
  zero `swiftpos` matches after the revert.
- `docker exec caddy-proxy wget http://swiftpos-hub-api:8000/health` and
  `http://swiftpos-website:80/health` both succeeded from inside
  `restk-vps`'s gateway container, confirming internal routing before
  testing public HTTPS.
- After the `caddy-proxy` restart:
  `curl https://swiftpos.restk.tech/` → 200,
  `curl https://swiftpos-api.restk.tech/health` → 200 with the expected
  JSON body, and
  `curl -I https://swiftpos.restk.tech/downloads/swiftpos-latest.apk` →
  `content-length: 58872484` (the full, correct APK size).
- Confirmed sibling tenants on the same shared gateway were unaffected by
  the restart: `maricho.restk.tech` and `tesemarket.com` both returned 200
  immediately after.
- Noted, but explicitly did not investigate or fix (different project, no
  established dev-log convention for it in this repo): `lakeishacupcakery.co.zw`
  returns 502 due to a stale container name
  (`lakeishas-frontend` referenced in the Caddyfile vs. the actual running
  `lakeisha-frontend-1`) - confirmed pre-existing (4-week-old containers,
  error present in logs from before this session's restart) and unrelated
  to this work.

## Follow-ups / Deferred
- None blocking - SwiftPOS is live and verified on the correct host.
- Same deferred items as the original report still apply: CI/CD
  (GitHub Actions + GHCR + blue/green), the installation QR code, and the
  Android `applicationId` scaffold default.

## References
- `SWIFTPOS-2026-11-30-first-production-deployment-hbca-vps.md` (the
  superseded report - decisions on database/signing/deploy-style still
  apply from there)
- `DevOps_and_Infrastructure/SWIFTPOS-2026-11-30-compose-ports-empty-list-override-ignored.md`
- `DevOps_and_Infrastructure/SWIFTPOS-2026-11-30-caddy-in-memory-acme-backoff-after-wrong-host-deploy.md`
- `Project_Memory/SWIFTPOS/architecture/system-architecture.md` (updated
  same session with this host's deployment topology)

---

**Completed By:** Claude (session with tinomupezeni)
**Duration:** ~45 minutes (revert + redeploy + cert troubleshooting)
