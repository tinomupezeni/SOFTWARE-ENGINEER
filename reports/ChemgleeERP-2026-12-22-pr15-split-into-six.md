# ChemgleeERP PR #15 split into six smaller, independently-reviewable PRs

**Date:** 2026-12-22
**Project:** ChemgleeERP
**Type:** Refactor (git history) / Scope Decision
**Status:** Completed

## Summary
Open PR #15 (`experimental` → `main`, 264 files, +4891/-? lines) was reviewed against the SOFTWARE-ENGINEER
repo's own Principal Engineer code-review guide (`Principal_Engineer/engineering-guides/24. Code Review.md`)
instead of the generic `/code-review` skill, at the user's request. The guide itself flags pull requests over
~400 lines as a review-quality risk (defect-detection drops sharply past that size, per the Cisco study it
cites), so after the initial review the user asked to split PR #15 into smaller PRs instead of merging it
whole. This report covers that split: six PRs (#16–#21) opened against `main`, each carrying a coherent slice
of the original work, in a dependency order that keeps each one buildable and testable on its own.

## Context / Trigger
- User asked to check ChemgleeERP's codebase and its open GitHub PRs.
- A guide-driven review of PR #15 found it was ~12x the guide's 400-line defect-detection cliff, and asked
  whether `/code-review` uses the same guide (it doesn't — it's a narrower, bug-focused skill).
- User chose to split PR #15 into smaller PRs rather than merge it whole, with PR #15 left open until all six
  land, and one branch per slice.

## Scope
**Included:** all 42 commits on `experimental` since PR #14 was merged (everything PR #15 itself carries),
split along the six ADRs the PR's own description already organized them by (ADR 0154, 0155, 0156, 0157/0158,
0159, 0160). Each slice verified independently (backend tests, `lint-imports`, `ruff`, frontend typecheck/
lint/unit tests, as applicable) before being pushed.

**Excluded:**
- Re-running the frontend responsive-audit script (`frontend/scripts/responsive-audit.mjs`) and the backend
  container test tooling (`backend/testing/Dockerfile`/`run-tests.sh`/`run-tests-pg.sh`) end-to-end — both are
  built for this project's Windows dev machine (hardcoded Chrome path; Docker image build), not runnable as-is
  on this Linux session. Reviewed by inspection instead; noted explicitly in the relevant PR descriptions.
- Resetting local `experimental` to match `main` — deferred until the six split PRs actually land, per the
  user's standing instruction in a prior turn of this same session.
- Closing PR #15 — deferred until all six split PRs land, per explicit user instruction.

## Method
1. Read the commit log on `experimental` since PR #14 (`git log --oneline origin/main..pr-15-review`) — all 42
   commits were already well-isolated by ADR/feature, matching PR #15's own description structure.
2. Grouped them into 6 slices along ADR boundaries (0154, 0155, 0156, 0157/0158, 0159, 0160).
3. Determined real file-level dependencies between slices by attempting a direct cherry-pick of the first
   dependent slice onto `main` and reading the resulting conflicts, rather than guessing from the diff:
   - ADR 0157/0158 (workspace reorg) touches `ToInvoicePage.tsx` (ADR 0154) and `StockTakePage.tsx`
     (ADR 0156) — so it depends on both.
   - ADR 0160 (money invariants) modifies `backend/testing/Dockerfile`, which ADR 0155 (tests-in-container)
     creates — so it depends on 0155.
   - ADR 0159 (responsive/touch) touches touch-target sizing on nearly every page ADR 0157/0158 also
     restructures — so it depends on 0157/0158 transitively on 0154/0156.
4. For each independent slice: branched from `origin/main`, cherry-picked its commits, resolved the one
   recurring conflict type (the `memory-intelligence/MAIN.md` ADR index table, where multiple original commits
   had accumulated rows for ADRs not in this slice — resolved by keeping only this slice's own ADR row each
   time), ran the slice's own verification, pushed, opened a PR.
5. For each dependent slice: branched from the dependency's own split branch (not `main`), cherry-picked the
   dependent slice's own commits on top, resolved the same `MAIN.md` conflict pattern plus one `CLAUDE.md`
   conflict (resolved the same way, by diffing the actual commit against its real parent to find what it
   alone added, since the 3-way merge view included content from commits not in this slice), ran verification,
   pushed, opened a PR whose description states explicitly what it's stacked on and that it must not merge
   first.
6. While verifying slice 3 (stock take) against the Principal Engineer guide's Authorization gate, re-confirmed
   the missing-capability-check finding from the earlier PR #15 review and fixed it directly in that slice
   before pushing (see bug-log entry).
7. While verifying slice 6 (money invariants) with `lint-imports`, found a genuine module-boundary violation
   and fixed it directly in that slice before pushing (see bug-log entry).
8. Commented on PR #15 listing all six split PRs and their dependency order, and left it open per instruction.

## Decisions & Findings
- **Split order:** 1 (ADR 0154) → 3 (ADR 0156) → 4 (ADR 0157/0158) → 2 (ADR 0155) → 6 (ADR 0160) → 5 (ADR 0159),
  determined empirically rather than assumed, after the first attempted order (4 before 1/3) failed with
  conflicts that revealed the real dependency.
- **Stacked-PR convention used:** a dependent slice's branch and PR literally contain the dependency's commits
  too (GitHub shows their diff until they merge); each such PR's description states what it's stacked on and
  that it must not be merged first. This was chosen over an integration branch with no PR, since it keeps each
  slice individually reviewable and mergeable the moment its dependency lands, without extra coordination
  branches to manage.
- **`MAIN.md`'s ADR index table conflicts on every slice:** not a real logical conflict — multiple commits in
  the original 42-commit sequence had each accumulated rows for ADRs completed earlier in that same sequence,
  so cherry-picking any one commit in isolation onto a branch that doesn't yet have those earlier rows always
  conflicts. Resolved identically each time: keep only the row(s) this slice's own ADR introduces.

## Changes Made
- **PR #16** (`split/0154-to-invoice`, independent): invoices to be issued — delivered-not-invoiced per order,
  tied to ledger account 1230. 4 commits, no fixes needed. 17/17 backend tests pass.
- **PR #17** (`split/0156-stock-take`, independent): blind stock-take count sheet, all-or-nothing against
  concurrent stock moves. 3 original commits + 1 fix commit (missing `require_capability` on
  `CountSheetView.post` — see `Backend_and_API/ChemgleeERP-2026-12-22-stock-count-sheet-auth-after-validation.md`).
  6/6 backend tests pass.
- **PR #19** (`split/0155-tests-in-container`, independent): backend test container tooling + one demo-seed
  fix. 3 commits, no fixes needed. 2/2 relevant tests pass; container tooling itself not exercised (see Scope).
- **PR #18** (`split/0157-0158-accounting-workspace`, stacked on #16 and #17): invoice/bill detail screens,
  module-as-workspace routing, access fixes, CLAUDE.md rewrite, UAT guide generator. 7 commits, no fixes
  needed. Backend 61/61 pass; frontend typecheck/lint clean, 15/15 relevant unit tests pass.
- **PR #20** (`split/0160-money-invariants`, stacked on #19): Hypothesis property tests, database CHECK
  constraints, a Postgres deferred constraint trigger enforcing balanced journal entries at commit, mutmut
  mutation testing (938/967 mutants killed, 97%). 11 original commits + 1 fix commit (module-boundary
  violation — see `Architecture_and_Design/ChemgleeERP-2026-12-22-inventory-test-imported-sales-domain-directly.md`).
  Full `apps/accounting apps/inventory apps/ledger apps/sales kernel` suite passes; `lint-imports` 29/29;
  `ruff` clean.
- **PR #21** (`split/0159-responsive-touch`, stacked on #16, #17, #18): 118-screen responsive/touch audit and
  fixes (2,613 undersized tap targets → 0). 15 commits, no fixes needed. Frontend typecheck/lint clean, 31/31
  unit tests pass; audit script itself not re-run (see Scope).
- Commented on PR #15 with the full breakdown and dependency order; left it open per instruction.

## Verification
Per-slice verification is listed under Changes Made above. No slice was pushed without its own passing
verification first. Two genuine defects were found and fixed as part of this verification (not pre-existing
in `main`, both introduced within PR #15's own commits) — logged separately per the bug-log convention rather
than duplicated here.

## Follow-ups / Deferred
- PR #15 stays open until all six split PRs merge, then should be closed without merging (per user instruction
  already given).
- Local `experimental` should be reset to track `main` once all six land, so it stops carrying duplicate
  history forward (per user instruction already given, deferred to that point).
- Merge order for the six PRs on GitHub should follow the dependency order documented in the PR #15 comment
  and in each stacked PR's own description: #16, #17, #19 can merge in any order (mutually independent); #18
  only after #16 and #17; #20 only after #19; #21 only after #16, #17 and #18.
- The procedural gap noted in `ChemgleeERP-2026-12-22-inventory-test-imported-sales-domain-directly.md`
  (verify `lint-imports` locally when CI is known to be down, rather than treating CI's absence as no gate)
  is a standing process note for this project, not something resolved by this split.

## References
- `Backend_and_API/ChemgleeERP-2026-12-22-stock-count-sheet-auth-after-validation.md`
- `Architecture_and_Design/ChemgleeERP-2026-12-22-inventory-test-imported-sales-domain-directly.md`
- `Backend_and_API/ChemgleeERP-2026-12-17-monthly-statement-pack-date-auth-retry-bugs.md` (the earlier
  occurrence of the same auth-ordering bug class)
- `Principal_Engineer/engineering-guides/24. Code Review.md` (the guide used for the initial PR #15 review)
- PR #15 and its six split PRs (#16–#21) on `github.com/winstonjthinker/ChemgleeERP`

---

**Completed By:** Claude (session work with tinomupezeni)
**Duration:** Single session — review, split planning, six branch creations with conflict resolution and
verification, two in-flight bug fixes, PR #15 comment
