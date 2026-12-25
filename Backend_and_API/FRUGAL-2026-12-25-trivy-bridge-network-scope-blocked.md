# `tools/trivy/scan.py` blocked with `SCOPE BLOCKED: network_mode='bridge' requires an explicit authorized target`

**Date:** 2026-12-25
**Project:** FRUGAL
**Environment:** Development
**Severity:** High
**Status:** Resolved

## Summary
`tools/trivy/scan.py` invoked `docker_runner.run_docker_tool(..., network_mode="bridge")` without passing a `target`, which `sandbox/runner.py::_check_network_scope()` unconditionally rejects (`SCOPE BLOCKED: network_mode='bridge' requires an explicit authorized target`). Because Trivy already caches its vulnerability database in the persistent Docker volume `frugal-trivy-cache`, filesystem scans should run completely offline (`network_mode="none"`) with `--skip-db-update`, `--skip-java-db-update`, and `--offline-scan`.

## Symptoms
- Calling `tools/trivy/scan.py <repo-path>` failed closed immediately with exit code `2`:
  `SCOPE BLOCKED: network_mode='bridge' requires an explicit authorized target.`
- `tools/trivy/scan.py`, `tools/gitleaks/scan.py`, and `tools/semgrep/scan.py` also lacked an upfront `docker_runner.image_available(IMAGE)` check returning exit code `3` on missing images.

## Environment Details
- **Server/Host:** Local dev (`frugal-trivy-cache` volume already present)
- **Services Affected:** `tools/trivy/scan.py`, `tools/gitleaks/scan.py`, `tools/semgrep/scan.py`
- **Related Components:** `sandbox/runner.py::_check_network_scope`
- **Time First Observed:** 2026-12-25 (preparing local codebase scanning against `~/Projects/HBEC`)

## Investigation Steps

### 1. Initial Diagnosis
Read `tools/trivy/scan.py`, `tools/gitleaks/scan.py`, and `tools/semgrep/scan.py` before wiring them into `arsenal/default/profiles/`.

### 2. Root Cause Analysis
`tools/trivy/scan.py:96` passed `network_mode="bridge"` with no `target=` parameter, tripping `sandbox/runner.py`'s fail-closed network gate.

### 3. Key Findings
- `frugal-trivy-cache` volume already exists on the host.
- Switching Trivy to `network_mode="none"` with `--skip-db-update --skip-java-db-update --offline-scan --skip-dirs .git,node_modules,.venv,venv,dist,build,.next` both fixes the crash and hardens repo scanning to strictly offline isolation.

## Root Cause
`tools/trivy/scan.py` requested bridge networking without passing a scope-validated `target`, violating `sandbox/runner.py`'s fail-closed network invariant.

## Prevention / Rule
**Guardrail:** `test_trivy_runs_offline_with_network_none` in `tests/test_codebases_and_github_scope.py` asserts that `tools/trivy/scan.py::analyze()` invokes `run_docker_tool` with `network_mode="none"`, `--skip-db-update`, and `--offline-scan`.

This guarantees Trivy filesystem scans remain strictly offline and cannot regress into hitting the bridge-network scope gate.

## Solution

### Immediate Fix
- Updated `tools/trivy/scan.py` to check `image_available(IMAGE)` (exit `3` if missing), set `network_mode="none"`, and pass `--skip-db-update`, `--skip-java-db-update`, `--offline-scan`, and `--skip-dirs .git,node_modules,.venv,venv,dist,build,.next`.
- Added `image_available(IMAGE)` checks to `tools/gitleaks/scan.py` and `tools/semgrep/scan.py`.

### Long-term Fix
If a periodic Trivy DB refresh is needed later, add an explicit opt-in update command rather than giving every repo scan bridge network access.

## Prevention
- [x] Code fix applied (`tools/trivy/scan.py`, `tools/gitleaks/scan.py`, `tools/semgrep/scan.py`)
- [x] Regression test added (`tests/test_codebases_and_github_scope.py`)

## Related Issues
- `reports/FRUGAL-2026-12-25-local-codebase-and-github-repo-scope.md`

## References
- Files: `tools/trivy/scan.py`, `sandbox/runner.py`, `tests/test_codebases_and_github_scope.py`

---

**Resolved By:** Antigravity (Gemini)
**Time to Resolution:** ~5 minutes
