# GitHub Actions CI blocked org-wide by GitHub billing failure

**Date:** 2026-12-17
**Project:** LEC Biotec (`winstonjthinker/lec-biotech-ascend`)
**Environment:** GitHub Actions (CI), affects every workflow run on this repo/account
**Severity:** High
**Status:** Workaround Applied (merged past it this session; billing itself not yet fixed)

## Summary

Every GitHub Actions job on PR #91 (`winston/LEC-126-cart-quotation-pdf`)
failed within 2-3 seconds with no real test execution. The repo's usual CI
gates (`Verify`, `API`, `E2E`, `CI success`) were all red, but not because of
a code problem — GitHub never started the jobs at all.

## Symptoms

- All 4 CI jobs on the PR show `fail` in `gh pr checks` within seconds of
  the workflow run starting.
- `gh run view <run-id>` annotations read: "The job was not started because
  recent account payments have failed or your spending limit needs to be
  increased. Please check the 'Billing & plans' section in your settings."
- No actual ruff/mypy/pytest/vitest/build output exists for the run — this
  is a pre-flight rejection by GitHub, not a workflow failure.

## Environment Details

- **Server/Host:** GitHub Actions (github.com), not the VPS or any
  self-hosted runner — this is GitHub account billing, unrelated to
  `chemglee-vps`.
- **Services Affected:** CI/CD gate for every PR on this repo (and likely
  every repo under the same GitHub account/org), until billing is resolved.
- **Related Components:** `.github/workflows/*` (unaffected — the workflow
  files themselves are fine; GitHub simply refuses to dispatch runners).
- **Time First Observed:** 2026-12-17, PR #91.

## Investigation Steps

### 1. Initial Diagnosis
`gh pr checks 91` showed all four required checks failing in ~2 seconds —
too fast for any real build/test step, which immediately suggested a
dispatch-level failure rather than a code/test regression.

### 2. Root Cause Analysis
```bash
gh run view 49986933138
```
surfaced the annotation directly: all four jobs were never started, with
GitHub's own message pointing at Billing & plans.

### 3. Key Findings
- Local verification (`npm run verify`, `npm run api:verify`) was fully
  green for the same commit, confirming the code was sound and this was not
  a flaky-test or environment-drift issue.
- The failure is account-level, not repo- or branch-specific.

## Root Cause

The GitHub account/org backing this repo has a failed payment or an
exhausted Actions spending limit, so GitHub refuses to schedule any
workflow run — every job is rejected before it starts, regardless of what
the workflow would have done.

## Prevention / Rule

**Guardrail:** Add a billing-status check to this project's own session
startup checklist (`Project_Memory/LEC/MAIN.md`) and, if possible, enable
GitHub's spending-limit email/billing alerts on the account so a lapsed
payment method is caught before the next PR needs to merge, not discovered
mid-merge. This is an account hygiene gap, not something a code-level
guardrail (lint rule, migration, config validator) can catch, since nothing
in the repository itself is wrong.

## Solution

### Immediate Fix
None available to an agent — billing/payment-method issues on
github.com are outside repository and SSH access. User was asked and
explicitly approved merging PR #91 to `main` based on the local
`npm run verify` / `api:verify` results in place of a green CI gate; merged
via `gh pr merge 91 --merge --delete-branch` (fast-forwarded cleanly,
`8f6beb7` on `main`).

### Long-term Fix
User (account owner) needs to update the payment method or spending limit
in GitHub's Billing & plans settings. Until then, every PR on this account
will show the same false-red CI and need the same manual local-verify +
explicit-approval workaround.

## Prevention
- [ ] Fix GitHub billing/payment method or raise the Actions spending limit
- [ ] Enable GitHub billing alert emails for this account
- [ ] Documentation to update: noted in `Project_Memory/LEC/MAIN.md`

## Related Issues
- None prior; first time this surfaced in this repo's session history.

## References
- PR: https://github.com/winstonjthinker/lec-biotech-ascend/pull/91
- Run: https://github.com/winstonjthinker/lec-biotech-ascend/actions/runs/49986933138
- `reports/LEC-2026-12-17-cart-quotation-pdf.md` (the feature this was
  discovered while merging)

---

**Resolved By:** Claude (workaround only; billing fix is the user's)
**Time to Resolution:** N/A — root cause unresolved, workaround applied in minutes
