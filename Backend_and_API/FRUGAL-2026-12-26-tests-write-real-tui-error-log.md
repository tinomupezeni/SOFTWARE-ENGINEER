# Test suite appends fake errors to the real `reports/tui_errors.log`

**Date:** 2026-12-26
**Project:** FRUGAL
**Environment:** Development
**Severity:** Low
**Status:** Investigating (root cause identified, not fixed)

## Summary
Running pytest writes fixture errors into the operator error log, making it look as if probes are failing.

## Symptoms
- Three fixture errors (`ConnectionRefusedError: refused`, `Hardcoded out-of-scope URL`, `URLError timed out`) appear in the log at the time of each test run, including 2026-12-26 13:15-13:16.

## Environment Details
- **Server/Host:** Local dev checkout, `main` at `7048d14`
- **Services Affected:** Textual TUI error log
- **Related Components:** `tests/test_textual_tui.py`
- **Time First Observed:** 2026-12-26 (older entries show the same pattern)

## Investigation Steps

### 1. Initial Diagnosis
The log was modified today with no Frugal process running.

### 2. Root Cause Analysis
Matched the logged messages to literals at `tests/test_textual_tui.py` lines 151, 174 and 596.

### 3. Key Findings
- `cli/tui/textual_state.py:204` takes the path from `config.REPORTS_DIR`, which is the live `reports/` directory in a checkout.
- There is no `tests/conftest.py` to isolate runtime paths.

## Root Cause
Tests construct the TUI state with live runtime paths.

## Prevention / Rule
**Guardrail:** An autouse fixture in `tests/conftest.py` that redirects `config` runtime paths to `tmp_path`. It isolates every test by default instead of relying on each one to remember.

## Solution

### Immediate Fix
None applied; found during a read-only review.

### Long-term Fix
Add the fixture, then clear the fixture noise from the log with the operator's agreement.

## Prevention
- [ ] Code changes required
- [ ] Guardrail above implemented

## Related Issues
- None

## References
- Files: `tests/test_textual_tui.py`, `cli/tui/textual_state.py`, `config.py`

---

**Resolved By:** Unresolved (found by Claude Code)
**Time to Resolution:** N/A
