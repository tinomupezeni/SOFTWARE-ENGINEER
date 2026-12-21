# Sandbox `--cap-drop=ALL` Containers Fail with `PermissionError` Writing to `/sandbox/out/events.jsonl`

**Date:** 2026-12-21
**Project:** FRUGAL
**Environment:** Development (Linux Docker 29.10.2, `python:3.12-slim`)
**Severity:** High
**Status:** Resolved

## Summary
Python probe scripts (such as `http_endpoint_enum.py`) executed via `sandbox/runner.py::run_python_in_sandbox` completed all HTTP requests (~18–22s) and then crashed with `PermissionError: [Errno 13] Permission denied: '/sandbox/out/events.jsonl'` when flushing results to the bind-mounted output directory.

## Symptoms
- Running `http_endpoint_enum` against an authorized target failed at the end of execution:
  `PermissionError: [Errno 13] Permission denied: '/sandbox/out/events.jsonl'`
- `prober/adversarial_runner.py` recorded 0 events and marked the probe pass as `ERROR` even though all HTTP probes completed.

## Environment Details
- **Server/Host:** Local Linux workstation (`uid=1000`, `gid=1000`)
- **Services Affected:** `sandbox/runner.py`, `prober/adversarial_runner.py`, `arsenal/live/probes/http_endpoint_enum.py`
- **Related Components:** Docker `--cap-drop=ALL` + `--read-only` sandbox execution
- **Time First Observed:** 2026-12-21 09:13 UTC+2

## Investigation Steps

### 1. Initial Diagnosis
Inspected `reports/tui_errors.log` captured by the live Frugal TUI during a real probe pass against `https://hbca.tech`. The traceback originated at `http_endpoint_enum.py:167` (`out_path.write_text(...)`) writing `/sandbox/out/events.jsonl`.

### 2. Root Cause Analysis
Checked `prober/adversarial_runner.py::_default_probe_executor` and `sandbox/runner.py::build_docker_command`:

```python
# prober/adversarial_runner.py
with tempfile.TemporaryDirectory(prefix="frugal-probe-") as tmp:
    tmp_dir = Path(tmp)
    prof_file, out_dir = tmp_dir / "profile.json", tmp_dir / "out"
    out_dir.mkdir(parents=True, exist_ok=True)
    # Mounted as: (out_dir, "/sandbox/out", False) -> :rw
```

### 3. Key Findings
- `/sandbox/out` was already mounted read-write (`:rw`).
- `tempfile.TemporaryDirectory()` creates the parent directory with mode `0700` and `out_dir` with mode `0755` owned by host UID `1000:1000`.
- `sandbox/runner.py` omitted `--user <uid>:<gid>`, so `python:3.12-slim` executed as container UID `0` (root), while `--cap-drop=ALL` stripped `CAP_DAC_OVERRIDE` and `CAP_DAC_READ_SEARCH`.
- Without `CAP_DAC_OVERRIDE`, UID `0` is treated as a non-owner (`other`) on the UID `1000`-owned bind mount and cannot create files inside `/sandbox/out`.

## Root Cause
Running a `--cap-drop=ALL` container as default UID `0` without passing `--user <host_uid>:<host_gid>` leaves the container process without `CAP_DAC_OVERRIDE` and with a different UID than the host-owned `tempfile.TemporaryDirectory` bind mount (`/sandbox/out`), causing every write to fail with `EACCES` (`PermissionError`).

## Prevention / Rule
**Guardrail:** `sandbox/runner.py::run_python_in_sandbox` always passes `--user f"{os.getuid()}:{os.getgid()}"` by default to `docker run`, enforced by `TestHardenedSandbox::test_build_docker_command_supports_non_root_user_mapping` in `tests/test_scope_and_sandbox.py`.

Matching container UID/GID to the host user simultaneously fixes bind-mount ownership under `--cap-drop=ALL`, avoids root-owned artifacts on the host, and removes UID `0` from untrusted sandbox containers without weakening `--read-only` or `--cap-drop=ALL`.

## Solution

### Immediate Fix
Added optional `user: str | None = None` to `build_docker_command` and `run_docker_tool`, and defaulted `run_python_in_sandbox` to `f"{os.getuid()}:{os.getgid()}"` in `sandbox/runner.py` (commit `991db4e` on Frugal `main`).

```bash
cd /home/shadowe/Projects/Frugal
.venv/bin/python -m pytest tests/test_scope_and_sandbox.py tests/test_upgrade_igm_iem.py tests/test_textual_tui.py -v
```

### Long-term Fix
Keep all untrusted Python probe/detector sandboxes running non-root (`--user <uid>:<gid>`) with `--cap-drop=ALL`, `--security-opt=no-new-privileges:true`, `--read-only`, and explicit `:rw` mounts only for dedicated per-run output directories.

## Prevention
- [x] Unit test verifying `--user` flag emission alongside `--cap-drop=ALL` and `--read-only`
- [x] Live end-to-end verification running `http_endpoint_enum` in Docker against `https://hbca.tech` (0 errors, 10 real latency samples, 4 findings ingested into `incident_ledger.py`)

## Related Issues
- `SOFTWARE-ENGINEER/reports/FRUGAL-2026-12-21-live-only-tui-backend-wiring.md`

## References
- Commit: `/home/shadowe/Projects/Frugal` `main` `991db4e`
- Files: `sandbox/runner.py`, `prober/adversarial_runner.py`, `tests/test_scope_and_sandbox.py`

---

**Resolved By:** Antigravity
**Time to Resolution:** ~10 minutes
