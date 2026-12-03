# GitHub Actions Billing Block Recurred — Deployed Manually via SSH

**Date:** 2026-12-03
**Project:** Swap-O-Sell
**Environment:** GitHub Actions / mywealth-vm
**Severity:** Medium
**Status:** Workaround Applied

## Summary

Pushing the nginx SPA-fallback fix (`3be5dd3`) to `main` triggered a
workflow run that ended `startup_failure` with zero jobs dispatched —
same signature as the 2026-10-15 billing-block incident
(`SWAP-O-SELL-2026-10-15-github-actions-billing-block.md`). The
self-hosted-runner CD pipeline therefore never ran, so the fix was
deployed manually over the existing SSH access to mywealth-vm instead.

## Symptoms

- `gh run list` showed the push's run as `completed` / `startup_failure`
  in ~0s.
- `gh run view <id> --json jobs` returned an empty `jobs` array — no job
  was ever created, not even to fail a step.
- `gh api .../runs/<id>/timing` returned an empty `billable` object.
- Identical shape to the earlier, separately-logged billing-block
  incident; this is the second occurrence of the same failure mode.

## Environment Details

- **Server/Host:** GitHub Actions (restk-solutions org), mywealth-vm
- **Services Affected:** `deploy` job in `.github/workflows/ci.yml`
  (backend/frontend/admin check jobs also never ran)
- **Related Components:** GitHub Actions billing/spending-limit gate
- **Time First Observed:** 2026-12-03

## Investigation Steps

### 1. Initial Diagnosis

`gh run list --branch main` showed `startup_failure` for the triggering
push, with no CI job breakdown.

### 2. Root Cause Analysis

Compared against the known billing-block signature from
2026-10-15: zero jobs dispatched, workflow YAML otherwise unchanged and
syntactically fine (confirmed by reading `.github/workflows/ci.yml`),
`gh api .../timing` showing empty billable data. Concluded this is a
recurrence of the account/org billing gate rather than a new workflow
bug — same class of failure, not re-diagnosed from scratch as a YAML
issue.

### 3. Key Findings

- `swap-o-sell/.github/workflows/ci.yml` itself was not the problem —
  no syntax change, same file that has run successfully many times.
  before.
- This confirms the billing gate is not a one-off: it can recur, and the
  manual-deploy path in `deploy/README.md` is a real, load-bearing
  fallback, not just documentation.
- Already-configured SSH access to `mywealth-vm` (`~/.ssh/config` host
  alias `mywealth-vm`) made the manual path fast: rsynced the clean,
  already-pushed local working tree directly to a scratch checkout on
  the VM (`/mnt/disk2/manual-deploy-swap-o-sell`) rather than trying to
  `git clone`/`git fetch` the private repo over HTTPS from the VM, which
  has no stored GitHub credentials.
- Ran `deploy/deploy-mywealth.sh` with `SWAPOSELL_SKIP_FETCH=1` (since
  the synced tree was already at the correct commit) and
  `SWAPOSELL_CONFIG_DIR=/mnt/disk2/apps/swap-o-sell`. Deploy succeeded;
  verified `RELEASE_SHA` updated to `3be5dd3` and the new nginx behavior
  live (`/assets/<missing>.js` → real `404`, not `index.html`).

## Root Cause

GitHub Actions execution is blocked for the `restk-solutions` org/account
again (billing or spending-limit gate), identical in shape to the
2026-10-15 incident. This is an account-level condition outside the
repo/workflow itself and cannot be fixed from the CLI/API available here
— it requires the account owner to resolve billing on github.com.

## Prevention / Rule

**Guardrail:** none added to code — this is an account-billing condition,
not a code or CI defect, so there is no config/guardrail that prevents it
from recurring. The operational guardrail is procedural: when a push's
workflow run shows `startup_failure` with an empty `jobs` array, treat it
as the billing-block signature first (cross-check against this entry and
the 2026-10-15 one) rather than re-debugging the workflow YAML, and fall
back to the documented manual-deploy path
(`deploy/README.md` → "Manual deployment") using the VM's own SSH access
rather than waiting on CI to recover.

## Solution

### Immediate Fix

Manually deployed via SSH: rsynced the local, already-pushed repo state
to a scratch directory on mywealth-vm and ran
`deploy/deploy-mywealth.sh` there with `SWAPOSELL_SKIP_FETCH=1`. Verified
`RELEASE_SHA` and live nginx behavior, then deleted the scratch checkout.

### Long-term Fix

None required in this codebase. If this recurs a third time, worth
flagging to the account owner as a standing billing issue rather than a
transient blip.

## Prevention

- [ ] Configuration changes needed — n/a (account-level)
- [ ] Monitoring/alerts to add — a CI-run failure alert distinguishing
      `startup_failure` from real job failures would help catch this
      faster next time
- [x] Documentation to update — this entry
- [ ] Code changes required — n/a

## Related Issues

- `DevOps_and_Infrastructure/SWAP-O-SELL-2026-10-15-github-actions-billing-block.md`
- `DevOps_and_Infrastructure/SWAP-O-SELL-2026-12-03-spa-fallback-served-stale-index-for-asset-urls.md`
  (the fix this deploy shipped)

## References

- `deploy/README.md` ("Manual deployment" section)
- `deploy/deploy-mywealth.sh`

---

**Resolved By:** Claude (session with tinomupezeni)
**Time to Resolution:** Same session
