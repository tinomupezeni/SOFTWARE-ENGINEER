# PR #17: Wrong `StackCount.front` Length Invariant & Stale `schema.d.ts`

**Date:** 2026-12-03
**Project:** ZIMPHOS
**Environment:** Development (PR #17 `contract/stack-patterns` -> `main`)
**Severity:** High
**Status:** Investigating

## Summary
During code review of `winstonjthinker/Zimphos#17` against Guide 24 (Code Review), commit `6e80af69` ("fix(contract): document unenforceable cross-field stack invariants") was found to have introduced two defects: (1) it documented a factually wrong domain invariant in `docs/contracts/openapi.yaml` requiring `StackCount.front.length == StackPattern.layers.length`, which directly contradicts the modulo-layer stack solver and would reject every real multi-layer stack submission, and (2) it edited `docs/contracts/openapi.yaml` without regenerating `frontend/src/services/api/schema.d.ts`, breaking the `frontend / check` CI gate.

## Symptoms
- GitHub Actions workflow `frontend / check` (run `46699466924`, job `142828604941`) failed at step `API types match the contract`:
  `::error::schema.d.ts is out of date with docs/contracts/openapi.yaml. Run 'npm run gen:api' and commit.`
- `docs/contracts/openapi.yaml` (`StackCount.properties.front.description`) states:
  `Length must equal StackPattern.layers' length for pattern_id; OpenAPI cannot express that cross-schema constraint, so the server rejects a submission where it does not hold instead of indexing past the pattern's layers.`

## Environment Details
- **Server/Host:** GitHub Actions (`ubuntu-latest`, Node 24) / local workspace `/home/shadowe/Projects/Zimphos`
- **Services Affected:** API contract (`docs/contracts/openapi.yaml`), generated frontend types (`frontend/src/services/api/schema.d.ts`), and upcoming Django backend serializer
- **Related Components:** `vision/zimphos_vision/stack.py`, `frontend/src/services/vision/stackCount.ts`, `vision/tests/fixtures/stack_cases.json` (on `origin/experimental`)
- **Time First Observed:** 2026-12-03 (introduced in commit `6e80af69` on 2026-12-01)

## Investigation Steps

### 1. Initial Diagnosis
Inspected PR #17 metadata, diff, and failed CI job logs (`gh pr view 17`, `gh pr diff 17`, `gh api repos/winstonjthinker/Zimphos/actions/jobs/142828604941/logs`).

### 2. Root Cause Analysis
Cross-checked the `StackCount.front` invariant added by commit `6e80af69` against the actual solver implementations and shared test fixtures on `origin/experimental`:

```bash
git show origin/experimental:vision/zimphos_vision/stack.py
git show origin/experimental:vision/tests/fixtures/stack_cases.json
git show origin/experimental:frontend/src/services/vision/stackCount.ts
git show origin/experimental:frontend/src/utils/stackInput.ts
```

### 3. Key Findings
- `StackPattern.layers` holds the **repeating** layer kinds (1 for straight columns, 2 for interlocked, `maxItems: 4`), not the stack's height.
- Both Python (`vision/zimphos_vision/stack.py:_layer_at`) and TypeScript (`frontend/src/services/vision/stackCount.ts:layerAt`) index `pattern.layers` **modulo** `len(pattern.layers)`: `pattern.layers[(index + phase) % len(pattern.layers)]`.
- Shared test fixtures (`vision/tests/fixtures/stack_cases.json`) explicitly test `interlock-5` (2 layer kinds) with 6-layer stacks (`front: [4, 6, 4, 6, 4, 6]`) and `straight-4` (1 layer kind) with 5-layer stacks (`front: [8, 8, 8, 8, 8]`).
- The actual invariant enforced by both solvers (`_check` / `assertCounts`) is `len(front) >= 1` (enforceable in OpenAPI as `minItems: 1`, currently missing) and `len(side) == len(front)` when `side` is present, plus bounded input limits (`MAX_LAYERS = 40`, `MAX_BAGS_PER_LAYER = 500` in `stackInput.ts`).
- Commit `6e80af69` also skipped running `npm run gen:api`, leaving `schema.d.ts` stale.

## Root Cause
An AI-authored review-fix commit (`6e80af69`) inferred an array-length invariant from the OpenAPI schema text in isolation without checking the solver implementation on `origin/experimental` (classic Guide 24 "Plausible but Incorrect" AI-generated defect), and pushed an edit to `docs/contracts/openapi.yaml` without running `npm run gen:api` to sync `schema.d.ts`.

## Prevention / Rule
**Guardrail:** Never author or tighten cross-schema invariants in `docs/contracts/openapi.yaml` without verifying against the shared contract fixtures (`vision/tests/fixtures/stack_cases.json`) and running `npm run gen:api && git diff --exit-code -- frontend/src/services/api/schema.d.ts` locally before pushing.

Checking the actual solver/fixture semantics eliminates invented invariants that contradict runtime behavior, and running `gen:api` locally catches schema/type drift before CI rejects the commit.

## Solution

### Immediate Fix
Pending author/user confirmation on PR #17:
1. Replace the wrong `StackCount.front` description in `docs/contracts/openapi.yaml` to explain that `front` has one entry per physical layer (repeating `StackPattern.layers` modulo its length), add `minItems: 1` (and bounded `maxItems`, e.g. `40`, matching `stackInput.ts`), and add `maxLength: 40` to `StackCount.pattern_id`.
2. Re-run `npm run gen:api` in `frontend/` and commit the regenerated `frontend/src/services/api/schema.d.ts`.

### Long-term Fix
Add a contract-conformance test case for `StackCount` payloads using `vision/tests/fixtures/stack_cases.json` once the solver lands on `main`, so OpenAPI validation is exercised against real multi-layer stack inputs in CI.

## Prevention
- [ ] Fix `StackCount.front` description and add `minItems: 1` / `maxItems` in `docs/contracts/openapi.yaml`
- [ ] Regenerate and commit `frontend/src/services/api/schema.d.ts`
- [ ] Add `StackCount` fixture validation against OpenAPI schema once `vision/` merges to `main`

## Related Issues
- `reports/ZIMPHOS-2026-12-03-code-review-pr17-stack-patterns.md`

## References
- PR: `https://github.com/winstonjthinker/Zimphos/pull/17`
- Failed CI run: `https://github.com/winstonjthinker/Zimphos/actions/runs/46699466924/job/142828604941`
- Guide 24: `Principal_Engineer/engineering-guides/24. Code Review.md`

---

**Resolved By:** Antigravity (logged during PR #17 review; fix pending)
**Time to Resolution:** N/A (open PR)
