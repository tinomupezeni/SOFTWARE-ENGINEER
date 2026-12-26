# Every nuclei run fails: cannot create `/root/.config` on the read-only sandbox

**Date:** 2026-12-26
**Project:** FRUGAL
**Environment:** Development
**Severity:** High
**Status:** Investigating (root cause identified, not fixed)

## Summary
Nuclei exits 1 at startup because the hardened sandbox root filesystem is read-only and only `/root/nuclei-templates` is mounted writable. All 9 recorded runs of the two nuclei profiles since the image was pulled failed this way, so nuclei has produced no coverage.

## Symptoms
- `nuclei exited 1: failed to create config directory at /root/.config/nuclei ... mkdir /root/.config: read-only file system`
- Tool catalog still reports nuclei as ready, since readiness checks only that the image exists.

## Environment Details
- **Server/Host:** Local dev checkout, `main` at `7048d14`
- **Services Affected:** Scout nuclei profiles and hunts
- **Related Components:** `sandbox/runner.py`, `web-nuclei-exposures-and-cves`, `web-auth-surface-low-and-slow`
- **Time First Observed:** 2026-12-25 14:18 local

## Investigation Steps

### 1. Initial Diagnosis
Grouped `reports/probe_runs.jsonl` outcomes by arsenal item and error.

### 2. Root Cause Analysis
Compared the recorded error with the only writable mount declared in `tools/nuclei/scan.py` (`CACHE_VOLUME`).

### 3. Key Findings
- 9 of 9 runs with the image present failed identically.
- Earlier failures were a different cause (`MISSING_IMAGE`).
- Not checked: whether the template volume is populated; `-duc` disables update checks, so this may be the next failure.

## Root Cause
The wrapper gives nuclei a writable templates directory but no writable config directory, while the sandbox mounts the root filesystem read-only.

## Prevention / Rule
**Guardrail:** A `docker`-marked smoke test that starts each registered image through `run_docker_tool` and asserts it gets past startup. Image presence alone cannot detect a tool that is incompatible with the sandbox.

## Solution

### Immediate Fix
None applied; found during a read-only review.

### Long-term Fix
Point nuclei config at a writable tmpfs (for example via `XDG_CONFIG_HOME`), keep `--read-only`, then confirm templates load.

## Prevention
- [ ] Code changes required
- [ ] Guardrail above implemented

## Related Issues
- `Backend_and_API/FRUGAL-2026-12-21-nuclei-60s-timeout-and-unbounded-sweep.md`

## References
- Files: `tools/nuclei/scan.py`, `sandbox/runner.py`

---

**Resolved By:** Unresolved (found by Claude Code)
**Time to Resolution:** N/A
