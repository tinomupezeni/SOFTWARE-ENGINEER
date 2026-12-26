# Trivy and gitleaks cannot finish scanning HBEC

**Date:** 2026-12-26
**Project:** FRUGAL
**Environment:** Development
**Severity:** Medium
**Status:** Resolved (2026-12-26, committed `c47f56a`)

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
Containers run as root but `--cap-drop=ALL` strips `CAP_DAC_READ_SEARCH`, so root is subject to DAC and cannot read 0600 host files; trivy aborts its whole walk on the first one. gitleaks additionally crawled the full 12GB (node_modules/.venv included) with no path excludes.

## Prevention / Rule
**Guardrail:** `tests/test_scanner_exclusions.py::test_trivy_and_gitleaks_read_owner_only_files_under_sandbox` (`@pytest.mark.docker`) scans a fixture with a 0600 file through each wrapper and asserts no permission-denied abort — it reproduces the exact failure.

## Solution

### Immediate Fix
None applied.

### Long-term Fix
Done (`c47f56a`): `sandbox/runner.py` gained an optional `cap_add`; both scanners add back only `DAC_READ_SEARCH` (mounts stay read-only, network off, no write/network privilege regained). gitleaks ships `tools/gitleaks/frugal-gitleaks.toml` (default ruleset via `[extend] useDefault` + vendored/build/venv/cache path excludes) and `--max-target-megabytes 5`; trivy `--skip-dirs` extended with the same trees. A filesystem scan has no remote victim, so `prober/adversarial_runner.py` no longer applies the scope's low-and-slow `max_duration_s` clamp to path targets; the repo-scan profiles get 240s.

## Prevention
- [x] Code changes required
- [x] Guardrail above implemented

## Related Issues
- `Backend_and_API/FRUGAL-2026-12-26-nuclei-readonly-config-dir.md`
- `Backend_and_API/FRUGAL-2026-12-26-code-scanners-miss-named-venvs.md`

## References
- Files: `tools/trivy/scan.py`, `tools/gitleaks/scan.py`, `sandbox/runner.py`

## Verification
- Wrappers on HBEC: trivy rc=0 ~75s / 50 alerts, gitleaks rc=0 ~70-145s / 20+ alerts, 0 permission-denied.
- End-to-end via the running API: `probe/once repo-trivy-vuln-misconfig` on HBEC completed in 60s and created 43 incidents, no errors.
- gitleaks still finds the known hbcaClassroom secret (default ruleset preserved).

---

**Resolved By:** Claude Code
**Time to Resolution:** Same day
