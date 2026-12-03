# Code Review: ZIMPHOS PR #17 (Stacking Patterns & Whole-Stack Counts Contract)

**Date:** 2026-12-03
**Project:** ZIMPHOS
**Type:** Code Review
**Status:** Completed

## Summary
Reviewed `winstonjthinker/Zimphos#17` (`feat(contract): stacking patterns per product and whole-stack counts (additive)`) strictly against Guide 24 (`Principal_Engineer/engineering-guides/24. Code Review.md`). Verdict: **Request Changes (Do Not Merge)** due to 4 blocking issues — a failing CI gate (`schema.d.ts` out of sync), a factually wrong `StackCount.front` invariant introduced by a prior AI review-fix commit (`6e80af69`), missing OpenAPI bounds (`minItems: 1`, `maxItems`, `maxLength`), and unresolved dead references to `experimental`-only files on `main`.

## Context / Trigger
User requested a check and formal review of open PR #17 (`contract/stack-patterns` -> `main`) using the `SOFTWARE-ENGINEER` Code Review guide (Guide 24).

## Scope
- **Included:** All 4 changed files in PR #17 (`docs/contracts/README.md`, `docs/contracts/api-types.ts`, `docs/contracts/openapi.yaml`, `frontend/src/services/api/schema.d.ts`), all 3 commits on the branch (`d48360a`, `90333f2`, `6e80af6`), CI check run `46699466924`, existing PR comments, and cross-verification against the solver implementation and shared fixtures on `origin/experimental` (`vision/zimphos_vision/stack.py`, `vision/tests/fixtures/stack_cases.json`, `frontend/src/services/vision/stackCount.ts`, `frontend/src/utils/stackInput.ts`).
- **Excluded:** Full review of the `experimental` branch's solver/UI implementation (out of scope for PR #17, which is contract-only) and modifying/pushing changes to PR #17 (review only).

## Method
Applied Guide 24's Review Decision Pipeline, 9-Category Defect Taxonomy, Change Risk Score (CRS), AI-Generated Code Review Policy, and Conventional Comments format:
1. Inspected PR metadata, commit history, full diff, and failed CI job logs.
2. Computed CRS: `(Scope 2 + DataSensitivity 2 + DependencyImpact 3) × Reversibility 1.0 = 7` (**Tier 2: Medium Risk**).
3. Cross-checked every schema invariant and reference in `openapi.yaml` and `README.md` against the actual solver code and shared fixtures on `origin/experimental` rather than taking descriptions at face value.

## Decisions & Findings

### Verdict: **Request Changes (Blocked)**

1. **`issue (blocking)` — Category 1 (Compilation & Build / CI Gate):** `frontend/src/services/api/schema.d.ts` is out of date with `docs/contracts/openapi.yaml`. Commit `6e80af69` edited OpenAPI descriptions without running `npm run gen:api`, failing `frontend / check` (run `46699466924`).
2. **`issue (blocking)` — Category 2 (Functional Correctness):** Commit `6e80af69` added a factually wrong invariant to `StackCount.front` in `docs/contracts/openapi.yaml:1393-1396` stating `Length must equal StackPattern.layers' length for pattern_id`. In reality, `StackPattern.layers` is the repeating layer pattern (1–2 kinds, `maxItems: 4`), and both solvers index it modulo `len(pattern.layers)`. Implementing this contract text in Django would reject every real multi-layer stack (e.g., 5-layer straight or 6-layer interlocked stacks in `stack_cases.json`).
3. **`issue (blocking)` — Category 2 & 6 (Correctness / Unbounded Input):** `StackCount.front` lacks `minItems: 1` (both solvers throw on empty `front`), neither `front` nor `side` declares `maxItems` (unlike `stackInput.ts`'s `MAX_LAYERS = 40` / `MAX_BAGS_PER_LAYER = 500`, leaving server-side `stack_hypotheses()` open to unbounded loops), and `StackCount.pattern_id` lacks `maxLength: 40` (unlike `StackPattern.id`).
4. **`issue (blocking)` — Category 7 & 9 (Architectural Decay / Broken References):** `docs/contracts/README.md` and `openapi.yaml` reference files/modules (`vision/RESEARCH.md`, `memory-intelligence/decisions/bag-counting-model.md`, `zimphos_vision.stack.estimate_stack`, `vision/tests/fixtures/stack_cases.json`, `vision/zimphos_vision/stack.py`) that only exist on `experimental`, not `main`. Requires explicit merge-order decision (merge with/after `experimental` or qualify references).
5. **`suggestion (non-blocking)` — Category 2 (API Nullability Consistency):** `SubmitCountLine.stack` and `SubmitPickupLine.stack` are optional but not `nullable: true`, unlike sibling `camera_count` and `camera_model`. Clarify whether `null` is permitted or must be omitted to avoid DRF serialization mismatches.
6. **`question (non-blocking)` — Read-Side Symmetry:** Confirm `StackCount` is intentionally write-only for now (not yet on `PickupLine` / count read schemas).
7. **`nitpick (non-blocking)` — Mirror Comments:** `docs/contracts/api-types.ts` matches types cleanly but doesn't mirror the invariant/length comments from `openapi.yaml`.

### Strengths (`praise`)
- Purely additive, backward-compatible contract evolution.
- Preserves ZimPhos non-negotiables: geometry-only patterns (no expected stock on phone), typed count stays authoritative.
- Compact diff (+226 LOC across 4 files, well under the 400 LOC threshold).

## Changes Made
None to the Zimphos repository (read-only review). Logged the defect entry and updated `Project_Memory/ZIMPHOS/MAIN.md`.

## Verification
- Verified CI failure directly via `gh api repos/winstonjthinker/Zimphos/actions/jobs/142828604941/logs`.
- Verified modulo-layer indexing and `front` non-empty requirement directly against `origin/experimental:vision/zimphos_vision/stack.py`, `origin/experimental:frontend/src/services/vision/stackCount.ts`, `origin/experimental:vision/tests/fixtures/stack_cases.json`, and `origin/experimental:frontend/src/utils/stackInput.ts`.

## Follow-ups / Deferred
- Apply fixes to PR #17 (`openapi.yaml` + `npm run gen:api` + merge-order decision for `experimental` references) once the user confirms how they want to proceed.

## References
- Bug log: `Backend_and_API/ZIMPHOS-2026-12-03-pr17-wrong-front-length-invariant-and-stale-schema.md`
- Guide 24: `Principal_Engineer/engineering-guides/24. Code Review.md`
- PR: `https://github.com/winstonjthinker/Zimphos/pull/17`

---

**Completed By:** Antigravity
**Duration:** ~5 minutes
