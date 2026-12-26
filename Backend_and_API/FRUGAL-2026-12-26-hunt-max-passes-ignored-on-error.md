# Hunt `max_passes` is ignored when passes raise `CliError`

**Date:** 2026-12-26
**Project:** FRUGAL
**Environment:** Development
**Severity:** Medium
**Status:** Investigating (root cause identified, not fixed)

## Summary
A bounded hunt whose passes raise `CliError` never reaches its limit and repeats until an operator stops it.

## Symptoms
- With `max_passes=1`, `interval_s=3` and a simulated `CliError`, 4 passes ran in 10 seconds and the hunt was still active with `passes_completed=0`.

## Environment Details
- **Server/Host:** Local dev checkout, `main` at `7048d14`
- **Services Affected:** Scout continuous hunt
- **Related Components:** `HuntController._loop`
- **Time First Observed:** 2026-12-26 (code review)

## Investigation Steps

### 1. Initial Diagnosis
Read `api/hunt.py`.

### 2. Root Cause Analysis
Reproduced with a stubbed `run_cli_killable` and all state files redirected to a scratch directory.

### 3. Key Findings
- `completed` is incremented only in the `else` (success) branch.
- The limit check compares `completed`, so errored passes never count.
- This branch also performs no circuit-breaker check.

## Root Cause
The limit counts successful passes rather than attempts.

## Prevention / Rule
**Guardrail:** A unit test in `tests/test_tools_catalog_and_hunt.py` that stubs `run_cli_killable` to always raise `CliError` and asserts the hunt ends after exactly `max_passes` attempts. It exercises the one branch where the counter is skipped.

## Solution

### Immediate Fix
None applied; found during a read-only review.

### Long-term Fix
Count attempts separately from completed passes and apply `max_passes` to attempts.

## Prevention
- [ ] Code changes required
- [ ] Guardrail above implemented

## Related Issues
- None

## References
- Files: `api/hunt.py`

---

**Resolved By:** Unresolved (found by Claude Code)
**Time to Resolution:** N/A
