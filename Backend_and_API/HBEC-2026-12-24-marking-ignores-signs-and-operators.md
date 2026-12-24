# Marking pays a wrong answer when only a sign or operator differs

**Date:** 2026-12-24
**Project:** HBEC
**Environment:** Pre-production (release PR #187, `experimental`)
**Severity:** High
**Status:** Resolved (PR #188, merged to `master` 2026-12-24 as `df4069357`; not yet deployed)

## Summary
The `stated_answer` matcher compared words only, so signs, operators and decimal points were dropped. A point paid by code never reaches the AI judge, so nothing later corrected it.

## Symptoms
- Scheme `5 degrees`, answer `-5 degrees`: paid
- Scheme `x > 5 metres`, answer `x < 5 metres`: paid
- Scheme `Fe2+ ions`, answer `Fe2- ions`: paid

## Environment Details
- **Server/Host:** none; found in review, before deploy
- **Services Affected:** Agentic Harness (exam marking)
- **Related Components:** `app/exam_practice/marking/strategies/stated.py`, `exact.py`
- **Time First Observed:** 2026-12-24, second review of PR #187

## Investigation Steps

### 1. Initial Diagnosis
Read the release code against guide 24 (Code Review).

### 2. Root Cause Analysis
Wrote regression tests and confirmed they failed before the fix.

### 3. Key Findings
- `stated.py` is new in this release.
- `exact.py` had older cases of the same fault: `.5` paid for `5`, `102` for `10²`, and `the` for `a`.

## Root Cause
The token pattern matched only letters and digits, and `normalize_answer` stripped a leading decimal point and flattened printed powers.

## Prevention / Rule
**Guardrail:** `TestSymbolsAreNotIgnored` in `tests/exam_practice/test_marking_levels.py`: pairs of answers that differ only by a symbol must not be paid.

Any matcher that discards a meaningful symbol fails those pairs.

## Solution

### Immediate Fix
Symbols are now tokens that must match; only sentence punctuation is passed over.

### Long-term Fix
Add a pair to that test for each new matcher.

## Related Issues
- None

## References
- https://github.com/Rest-creator/HBEC/pull/187
- https://github.com/Rest-creator/HBEC/pull/188
