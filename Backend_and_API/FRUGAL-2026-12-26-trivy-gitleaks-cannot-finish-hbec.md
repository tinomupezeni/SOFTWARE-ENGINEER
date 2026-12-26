# Trivy and gitleaks cannot finish scanning HBEC

**Date:** 2026-12-26
**Project:** FRUGAL
**Environment:** Development
**Severity:** Medium
**Status:** Investigating

## Summary
Neither Docker code scanner completes on the 12 GB HBEC repo, so it has no trivy or gitleaks coverage.

## Symptoms
- trivy exits 1 after 67s: `open /target/.ruff_cache/...: permission denied`.
- gitleaks was still running at 170s; the policy limit is 60s.

## Environment Details
- **Server/Host:** Local dev checkout
- **Services Affected:** Scout codebase scans
- **Related Components:** `tools/trivy/scan.py`, `tools/gitleaks/scan.py`, `sandbox/runner.py`
- **Time First Observed:** 2026-12-26

## Investigation Steps

### 1. Initial Diagnosis
Ran both wrappers directly on HBEC after fixing the virtualenv exclusions.

### 2. Root Cause Analysis
See key findings.

### 3. Key Findings
- trivy aborts the whole scan on one unreadable file.
- Containers run as root with all capabilities dropped, so root cannot read owner-only host files.
- What gitleaks spends its time on was not profiled.

## Root Cause
trivy: container user cannot read owner-only files. gitleaks: not established.

## Prevention / Rule
**Guardrail:** A `docker`-marked test that scans a fixture containing a mode-0600 file with each code scanner, which reproduces the permission failure directly.

## Solution

### Immediate Fix
None applied.

### Long-term Fix
Run code scanners as the host user, as `run_python_in_sandbox` already does, and give gitleaks path exclusions.

## Prevention
- [ ] Code changes required

## Related Issues
- `Backend_and_API/FRUGAL-2026-12-26-nuclei-readonly-config-dir.md`
- `Backend_and_API/FRUGAL-2026-12-26-code-scanners-miss-named-venvs.md`

## References
- Files: `tools/trivy/scan.py`, `tools/gitleaks/scan.py`, `sandbox/runner.py`

---

**Resolved By:** Unresolved (found by Claude Code)
**Time to Resolution:** N/A
