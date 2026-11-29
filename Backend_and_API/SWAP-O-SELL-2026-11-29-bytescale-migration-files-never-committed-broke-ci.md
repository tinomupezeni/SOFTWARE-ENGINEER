# The entire Bytescale -> MinIO migration's app files were never committed, breaking CI

**Date:** 2026-11-29
**Project:** SWAP-O-SELL
**Environment:** Development / CI
**Severity:** Critical
**Status:** Resolved

## Summary
`modules/utils/{__init__,apps,urls,views}.py`, the `bytescale_client.py`
removal, and the matching settings/urls/requirements/docker-compose
changes for the Bytescale -> MinIO image-pipeline migration (started
earlier in this same session) were built, tested locally, and referenced
by multiple later commits — but the files themselves were never actually
`git add`ed in any commit. They sat as untracked/unstaged local changes
the entire time. A fresh clone (i.e. every CI run, and the real
production deploy target) was missing `modules/utils/views.py` and
`modules/utils/urls.py` entirely.

## Symptoms
- `python manage.py test` in GitHub Actions failed with
  `AttributeError: module 'modules.utils' has no attribute 'views'`
  (surfaced through this session's own new API tests, which `patch()`
  that module).
- Had this gone unnoticed, the real failure mode would have been worse:
  `swaposell/urls.py`'s `path('api/media/', include('modules.utils.urls'))`
  would have raised `ModuleNotFoundError` at Django startup on the actual
  production deploy target, since `modules.utils.urls` wouldn't exist.

## Environment Details
- **Server/Host:** GitHub Actions (discovered), would have also broken
  `mywealth-vm` production
- **Services Affected:** the entire backend (app fails to start without
  these files, not just the media-serving route)
- **Related Components:** `backend/modules/utils/`, `backend/swaposell/settings.py`,
  `backend/swaposell/urls.py`, `backend/requirements.txt`, `docker-compose.yml`

## Investigation Steps

### 1. Initial Diagnosis
While building the mywealth-vm CD pipeline, pushed to `main` to test the
new workflow and watched the `backend` CI job fail with an
`AttributeError` pointing at a module that should unambiguously exist.

### 2. Root Cause Analysis
```bash
git ls-files backend/modules/utils/
git status --porcelain backend/modules/utils/
```
Confirmed `__init__.py`, `apps.py`, `urls.py`, `views.py` were untracked,
and `bytescale_client.py`'s deletion was unstaged — despite three earlier
commits in this same session (`520af29`, `b402509`, `9d5bd4d`) that built
on top of this exact migration and assumed these files existed.

## Root Cause
Each of those three earlier commits deliberately staged only the specific
files relevant to its own change (per a "keep commits atomic/scoped"
discipline), and the broader Bytescale-migration diff was explicitly
left out of scope each time on the assumption it belonged to "earlier,
pre-existing uncommitted work" — without ever separately verifying that
work had, in fact, been committed by someone at some point. It hadn't.

## Prevention / Rule
**Guardrail:** before treating a set of local changes as "someone else's
earlier pending work, out of scope for this commit," verify with
`git log -S` or `git log --follow` on at least one of those files that
they were ever actually committed — don't infer it from the fact that
other, dependent code already assumes they exist. Code depending on a
file is not evidence the file is tracked.

## Solution

### Immediate Fix
Committed the complete, previously-missing diff in `7e9dbf5`: the four
`modules/utils/*.py` files, the `bytescale_client.py` removal, and the
settings/urls/requirements/docker-compose changes together, as one
commit (since splitting a migration that was never committed at all
would have been artificial).

### Long-term Fix
Covered by the guardrail above.

## Prevention
- [x] Code changes required (files committed)
- [ ] CI check to add — a "does `git status --porcelain` report anything
      besides the current commit's intended scope" pre-push sanity check
      would have caught this; not currently automated.

## Related Issues
- `reports/SWAP-O-SELL-2026-11-29-mywealth-vm-cd-pipeline.md`

## References
- `backend/modules/utils/__init__.py`, `apps.py`, `urls.py`, `views.py`
- Commit `7e9dbf5`

---

**Resolved By:** tinomupezeni (with Claude Sonnet 5)
**Time to Resolution:** ~15 minutes
