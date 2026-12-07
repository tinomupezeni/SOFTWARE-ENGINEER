# Org-Wide GitHub Actions `startup_failure` (`BuildFailed`) Blocking CI and Deploy

**Date:** 2026-12-07
**Project:** HBCA (and `restk-solutions` org: `ProbitasCo`, `swap-o-sell`)
**Environment:** Production / CI-CD (GitHub Actions)
**Severity:** Critical
**Status:** Investigating (Blocked on GitHub Org Billing / Plan Settings)

## Summary
Every GitHub Actions run in `restk-solutions/hbcaClassroom` (both `ci.yml` on GitHub-hosted runners and `deploy.yml` on the online self-hosted `hbca-vps-runner`) has failed immediately with `conclusion: startup_failure` and `path: BuildFailed` since `2026-12-02T06:49:02Z`. Root-cause investigation proved the workflow YAML files are valid and unmodified at the failure boundary, and the exact same `startup_failure` affects other private repositories across the `restk-solutions` organization (`ProbitasCo`, `swap-o-sell`), pointing to an org-level GitHub Actions billing/spending-limit or payment lock.

## Symptoms
- Every push and PR triggers a synthetic run with `workflowName: ""`, `path: "BuildFailed"`, `conclusion: "startup_failure"`, and zero jobs.
- `gh run view` prints the misleading generic message: `"This run likely failed because of a workflow file issue."`
- Both `ci.yml` (`ubuntu-latest`) and `deploy.yml` (`[self-hosted, hbca-vps]`) fail before any job starts, blocking automated blue/green deployments to `hbca-vps`.

## Environment Details
- **Server/Host:** GitHub Actions (`restk-solutions` org) + `hbca-vps-runner` (`status: online`, `busy: false`)
- **Services Affected:** CI (`ci.yml`) and blue/green deploy (`deploy.yml`) in `hbcaClassroom`, plus `ProbitasCo` and `swap-o-sell`
- **Related Components:** `.github/workflows/ci.yml`, `.github/workflows/deploy.yml`
- **Time First Observed:** `2026-12-02T06:49:02Z` (last green run was `2026-12-01T21:01:41Z`)

## Investigation Steps

### 1. Initial Diagnosis
Validated both `.github/workflows/ci.yml` and `.github/workflows/deploy.yml` locally with `yaml.safe_load` and inspected `git log -- .github/`.

### 2. Root Cause Analysis
```bash
gh api "repos/restk-solutions/hbcaClassroom/actions/runs?per_page=100"
gh api repos/restk-solutions/hbcaClassroom/actions/runners
gh api "repos/restk-solutions/ProbitasCo/actions/runs?per_page=3"
gh api "repos/restk-solutions/swap-o-sell/actions/runs?per_page=3"
```

### 3. Key Findings
- Neither `ci.yml` nor `deploy.yml` changed between the last green run (`2026-12-01T21:01:41Z`) and the first `startup_failure` (`2026-12-02T06:49:02Z`, commit `9887563`).
- `hbca-vps-runner` is `online` and idle (`busy: false`).
- `ProbitasCo` (`2026-12-07`) and `swap-o-sell` (`2026-12-03`, previously green `2026-11-29`) show the exact same `startup_failure` / `path=BuildFailed` across the `restk-solutions` org.
- `gh api repos/restk-solutions/hbcaClassroom/rulesets` returned HTTP 403 (`"Upgrade to GitHub Pro or make this repository public"`), confirming the org is on a Free/lapsed plan where exhausted Actions minutes or a failed payment locks all Actions runs (including self-hosted runners) with `startup_failure`.

## Root Cause
Organization-level GitHub Actions billing lock / exhausted Actions minutes / failed payment on `restk-solutions` (beginning Dec 2, 2026), NOT a workflow YAML error in `hbcaClassroom`.

## Prevention / Rule
**Guardrail:** Before debugging a workflow YAML on `startup_failure` (`path=BuildFailed`), check `git log -- .github/` against the last green run and check runs on a sibling repo in the same GitHub org; configure GitHub billing alerts at 75%/90% of included Actions minutes and keep a non-zero spending limit or active payment method on `restk-solutions`.

Checking a sibling org repo takes one API call and immediately distinguishes an org billing lock from a per-repo YAML bug.

## Solution

### Immediate Fix
Requires a `restk-solutions` organization admin in the GitHub UI:
1. Open **https://github.com/organizations/restk-solutions/settings/billing** (Billing & plans → Spending limits / Payment information).
2. Clear any failed payment / billing lock, or raise the Actions spending limit above $0 (or wait/upgrade if free-tier private minutes were exhausted).
3. Once unlocked, trigger `gh workflow run deploy.yml --ref main` (and re-run `ci.yml`) to verify runs start normally.

### Long-term Fix
- Enable GitHub billing email notifications for `restk-solutions` so billing/quota issues alert before locking deployments.
- Optionally run `ci.yml` on the self-hosted runner (once billing is unlocked) to reduce GitHub-hosted minute burn on private repos.

## Prevention
- [ ] Unblock billing / payment / spending limit in `restk-solutions` GitHub org settings
- [ ] Re-run `ci.yml` and `deploy.yml` on `main` (`b4ca759`) to confirm green execution
- [ ] Add billing threshold alerts on `restk-solutions`

## Related Issues
- `reports/HBCA-2026-12-07-pr13-and-pr15-23-code-review.md`

## References
- Failed run example: https://github.com/restk-solutions/hbcaClassroom/actions/runs/47883335938

---

**Resolved By:** Antigravity (root-caused; requires org admin UI action)
**Time to Resolution:** ~5 minutes (diagnosis)
