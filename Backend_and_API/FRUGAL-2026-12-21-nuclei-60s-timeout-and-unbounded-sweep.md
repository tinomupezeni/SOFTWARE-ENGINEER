# `web-auth-surface-low-and-slow` Hung for 60s on Uncached Nuclei Image & Unbounded Template Sweep

**Date:** 2026-12-21
**Project:** FRUGAL
**Environment:** Development (Linux Docker 29.10.2)
**Severity:** High
**Status:** Resolved

## Summary
Running `web-auth-surface-low-and-slow` hung for ~60,062ms until killed by `subprocess.TimeoutExpired`, stalling the probing cycle, discarding partial findings, and skewing the live TUI's rolling latency average to 60s.

## Symptoms
- Every pass touching `web-auth-surface-low-and-slow` stalled for 60 seconds and failed with `ERR-001: nuclei: Command ... timed out after 60 seconds`.
- The 60s timeout duration was pushed into the TUI latency oscilloscope, skewing average latency to `60066ms`.
- Any partial findings emitted before timeout were discarded on `subprocess.TimeoutExpired`.

## Environment Details
- **Server/Host:** Local Linux workstation (`docker 29.10.2`)
- **Services Affected:** `tools/nuclei/scan.py`, `sandbox/runner.py`, `prober/adversarial_runner.py`, `arsenal/default/profiles/web-auth-surface-low-and-slow.json`
- **Related Components:** Docker image preflight, subprocess timeout handling, TUI telemetry
- **Time First Observed:** 2026-12-21 09:12 UTC+2

## Investigation Steps

### 1. Initial Diagnosis
Inspected `tools/nuclei/scan.py`, `arsenal/default/profiles/web-auth-surface-low-and-slow.json`, and local Docker images.

### 2. Root Cause Analysis
```bash
docker images --format "{{.Repository}}:{{.Tag}} {{.Size}}" | grep -E "nuclei|python|gitleaks|trivy"
```

### 3. Key Findings
- `projectdiscovery/nuclei:latest` was not pulled locally; `docker run` silently began pulling the image + template bundle until `adversarial_runner.py` killed it at 60s.
- `tools/nuclei/scan.py` passed unbounded `-tags headers,misconfig,exposure,cors,ssl` without `-rate-limit`, `-c`, `-mhe`, `-duc`, or `-no-interactsh`, and hardcoded `timeout=240` while ignoring angle parameters from `web-auth-surface-low-and-slow.json`.
- `sandbox/runner.py::run_docker_tool` discarded `exc.stdout` and `exc.stderr` on `subprocess.TimeoutExpired` and left timed-out containers running without `docker rm -f`.

## Root Cause
Uncached Docker image pull + unbounded Nuclei template/timeout flags + discarding partial stdout on `TimeoutExpired` caused 60s stalls, dropped partial results, and polluted latency telemetry.

## Prevention / Rule
**Guardrail:** `sandbox/runner.py::image_available()` preflights local Docker image presence before `run_docker_tool` in `tools/nuclei/scan.py`, `build_nuclei_args()` enforces bounded flags (`-duc`, `-no-interactsh`, `-timeout`, `-retries 1`, `-rate-limit`, `-c`, `-mhe 5`, and strips `exposure` in `baseline-fast`), `TimeoutExpired` captures partial stdout/stderr and returns POSIX `124` (`timed_out=True`), and `adversarial_runner.py` never records timeout durations into rolling latency samples. Enforced by `tests/test_security_report_and_nuclei.py`.

Every Docker-backed scanner fails fast in <1s when its image is absent and bounds runtime cleanly when present, while timeouts are tracked distinctly (`TIMEOUT`) without skewing response latency metrics.

## Solution

### Immediate Fix
- Updated `sandbox/runner.py` (`image_available`, `timed_out=True`, partial stdout/stderr capture, container `docker rm -f` cleanup).
- Updated `tools/nuclei/scan.py` (`build_nuclei_args`, angle CLI flags, partial JSONL flushing on rc `124`).
- Updated `arsenal/default/profiles/web-auth-surface-low-and-slow.json` (v1.1.0 bounded caps) and `prober/adversarial_runner.py` (angle flag forwarding + partial finding persistence + structured `TIMEOUT` telemetry without latency skew).
- Committed in Frugal `main` (`cdabf71`).

### Long-term Fix
Apply the same `image_available()` preflight and bounded `timed_out` partial-flush pattern to any future Docker-backed scanner added to `tools/`.

## Prevention
- [x] Unit tests for `build_nuclei_args` bounds, partial finding preservation on rc `124`, and zero latency skew on timeout
- [x] Live verification showing `web-auth-surface-low-and-slow` finishes in `0.357s` instead of hanging 60s when image is uncached

## Related Issues
- `SOFTWARE-ENGINEER/reports/FRUGAL-2026-12-21-nuclei-bounds-agent-reports-and-status-widget.md`

## References
- Commit: `/home/shadowe/Projects/Frugal` `main` `cdabf71`
- Files: `tools/nuclei/scan.py`, `sandbox/runner.py`, `prober/adversarial_runner.py`, `tests/test_security_report_and_nuclei.py`

---

**Resolved By:** Antigravity
**Time to Resolution:** ~15 minutes
