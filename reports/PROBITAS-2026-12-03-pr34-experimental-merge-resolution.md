# Merge-conflict resolution: PR #34 (slices 23-28) into origin/experimental

**Date:** 2026-12-03
**Project:** PROBITAS (AgriCredit)
**Type:** Merge / integration
**Status:** Completed, merged to `experimental` (PR #34) & `main` (PR #38, `7a385ea`), and deployed to production (`blue` at `sha-7a385ea`)

## Summary
Resolved a 35-file merge conflict from `git merge origin/experimental` into
`slice/23-supplier-portal-web` (the branch backing PR #34). The two branches
had diverged before Slice 21/22 (experimental's mockup-accurate rewrite of
the shell/approvals/schedule/remittance screens) and independently built
overlapping features. All conflicts were resolved, `make schema` was
re-run, and the full backend + frontend verification suites passed. The
result was committed as a genuine merge commit (not squashed), not pushed.

## Context / Trigger
User was mid-merge with 35 unmerged files and asked for the conflicts to be
resolved without re-running or aborting the merge, verified, then committed
(but not pushed) once clean.

## Scope
Included: all 35 conflicted paths (backend bff/views/urls/serializers/
selectors, frontend screens and their tests, generated API schema files,
seed/demo scripts, misc docs/memory files). Excluded: pushing, opening/
merging the PR, any production/deployment change — explicitly out of scope
per the user's instructions.

## Method
Split the 35 files into four disjoint groups (frontend screens; backend
bff/selectors combining-merge; credit/inventory selectors + seed scripts
reconciliation; misc files) and ran four parallel fork agents, each with
full background on which side (HEAD vs MERGE_HEAD) should generally win and
why. Verified each group's output myself afterward rather than trusting the
agents' self-reports at face value — in particular, re-diffed the frontend
screen files against both parents because the task briefing's assumption
(two independent from-scratch rewrites) turned out not to hold for every
file.

## Decisions & Findings
- For `GrowerPage.tsx`, `ApprovalsPage.tsx`, `SchedulePage.tsx`,
  `RemittancePage.tsx`, `RemittancesPage.tsx`: the premise that both sides
  built these from scratch was wrong. `git diff MERGE_HEAD HEAD` showed only
  small (4-11 line) diffs — HEAD was effectively experimental's base plus a
  handful of PR #34 additions (e.g. GrowerPage's registration-progress
  link). So keeping HEAD wholesale (what the frontend fork agent did) was
  correct in substance, not a deviation from the intended policy.
- Backend combining-merge (`views.py`, `urls.py`, `serializers.py`,
  `screens/shell.py`, `growers/selectors.py`, `reporting/selectors.py`,
  `screens/remittances.py`, `screens/schedules.py`): experimental's side of
  every conflicted hunk was empty — these files/regions simply didn't exist
  on experimental yet. The sub-agent's first automated pass left a
  duplicate `return` in `remittances_screen()`; caught and fixed before I
  verified with `ast.parse`.
- `credit/selectors.py`, `inventory/selectors.py`, `bff/screens/growers.py`,
  `seed_demo.py`, `demo_otp.py`: checked the specific commits named in the
  task brief (e063c0c, 6442451) — neither actually touches these files.
  Experimental's own history for these scripts (cfb20fe, 50d0ec1) predates
  and is a strict subset of HEAD's fix commit 528210a, so HEAD's versions
  were kept wholesale (verified byte-for-byte against `git show :2:<path>`).
- Misc files (`.gitignore`, `e2e/prototype.spec.ts`, `api/evidence.ts`,
  `docs/prototype.md`, the slice-16 memory-intelligence session file,
  `tsconfig.tsbuildinfo`, `test_slice_17_schedules_screen.py`): resolved as
  unions/supersets; the memory-intelligence file got an appended "Slice
  21/22" entry describing experimental's work, synthesized from the task
  description rather than experimental's own commit messages (flagged for
  the user to double-check wording, though the factual content — that
  Slice 21/22 rewrote these screens to match mockups — is correct).

## Changes Made
Merge commit `9b75af0` on `slice/23-supplier-portal-web`, parents `528210a`
(PR #34 branch tip) and `6442451` (origin/experimental tip). Touches all 35
previously-conflicted files; regenerated `frontend/shared/openapi.yaml` and
`frontend/shared/api-types/schema.d.ts` via `make schema` rather than
hand-resolving their conflict markers.

## Verification
- Backend: `ruff check .` clean, `ruff format --check .` clean (311 files),
  `lint-imports` 5/5 contracts kept, full `pytest -q` suite passed
  (no failures).
- Frontend: `npm run typecheck` clean, `npm run lint` clean, `npm test --
  --run` — 19 test files / 78 tests passed.
- Confirmed zero remaining `<<<<<<<`/`=======`/`>>>>>>>` markers anywhere in
  the tree after resolution and after schema regeneration.
- Confirmed the merge commit has both `528210a` and `6442451` as ancestors.

## Follow-ups / Deferred
- Not pushed; user asked to review the judgment calls before pushing,
  particularly: the memory-intelligence appended entry's wording, and the
  `docs/prototype.md` conflict resolution (kept HEAD's content on the
  claim that HEAD's branch already implements what experimental's longer
  "not yet" list says is missing — not independently verified line-by-line
  against the merged code).
- No CRITICAL/HIGH code-review pass (django-reviewer/python-reviewer/
  security-reviewer/database-reviewer agents) was run on this merge diff
  per the project's own `CLAUDE.md` ECC gate — worth doing before the PR is
  actually opened/updated for review, since this session's job was conflict
  resolution + verification, not a full ECC review pass.

## References
- PR #34: "Slices 23-28: supplier portal, grower registration, credit
  applications, agreements and stock, recovery files, audit trail,
  disputes"
- `Project_Memory/PROBITAS/MAIN.md`

---

**Completed By:** Claude (Sonnet 5)
**Duration:** ~1 session, 4 parallel fork agents + verification
