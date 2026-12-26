# Code scanners descend into virtualenvs not named `venv` or `.venv`

**Date:** 2026-12-26
**Project:** FRUGAL
**Environment:** Development
**Severity:** Medium
**Status:** Investigating (root cause identified, not fixed)

## Summary
Directory exclusions match exact names, so `HBEC/cleaning_venv` is scanned and third-party packages are reported as project incidents.

## Symptoms
- Two open medium incidents for HBEC point into `cleaning_venv/lib/python3.14/site-packages/numpy/`.
- 4 of 6 recorded `repo-secret-and-sast-sweep` runs on HBEC timed out at 60s.

## Environment Details
- **Server/Host:** Local dev checkout, `main` at `7048d14`
- **Services Affected:** Scout codebase scans
- **Related Components:** `sast-rules`, `secret-scanner`, `trivy`
- **Time First Observed:** 2026-12-25

## Investigation Steps

### 1. Initial Diagnosis
Reviewed open incidents and probe outcomes.

### 2. Root Cause Analysis
Compared incident paths with `SKIP_DIRS` and the trivy `--skip-dirs` list.

### 3. Key Findings
- `site-packages` and custom-named virtualenvs are not excluded.
- The extra files probably contribute to the timeouts, but this was not measured; HBEC is 12 GB in total.
- gitleaks (6 runs) and trivy (5 runs) also timed out on HBEC, cause not established.

## Root Cause
Exclusion by a fixed list of directory names instead of recognising a virtualenv.

## Prevention / Rule
**Guardrail:** A shared directory-walk helper, used by both native scanners, that skips any directory containing `pyvenv.cfg`, with a test using an oddly named virtualenv. That file marks a virtualenv whatever its name.

## Solution

### Immediate Fix
None applied; found during a read-only review.

### Long-term Fix
Add the helper, exclude `site-packages`, pass equivalent exclusions to trivy, then re-measure the timeouts.

## Prevention
- [ ] Code changes required
- [ ] Guardrail above implemented

## Related Issues
- `Backend_and_API/FRUGAL-2026-12-25-trivy-bridge-network-scope-blocked.md`

## References
- Files: `tools/sast-rules/scan.py`, `tools/secret-scanner/scan.py`, `tools/trivy/scan.py`

---

**Resolved By:** Unresolved (found by Claude Code)
**Time to Resolution:** N/A
