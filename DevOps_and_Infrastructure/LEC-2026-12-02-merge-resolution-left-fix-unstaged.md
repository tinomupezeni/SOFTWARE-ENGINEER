# Merge-conflict resolution left an unconflicted file's fix unstaged

**Date:** 2026-12-02
**Project:** LEC Biotec (lec-biotech-ascend)
**Environment:** CI (GitHub Actions), caught before merge
**Severity:** Low
**Status:** Resolved

## Summary
While resolving PR #69's merge conflict against `main`, an import-path fix
made to a file that was *not itself conflicted* (no `<<<<<<<` markers) was
edited in the working tree but never `git add`ed, so the merge commit
silently kept the stale import. CI's typecheck caught it; a follow-up
commit fixed it before merging.

## Symptoms
- CI's `Verify (build · types · lint · unit · security)` job failed fast
  (~58s — too fast to be the test suite) with:
  `error TS2307: Cannot find module './useReveal' or its corresponding
  type declarations.` in `apps/storefront/src/features/marketing/useSlideshow.ts`.

## Environment Details
- **Server/Host:** GitHub Actions, PR #69's CI run
- **Services Affected:** none (caught pre-merge)
- **Related Components:** `apps/storefront/src/features/marketing/useSlideshow.ts`,
  the `winston/LEC-096-hero-carousel-mobile-grid` branch's merge of `main`
- **Time First Observed:** 2026-12-02, during `/code-review`-driven merge
  of PR #69

## Investigation Steps

### 1. Initial Diagnosis
`git merge origin/main --no-commit --no-ff` on PR #69's branch produced
four conflicts: three real content conflicts (`CataloguePage.tsx`,
`ShopGrid.tsx`, `HeroSection.tsx`) plus a modify/delete on
`useSlideRotation.ts` (deleted by this branch, modified by `main`'s
LEC-109 relocation of `useReveal` to `src/hooks/`). Fixed
`useSlideshow.ts`'s import from `"./useReveal"` to `"@/hooks/useReveal"`
at the same time, since it also needed the relocation — but that file had
no conflict markers of its own.

### 2. Root Cause Analysis
```bash
git show <merge-commit> --stat | grep useSlideshow   # file not listed
git show <merge-commit>:.../useSlideshow.ts | head -5 # still "./useReveal"
```
Only `git add` was run on the three files `git status` listed as
conflicted (`U` state). `useSlideshow.ts` was never in that conflicted
set — git's merge machinery had already resolved it cleanly to HEAD's
content (since `main` never touched it) — so an edit made to it in the
working tree *after* the merge started sat unstaged, and `git commit`
used the index's (unedited) version.

### 3. Key Findings
- Conflict markers (`<<<<<<<`) are not the only thing worth re-staging
  during a merge: any file edited by hand while conflicts are open needs
  its own explicit `git add`, conflicted or not.
- CI's typecheck job caught this in under a minute, before the slower
  unit/E2E jobs even started — worth noting as evidence the typecheck
  step is cheap and fast to fail on.

## Root Cause
A file edited during merge-conflict resolution, but not itself one of the
files `git status` reported as `U` (unmerged), was never staged before
`git commit`, so the merge commit silently reverted to the pre-edit
content.

## Prevention / Rule
**Guardrail:** after resolving a merge and before committing, run
`git diff --cached --stat` against the full set of files touched (not
just the conflicted ones) and confirm every hand-edit is reflected in the
diff that will actually be committed — or more simply, `git add -u`
(or `git add <specific paths>` covering every file touched, not only the
conflicted ones) before `git commit` on a conflict resolution.
This closes the gap because the bug was specifically a file that *looked*
already resolved (no `U` status) but held an unstaged edit.

## Solution

### Immediate Fix
```bash
git add apps/storefront/src/features/marketing/useSlideshow.ts
git commit -m "fix(frontend): stage the useSlideshow.ts import-path fix from the main merge"
git push
```
Re-ran CI; the new run was fully green, then the PR was merged.

### Long-term Fix
No code change needed — a process note (above) for future merge-conflict
resolutions in this and other repos.

## Prevention
- [ ] Configuration changes needed — none
- [ ] Monitoring/alerts to add — none
- [x] Documentation to update — this entry; also noted in
      `Project_Memory/LEC/MAIN.md`
- [ ] Code changes required — none

## Related Issues
- PR #69 (`winston/LEC-096-hero-carousel-mobile-grid`), LEC-096
- `Frontend_and_UI/LEC-2026-12-02-tynwald-branch-count-stale-copy.md` (found in the same review pass)

## References
- CI run: `apps/storefront` typecheck job, PR #69

---

**Resolved By:** Claude (Sonnet 5), with tinomupezeni
**Time to Resolution:** Same session (caught by CI before merge; ~1 follow-up commit)
