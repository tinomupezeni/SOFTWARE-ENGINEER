# `auth-log-analyzer` silently returns CLEAN on plain SSH `.log` files

**Date:** 2026-12-03
**Project:** FRUGAL
**Environment:** Development
**Severity:** High
**Status:** Resolved

## Summary
Running `./frugal scan --target <ssh.log> --tools auth-log-analyzer` returned `[CLEAN] (0 alerts)` on a known distributed SSH brute-force log (`prober/fixtures/distributed_bruteforce.log`) because `tools/registry.py` pointed `auth-log-analyzer` solely at the HBEC JSONL detector instead of routing plain SSH logs to `baseline-ssh-detector`.

## Symptoms
- `./frugal scan --target prober/fixtures/distributed_bruteforce.log --tools auth-log-analyzer --no-auto-igm --no-emit` printed `Target scan [live] : [CLEAN] (0 alerts)` even though `lab/tools/baseline-ssh-detector/live.py` detects distributed SSH brute-force.
- The same command against `prober/fixtures/hbec_distributed_stuffing.jsonl` correctly emitted 1 `ALERT:`.

## Environment Details
- **Server/Host:** Local Linux dev host (`/home/shadowe/Projects/Frugal`)
- **Services Affected:** `frugal_cli.py`, `tools/registry.py`
- **Related Components:** `lab/tools/baseline-ssh-detector/live.py`, `lab/tools/hbec-auth-detector/live.py`
- **Time First Observed:** 2026-12-03

## Investigation Steps

### 1. Initial Diagnosis
Ran a real spin test of all four registered tools via `./frugal scan` and noticed `auth-log-analyzer` missed a known SSH brute-force fixture.

### 2. Root Cause Analysis
Inspected `tools/registry.py` lines 40-52 and `frugal_cli.py:_run_tool_against_target()`.

```bash
./frugal scan --target prober/fixtures/distributed_bruteforce.log --tools auth-log-analyzer --no-auto-igm --no-emit
./frugal scan --target prober/fixtures/hbec_distributed_stuffing.jsonl --tools auth-log-analyzer --no-auto-igm --no-emit
```

### 3. Key Findings
- `auth-log-analyzer` listed both `lab/tools/baseline-ssh-detector/detect.py` and `lab/tools/hbec-auth-detector/detect.py` in `probe_target_tools`, so self-audit probes ran both detectors.
- However, `reference_script` pointed only to `lab/tools/hbec-auth-detector/detect.py`, and `_run_tool_against_target()` called `tool.resolve_executable(ROOT)` unconditionally.
- Because `hbec-auth-detector` skips non-JSON lines, plain SSH `.log` files silently produced 0 alerts.

## Root Cause
Multi-format tool `auth-log-analyzer` resolved a single static `reference_script` (`hbec-auth-detector`) for live target scans regardless of whether the target log was JSONL or plain-text SSH syslog.

## Prevention / Rule
**Guardrail:** `tests/test_tools_and_scan.py::test_auth_log_analyzer_routes_ssh_log_and_hbec_jsonl` asserts both executable routing and an end-to-end CLI scan alert on `distributed_bruteforce.log`.

This regression test runs in `pytest` and will fail immediately if `auth-log-analyzer` ever stops routing plain SSH logs to `baseline-ssh-detector` or stops alerting on distributed SSH fixtures.

## Solution

### Immediate Fix
Added `SecurityTool.resolve_executable_for_target(target_str, root)` in `tools/registry.py` to route `.jsonl` (or JSON-line-sniffed) logs to `hbec-auth-detector` and plain SSH logs to `baseline-ssh-detector` (honoring ADR-008 `live.py` over reference for each), and wired `_run_tool_against_target()` in `frugal_cli.py` to call it.

```bash
./frugal scan --target prober/fixtures/distributed_bruteforce.log --tools auth-log-analyzer --no-auto-igm --no-emit
# -> Target scan [live] : [1 FINDING(S)] ALERT: distributed brute-force against labuser
```

### Long-term Fix
Keep multi-format tools dispatched via `resolve_executable_for_target` and covered by per-format end-to-end scan tests.

## Prevention
- [x] Code changes required (`tools/registry.py`, `frugal_cli.py`)
- [x] Regression test added (`tests/test_tools_and_scan.py`)

## Related Issues
- See `reports/FRUGAL-2026-12-03-docker-tools-and-spin-test.md`

## References
- `/home/shadowe/Projects/Frugal/tools/registry.py`
- `/home/shadowe/Projects/Frugal/frugal_cli.py`
- `/home/shadowe/Projects/Frugal/tests/test_tools_and_scan.py`

---

**Resolved By:** Antigravity
**Time to Resolution:** ~15m
