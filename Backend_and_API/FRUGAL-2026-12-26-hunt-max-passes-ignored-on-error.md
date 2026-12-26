# Hunt `max_passes` is ignored when passes raise `CliError`

**Date:** 2026-12-26
**Project:** FRUGAL
**Environment:** Development
**Severity:** Medium
**Status:** Resolved in working tree (2026-12-26, not yet committed)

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
- An open circuit breaker skipped the same check through `continue`.

## Root Cause
The limit counts successful passes rather than attempts.

## Prevention / Rule
**Guardrail:** `test_hunt_max_passes_bounds_failing_passes` covers both failing paths (`CliError` and an open circuit breaker) and requires exactly `max_passes` attempts.

## Solution

### Immediate Fix
`_loop` now counts attempts and checks the limit before any circuit-breaker cooldown.

### Long-term Fix
None needed.

## Prevention
- [x] Code changes required
- [x] Guardrail above implemented

## Related Issues
- None

## References
- Files: `api/hunt.py`

---

**Resolved By:** Claude Code
**Time to Resolution:** Same day
