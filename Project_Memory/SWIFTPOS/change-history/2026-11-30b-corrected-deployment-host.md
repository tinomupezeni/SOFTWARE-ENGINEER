# 2026-11-30 (same day, follow-up) — Corrected deployment host

**What changed:** The first production deployment (same day, see
`2026-11-30-first-production-deployment.md`) targeted `hbca-vps`, which
turned out to be the wrong host — `restk.tech` DNS wildcards to
`restk-vps`, not `hbca-vps` (only `probitas.restk.tech` has an explicit
override pointing at `hbca-vps`). User caught this immediately. Fully
reverted `hbca-vps` and redeployed to `restk-vps`, which has a materially
different shared-infrastructure setup (flat hand-edited Caddyfile instead
of a generator script, different Docker network name, much tighter
RAM headroom).

**Why:** Wrong assumption about which host `restk.tech` DNS actually
pointed at, made before checking with `dig`.

**Files/memory updated as a result:**
- `MAIN.md` — Current State corrected to describe `restk-vps`
- `architecture/system-architecture.md` — Deployment topology section
  rewritten for `restk-vps`'s actual conventions (flat Caddyfile with
  managed-block markers, `proxy-tier` network, single-file bind-mount
  editing hazard, in-memory ACME backoff pitfall)
- `architecture/database-architecture.md` — host reference corrected

**Full detail:** see
`../../../reports/SWIFTPOS-2026-11-30-corrected-deployment-restk-vps.md`
(and the now-superseded
`../../../reports/SWIFTPOS-2026-11-30-first-production-deployment-hbca-vps.md`)
and the related bug-log entry,
`../../../DevOps_and_Infrastructure/SWIFTPOS-2026-11-30-caddy-in-memory-acme-backoff-after-wrong-host-deploy.md`.

**Outstanding at end of session:** none — both
`swiftpos.restk.tech` and `swiftpos-api.restk.tech` verified live over
HTTPS on the correct host.
