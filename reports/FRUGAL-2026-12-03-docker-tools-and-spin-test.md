# Wire Docker-Backed Security Tools into Frugal Registry and Run End-to-End Spin Test

**Date:** 2026-12-03
**Project:** FRUGAL
**Type:** Feature Implementation & Verification
**Status:** Completed

## Summary
Wired four Docker-backed industry security scanners (`gitleaks`, `trivy`, `semgrep`, `nuclei`) into Frugal's tool registry via a hardened stdlib-only Docker runner, fixed a live-discovered routing bug in `auth-log-analyzer`, and verified the full scan + auto-IGM self-learning pipeline end-to-end.

## Context / Trigger
User asked to check what cybersecurity tools Frugal currently had, take Frugal for a real spin test, wire in real Docker-backed scanners, fix the discovered `auth-log-analyzer` SSH `.log` bug, and run a live self-learning cycle.

## Scope
- **Included:**
  - Hardened Docker execution helper (`tools/docker_runner.py`).
  - Wrappers for `gitleaks`, `trivy`, `semgrep`, and `nuclei` emitting Frugal `ALERT:` lines.
  - Registry & CLI integration (`tools/registry.py`, `frugal_cli.py`).
  - Fix for `auth-log-analyzer` SSH `.log` vs HBEC `.jsonl` routing.
  - Unit tests for registry, parsers, and routing (`tests/test_tools_and_scan.py`).
  - Live execution tests for native tools, Gitleaks, Trivy, and auto-IGM scan flow.
- **Excluded:**
  - Human approval/deployment of the 4 pending verdicts (`ADR-005`: must be run by the human operator).
  - Pulling large `semgrep` / `nuclei` images during this turn (wrappers & parsers are unit-tested; images pull automatically on first invocation).

## Method
1. Audited `tools/registry.py` and host binaries (`docker` available; no native `trivy`/`gitleaks`/`semgrep`/`nuclei`).
2. Built `tools/docker_runner.py` with least-privilege container flags (`--rm`, `--cap-drop=ALL`, `--security-opt=no-new-privileges:true`, `--pids-limit=256`, `:ro` mounts, `--network=none` default).
3. Verified `gitleaks` and `trivy` live against `prober/fixtures`; caught and fixed Gitleaks `--report-path -` + `--no-banner` behavior during live testing.
4. Fixed `auth-log-analyzer` routing and verified against both `.log` and `.jsonl` fixtures.
5. Ran full `pytest` suite and live `./frugal scan` with auto-IGM enabled.

## Decisions & Findings
- **Thin Python wrappers + shared `docker_runner.py`:** Preserves `SecurityTool.resolve_executable()` contract and ADR-008 `live.py` extensibility while keeping all tool outputs uniform (`ALERT:`).
- **Gitleaks stdout quirk:** `zricethezav/gitleaks:latest` requires `--report-path -` (not `/dev/stdout`) and `--no-banner` (plus `[` prefix slicing in the parser) to emit clean JSON.
- **Non-TTY default tool selection:** `frugal scan` without `--tools` in non-TTY mode defaults to native tools (`include_docker=False`) to keep CI/scripts fast, while `--tools all` or explicit Docker tool IDs run Docker scanners.
- **Bug found & fixed:** `auth-log-analyzer` missed SSH `.log` files (logged in `Backend_and_API/FRUGAL-2026-12-03-auth-log-analyzer-ssh-routing.md`).

## Changes Made
- Created `tools/docker_runner.py`
- Created `tools/gitleaks/scan.py`, `tools/trivy/scan.py`, `tools/semgrep/scan.py`, `tools/nuclei/scan.py`
- Updated `tools/registry.py` (`DOCKER_TOOLS`, `ALL_TOOLS`, `resolve_executable_for_target`)
- Updated `frugal_cli.py` (Docker timeout handling, external scanner self-audit label, target-aware executable resolution)
- Updated `tests/test_tools_and_scan.py` (registry, routing, and 4 Docker parser unit tests)

## Verification
- `python3 -m pytest -q tests` -> all tests passing.
- Live `./frugal scan --target prober/fixtures --tools gitleaks --no-auto-igm --no-emit` -> caught `[gitleaks:jwt]`.
- Live `./frugal scan --target prober/fixtures --tools trivy --no-auto-igm --no-emit` -> caught `[trivy:secret:CRITICAL:aws-access-key-id]` and `[trivy:secret:MEDIUM:jwt-token]`.
- Live `./frugal scan --target prober/fixtures/distributed_bruteforce.log --tools auth-log-analyzer` -> caught distributed SSH brute-force.
- Live `./frugal scan --target /home/shadowe/Projects/Frugal --tools secret-scanner,sast-rules,web-headers-tls,auth-log-analyzer --provider auto` -> verified inline self-audit + auto-IGM handoff to 4 pending human approvals.

## Follow-ups / Deferred
- Human operator to review/approve/deploy the 4 pending verdicts (`VERDICT-36d9de287139`, `VERDICT-d9cc56896dc6`, `VERDICT-257299880870`, `VERDICT-f409bc2d70c1`).
- Live-exercise `semgrep` and `nuclei` containers once desired.
- Refresh root `README.md` to reflect the CLI, prober, and Docker tools.

## References
- `Backend_and_API/FRUGAL-2026-12-03-auth-log-analyzer-ssh-routing.md`
- `Project_Memory/FRUGAL/MAIN.md`

---

**Completed By:** Antigravity
**Duration:** ~20m
