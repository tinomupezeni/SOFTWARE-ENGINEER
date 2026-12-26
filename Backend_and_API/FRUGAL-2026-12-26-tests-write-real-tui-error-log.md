# Test suite appends fake errors to the real `reports/tui_errors.log`

**Date:** 2026-12-26
**Project:** FRUGAL
**Environment:** Development
**Severity:** Low
**Status:** Resolved in working tree (2026-12-26, not yet committed)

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
- Tests also wrote scans to `prober/results/`, through hardcoded paths.
- Verified: no live runtime file changed across a full run including Docker tests.

## Root Cause
Tests construct the TUI state with live runtime paths.

## Prevention / Rule
**Guardrail:** The session fixture in `tests/conftest.py` fails the run if `config` resolved to a non-temporary path. Environment variables are used because config paths are bound as default arguments and CLI subprocesses inherit only the environment.

## Solution

### Immediate Fix
`tests/conftest.py` sets `FRUGAL_CONFIG_DIR`, `FRUGAL_DATA_DIR` and `FRUGAL_REPORT_DIR` to a temporary directory before `config` is imported. `prober/run_probes.py` and `reporter/loophole_report.py` now use `config` paths instead of hardcoded ones.

### Long-term Fix
Existing fixture noise was left in `reports/tui_errors.log`; clear it only with the operator's agreement.

## Prevention
- [x] Code changes required
- [x] Guardrail above implemented

## Related Issues
- None

## References
- Files: `tests/test_textual_tui.py`, `cli/tui/textual_state.py`, `config.py`

---

**Resolved By:** Claude Code
**Time to Resolution:** Same day
