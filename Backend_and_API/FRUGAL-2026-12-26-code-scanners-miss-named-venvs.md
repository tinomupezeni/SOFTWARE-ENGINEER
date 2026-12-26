# Code scanners descend into virtualenvs not named `venv` or `.venv`

**Date:** 2026-12-26
**Project:** FRUGAL
**Environment:** Development
**Severity:** Medium
**Status:** Resolved in working tree (2026-12-26, not yet committed)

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
- `sast-rules` on HBEC: 51s with 50+ alerts, all third-party, before; 7s with 0 alerts after.
- The remaining trivy and gitleaks failures on HBEC have other causes: see `FRUGAL-2026-12-26-trivy-gitleaks-cannot-finish-hbec.md`.

## Root Cause
Exclusion by a fixed list of directory names instead of recognising a virtualenv.

## Prevention / Rule
**Guardrail:** `tests/test_scanner_exclusions.py` scans a fixture with an oddly named virtualenv using both native scanners. `pyvenv.cfg` marks a virtualenv whatever its name.

## Solution

### Immediate Fix
Both native scanners skip `site-packages` and any directory containing `pyvenv.cfg`. Trivy skip patterns now use `**/`, because bare names matched only at the scan root and nested `.venv` directories were scanned.

### Long-term Fix
The check is inline in each scanner, not a shared helper, because each scanner is a standalone file that Forge copies and replaces.

## Prevention
- [x] Code changes required
- [x] Guardrail above implemented

## Related Issues
- `Backend_and_API/FRUGAL-2026-12-25-trivy-bridge-network-scope-blocked.md`

## References
- Files: `tools/sast-rules/scan.py`, `tools/secret-scanner/scan.py`, `tools/trivy/scan.py`

---

**Resolved By:** Claude Code
**Time to Resolution:** Same day
