# Scout `POST /api/scout/target` fails with `unrecognized arguments: --json`

**Date:** 2026-12-25
**Project:** FRUGAL
**Environment:** Development
**Severity:** High
**Status:** Resolved

## Summary
Adding an authorized host from Frugal Scout's `Scope & target` web view failed with `frugal: error: unrecognized arguments: --json` because `api/cli_bridge.py::run_cli()` automatically appends `--json` to every call while `frugal target set` never defined a `--json` flag in `cli/main.py`. During the audit of sibling `api/scout.py` CLI calls, a second latent defect was also fixed: `GET /api/scout/target/verify/{target}` lacked `tolerate_nonzero=True`, causing blocked targets (exit code `1`) to return HTTP `422` instead of valid `{"allowed": false, ...}` JSON.

## Symptoms
- Submitting a host (e.g. `student.hbca.tech`) in the web UI's `Scope & target` panel failed with HTTP `422` and displayed:
  `usage: frugal ... frugal: error: unrecognized arguments: --json`
- Querying `GET /api/scout/target/verify/<blocked-host>` returned HTTP `422` instead of HTTP `200` with `allowed: false`.

## Environment Details
- **Server/Host:** Local dev (`127.0.0.1:8787` uvicorn + `127.0.0.1:5173` Vite)
- **Services Affected:** Frugal v2 API (`api/scout.py`), `frugal` CLI (`cli/main.py`, `cli/commands_target.py`)
- **Related Components:** `api/cli_bridge.py`, `web/src/views/ScopeView.tsx`
- **Time First Observed:** 2026-12-25

## Investigation Steps

### 1. Initial Diagnosis
Inspected `cli/main.py` around `p_tgt_set` (`frugal target set`), `cli/commands_target.py::cmd_target_set`, and all `_call(...)` invocations in `api/scout.py` and `api/forge.py`.

### 2. Root Cause Analysis
```bash
grep -rn "_call(" /home/shadowe/Projects/Frugal/api/
```
Confirmed `api/scout.py::set_target()` called `_call(["target", "set", ...])`, which delegates to `run_cli(..., json_output=True)` and unconditionally appends `--json`. Unlike `target show` and `target verify`, `target set` had no `--json` option defined on its argparse subparser. In the same pass, `target verify` was found to return exit code `1` for blocked targets while `verify_target()` omitted `tolerate_nonzero=True`.

### 3. Key Findings
- `frugal target set` lacked `--json` in `cli/main.py` and always printed human text in `cmd_target_set`.
- `api/scout.py::verify_target()` lacked `tolerate_nonzero=True` (same class of exit-code-is-a-result bug previously fixed on `/verify`, `/forge/upgrades/eval`, and `/probe/once`).
- `web/src/views/ScopeView.tsx` displayed errors inside `<EmptyState>` and did not refresh `RunBar` after a successful scope update.

## Root Cause
`api/cli_bridge.py::run_cli()` assumes every subcommand called with `json_output=True` accepts `--json`, with no automated check verifying the API's CLI invocations against `cli.main.build_parser()`.

## Prevention / Rule
**Guardrail:** `TestCLITargetAndIncidents.test_target_set_json_flag_and_api_json_contract_guardrail` in `tests/test_cli_target_incidents.py` parses every CLI subcommand invoked by `api/` with `json_output=True` against `importlib.import_module("cli.main").build_parser()` with `--json` appended and asserts `args.json is True`.

This catches any future mismatch between `api/cli_bridge.py`'s auto-appended `--json` convention and the CLI's argparse definitions in the fast unit suite before it can reach the web UI.

## Solution

### Immediate Fix
- Added `--json` to `p_tgt_set` in `cli/main.py` and updated `cmd_target_set` in `cli/commands_target.py` to emit pure JSON (delegating to `cmd_target_show(..., json=True)`) when `--json` is passed.
- Updated `api/scout.py::set_target` to return `_call(args)` directly (also supporting `add_host`, `add_cidr`, `add_url`) and added `tolerate_nonzero=True` to `api/scout.py::verify_target`.
- Updated `web/src/views/ScopeView.tsx` to render errors cleanly in a red error banner, update local state from the POST response, and notify `App.tsx` to refresh `RunBar`.

### Long-term Fix
Keep the CLI contract guardrail test updated whenever new `api/` routes shell out to `frugal` subcommands.

## Prevention
- [x] Code changes required (`cli/main.py`, `cli/commands_target.py`, `api/scout.py`, `web/src/views/ScopeView.tsx`)
- [x] Automated guardrail test added (`tests/test_cli_target_incidents.py`)

## Related Issues
- `Backend_and_API/FRUGAL-2026-12-23-scout-probe-once-nonzero-exit-422.md`

## References
- Files: `cli/main.py`, `cli/commands_target.py`, `api/scout.py`, `web/src/views/ScopeView.tsx`, `tests/test_cli_target_incidents.py`

---

**Resolved By:** Antigravity (Gemini)
**Time to Resolution:** ~5 minutes
