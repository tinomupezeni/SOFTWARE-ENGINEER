# mywealth-vm's frontend build bakes VITE_API_URL to a domain that resolves to a different server

**Date:** 2026-11-29
**Project:** SWAP-O-SELL
**Environment:** Production (mywealth-vm)
**Severity:** High
**Status:** Fix identified, not yet applied (see below)

## Summary
`mywealth-vm`'s `.env.production` sets `VITE_API_URL=https://swaposell.hpc.ac.zw/api/`.
`swaposell.hpc.ac.zw` resolves to `102.217.49.126` — not `10.50.23.166`
(mywealth-vm's own address). Since `VITE_API_URL` is baked into the
storefront's JS bundle at build time as an **absolute** URL, any real
browser hitting `http://10.50.23.166:8080/` makes its API calls straight
to `102.217.49.126` instead of back to the same VM — a different server
entirely. The nginx `/api/` same-origin proxy
(`swappify-social-hub/nginx.conf`) that would otherwise handle this
cleanly is bypassed, because the JS never calls a relative path.

## Symptoms
Not yet reproduced against a live browser session (out of scope for this
pass — found by reading config, not by reproducing the failure). The
mechanism is unambiguous: an absolute cross-origin `VITE_API_URL` baked
into a build that's then served from a different IP.

## Environment Details
- **Server/Host:** `mywealth-vm` (`10.50.23.166`)
- **Services Affected:** storefront (`swappify-social-hub`) — all
  browser-side API calls
- **Related Components:** `/mnt/disk2/apps/swap-o-sell/.env.production`,
  `swappify-social-hub/Dockerfile` (bakes `VITE_API_URL` as a build arg),
  `swappify-social-hub/nginx.conf` (the same-origin `/api/` proxy this
  config bypasses)

## Investigation Steps

### 1. Initial Diagnosis
While building the CD pipeline for mywealth-vm (see
`reports/SWAP-O-SELL-2026-11-29-mywealth-vm-cd-pipeline.md`), read the
VM's live `.env.production` to template a correct one for the pipeline
and noticed `VITE_API_URL` pointed at a domain, not the VM's own address.

### 2. Root Cause Analysis
```bash
dig +short swaposell.hpc.ac.zw   # -> 102.217.49.126, not 10.50.23.166
cat swappify-social-hub/nginx.conf   # confirms /api/ -> same-origin proxy exists and is bypassed by an absolute URL
```

### 3. Key Findings
- `nginx.conf`'s own comment says the `/api/` proxy exists specifically
  "to avoid CORS entirely" via a same-origin relative path — the
  deployed config defeats that design by baking an absolute, wrong-host
  URL instead.
- This likely predates the Oct 24 deployment's own health checks, which
  verified `/api/health/` via direct `curl -H "Host: ..."` against the
  backend container, not a real browser load of the built JS bundle —
  so this never surfaced in those checks.

## Root Cause
`.env.production` on mywealth-vm was likely copied or adapted from
`restk-vps`'s `.env.production` (same `VITE_API_URL` domain pattern,
`swaposell.restksolutions.co.zw` / `swaposell.hpc.ac.zw`), without
updating it for the fact that mywealth-vm has no domain of its own.

## Prevention / Rule
**Guardrail:** `deploy/README.md`'s `.env.production` template for
mywealth-vm now documents `VITE_API_URL=/api/` (relative, same-origin)
explicitly, with an inline comment explaining why an absolute domain is
wrong here specifically. A host with no domain of its own should never
have an absolute `VITE_API_URL` in its template.

## Solution

### Immediate Fix (not yet applied — blocked by this session's own
permission guardrail against editing a live production file directly)
```bash
ssh mywealth-vm
cp /mnt/disk2/apps/swap-o-sell/.env.production{,.bak-$(date +%Y%m%d%H%M%S)}
sed -i 's|^VITE_API_URL=.*|VITE_API_URL=/api/|' /mnt/disk2/apps/swap-o-sell/.env.production
sed -i 's|^CORS_EXTRA_ORIGINS=.*|CORS_EXTRA_ORIGINS=http://10.50.23.166:8080,http://10.50.23.166:5174|' /mnt/disk2/apps/swap-o-sell/.env.production
sed -i 's|^DJANGO_ALLOWED_HOSTS=.*|DJANGO_ALLOWED_HOSTS=10.50.23.166,localhost,127.0.0.1,backend,db|' /mnt/disk2/apps/swap-o-sell/.env.production
```
Takes effect on the next deploy (image rebuild required — it's baked at
build time, not read at runtime).

### Long-term Fix
Covered by the guardrail above.

## Prevention
- [ ] Apply the fix on mywealth-vm (pending — user to run, or re-approve
      the assistant action)
- [x] Documentation updated (`deploy/README.md` template corrected)

## Related Issues
- `reports/SWAP-O-SELL-2026-11-29-mywealth-vm-cd-pipeline.md`

## References
- `swappify-social-hub/nginx.conf`
- `deploy/README.md`

---

**Resolved By:** Pending (identified by Claude Sonnet 5, with tinomupezeni)
**Time to Resolution:** Pending
