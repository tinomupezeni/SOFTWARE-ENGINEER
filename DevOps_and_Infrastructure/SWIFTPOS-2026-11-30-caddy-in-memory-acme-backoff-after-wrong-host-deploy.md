# New Caddy domains got no certificate after a prior wrong-host deploy attempt

**Date:** 2026-11-30
**Project:** SwiftPOS
**Environment:** Production (restk-vps)
**Severity:** Medium
**Status:** Resolved

## Summary
SwiftPOS was first (mistakenly) deployed to `hbca-vps` and its Caddy
gateway was configured to serve `swiftpos.restk.tech` /
`swiftpos-api.restk.tech`, even though `restk.tech` actually wildcards by
DNS to a different host, `restk-vps`. Let's Encrypt's validation requests
for those domains landed on `restk-vps` (the real DNS target) instead,
where the domains weren't yet configured, so every validation attempt
failed. After the mistake was caught, `hbca-vps` was fully reverted and
the domains were correctly added to `restk-vps`'s Caddy config — but
certificate issuance still never happened there either, with no log
activity at all, leaving both domains permanently stuck on TLS handshake
errors.

## Symptoms
- `curl https://swiftpos.restk.tech/` failed with
  `TLS connect error: error:0A000438:SSL routines::tlsv1 alert internal error`
  even several minutes after the domain was correctly added to the host's
  Caddyfile and `caddy reload` succeeded with "Valid configuration".
- No certificate directory existed under
  `/data/caddy/certificates/acme-v02.api.letsencrypt.org-directory/` for
  either domain.
- No new log lines for either domain appeared in
  `/var/log/caddy/access.log` after the correct reload - not even a
  failed-attempt entry, despite several real browser/curl connection
  attempts to that domain in the interim.
- Older log lines (from the window the DNS still pointed at this host but
  the Caddyfile didn't yet have these domains) showed repeated ACME
  HTTP-01 and TLS-ALPN-01 challenge failures:
  `"error":"no information found to solve challenge for identifier: swiftpos.restk.tech"`.

## Environment Details
- **Server/Host:** restk-vps (159.198.42.231), shared multi-tenant Docker
  host, `caddy-proxy` container with 7+ weeks of continuous uptime
- **Services Affected:** swiftpos.restk.tech, swiftpos-api.restk.tech (TLS
  only - internal container routing and HTTP were unaffected)
- **Related Components:** `caddy-proxy` (Caddy 2, CertMagic's automatic
  HTTPS), `~/core/Caddyfile`
- **Time First Observed:** 2026-11-30, during the corrected deploy attempt

## Investigation Steps

### 1. Initial Diagnosis
Confirmed the Caddyfile edit was live and valid
(`docker exec caddy-proxy cat /etc/caddy/Caddyfile` showed the new
`swiftpos.restk.tech` / `swiftpos-api.restk.tech` blocks, `caddy validate`
passed), and confirmed internal routing worked
(`docker exec caddy-proxy wget http://swiftpos-website:80/health`
succeeded) - ruling out a config or networking problem.

### 2. Root Cause Analysis
```bash
docker exec caddy-proxy find /data/caddy/certificates -iname '*swiftpos*'
docker logs caddy-proxy --since 5m
docker exec caddy-proxy tail -50 /var/log/caddy/access.log | grep -i swiftpos
```
No certificate existed, and no new log activity at all for these domains
since the reload - meaning Caddy wasn't even attempting issuance, not that
it was failing. Compared against `maricho.restk.tech` (a working sibling
domain on the same host, same Caddyfile pattern, no DNS-01/wildcard setup)
confirmed the normal automatic-HTTPS mechanism does work on this host in
general.

### 3. Key Findings
- The only plausible explanation consistent with "zero log activity,
  zero cert, zero lock file" is an in-memory retry/backoff state inside
  CertMagic (Caddy's TLS automation library), set from the earlier failed
  validation attempts against this exact host for these exact domain
  names, before they were in this host's Caddyfile at all.
- This backoff state lives in the running process's memory, not under
  `/data/caddy/locks/` (checked - no lock file existed for either
  domain), so a config reload (`caddy reload` / admin API `/load`) does
  not clear it - only stopping and restarting the process does.
- Confirmed resolved: restarting `caddy-proxy`
  (`docker restart caddy-proxy`) caused both domains to obtain valid
  certificates within ~15 seconds of the container coming back up, with no
  further Caddyfile changes.

## Root Cause
A long-running Caddy process can end up in a state where it will not even
attempt a new ACME issuance for a given domain, with no corresponding log
output, after enough failed validation attempts for that exact domain
earlier in the process's lifetime (here, caused by a prior deploy mistake
sending ACME challenges to a host that didn't yet know about the domain).
This in-memory backoff state outlives a Caddy config reload and is only
cleared by a full process restart.

## Prevention / Rule
**Guardrail:** Before configuring a new domain on any shared Caddy
instance, verify with `dig +short <domain>` that DNS already points at
*that* host - don't configure a shared, long-lived gateway for a domain
whose DNS target hasn't been confirmed yet, since a failed attempt against
the wrong host can poison issuance for that domain even after it's fixed
on the right host, requiring a shared restart to fully clear.

This closes the gap because it prevents the ACME-failure-under-wrong-DNS
condition from ever occurring in the first place, rather than requiring a
shared-impact restart to recover from it after the fact.

## Solution

### Immediate Fix
```bash
docker restart caddy-proxy
```
Confirmed both domains obtained certificates and returned HTTP 200 within
~15 seconds; confirmed sibling tenants on the same gateway (maricho,
tesemarket.com) were unaffected after the brief restart.

### Long-term Fix
None needed beyond the guardrail above - this is an inherent CertMagic
behavior, not a misconfiguration to "fix" structurally.

## Prevention
- [x] Configuration changes needed - N/A, no config change, a restart
- [ ] Monitoring/alerts to add - could add an alert for "domain configured
      but no cert obtained after N minutes," not built this session
- [x] Documentation to update -
      `Project_Memory/SWIFTPOS/architecture/system-architecture.md` now
      documents this host's Caddy editing hazards and this specific
      pitfall
- [ ] Code changes required - N/A

## Related Issues
- Caused by, and only possible because of, the same-session mistake of
  initially deploying to `hbca-vps` instead of `restk-vps` - see
  `reports/SWIFTPOS-2026-11-30-first-production-deployment-hbca-vps.md`
  for the full deployment account.
- `SWIFTPOS-2026-11-30-compose-ports-empty-list-override-ignored.md` - a
  separate, unrelated pitfall hit earlier in the same deployment.

## References
- `~/core/Caddyfile` on restk-vps
- `/var/log/caddy/access.log` inside the `caddy-proxy` container

---

**Resolved By:** Claude (session with tinomupezeni), restart confirmed
with the user first since `caddy-proxy` is shared infrastructure
**Time to Resolution:** ~20 minutes from symptom to confirmed fix
