# Undefined `frugal_tui` Color Constants Crash Zero-Arg `frugal` in Interactive TTY

**Date:** 2026-12-21
**Project:** FRUGAL
**Environment:** Development / Local CLI
**Severity:** High
**Status:** Resolved

## Summary
Running `frugal` with no arguments in an interactive terminal crashed with `AttributeError: module 'frugal_tui' has no attribute 'CYAN'` at `cli/main.py:57`. A full audit of `cli/` also uncovered two additional undefined `frugal_tui` color references (`tui.CYAN` and `tui.GRAY`) in `cli/commands_scan.py`.

## Symptoms
- Running `frugal` with no arguments in a TTY raised `AttributeError: module 'frugal_tui' has no attribute 'CYAN'` inside `_print_cli_quickstart()`.
- Low-severity rows in `frugal scan <url>` (`_sev_color`) and the legacy scan summary rule in `cli/commands_scan.py` would similarly fail on `tui.CYAN` and `tui.GRAY`.

## Environment Details
- **Server/Host:** Local Linux workstation (`/home/shadowe/Projects/Frugal`)
- **Services Affected:** `frugal` CLI entrypoint (`cli/main.py`, `cli/commands_scan.py`)
- **Related Components:** `frugal_tui.py`
- **Time First Observed:** 2026-12-21 22:39 +02:00

## Investigation Steps

### 1. Initial Diagnosis
Inspected `frugal_tui.py` palette constants (`EMERALD`, `WHITE_BOLD`, `WHITE`, `DIM`, `DIM_DARK`, `RED`, `AMBER`) and ran an automated scan of every `tui.<ATTR>` token across `cli/**/*.py` against `dir(frugal_tui)`.

### 2. Root Cause Analysis
```bash
python3 -c "import pathlib, re, frugal_tui; ..."
```
Found three invalid attribute references:
- `cli/main.py:57`: `tui.CYAN`
- `cli/commands_scan.py:53`: `tui.CYAN`
- `cli/commands_scan.py:367`: `tui.GRAY`

### 3. Key Findings
- Automated unit tests ran under captured non-TTY stdout/stdin, where zero-arg `frugal` took the REPL fallback instead of `_print_cli_quickstart()`.
- `frugal_tui.py` only defines `EMERALD`, `WHITE`, `WHITE_BOLD`, `DIM`, `DIM_DARK`, `RED`, and `AMBER` (no `CYAN` or `GRAY`).

## Root Cause
New CLI presentation helpers referenced assumed ANSI constant names (`tui.CYAN`, `tui.GRAY`) that do not exist in `frugal_tui.py`, and the zero-arg TTY quickstart path was not covered by unit tests or an attribute-existence check.

## Prevention / Rule
**Guardrail:** Static attribute-audit test (`test_zero_arg_tty_quickstart_and_valid_frugal_tui_attributes` in `tests/test_cli_workflow_and_verifier.py`) that directly exercises `_print_cli_quickstart()` AND scans every `cli/**/*.py` module to assert every `tui.<ATTR>` reference exists in `dir(frugal_tui)`.

This prevents any future CLI edit from introducing an undefined `frugal_tui` constant regardless of whether the branch executes only under interactive TTY conditions.

## Solution

### Immediate Fix
- Updated `cli/main.py` `_print_cli_quickstart()` to use `tui.EMERALD` (and aligned ANSI-padded command columns cleanly).
- Updated `cli/commands_scan.py` to replace `tui.CYAN` -> `tui.WHITE` and `tui.GRAY` -> `tui.DIM_DARK`.
- Verified `script -qec frugal /dev/null` and `frugal --help` both exit `0` with clean output.

### Long-term Fix
- Added the `dir(frugal_tui)` audit test and `_print_cli_quickstart()` regression test in `tests/test_cli_workflow_and_verifier.py`.

## Prevention
- [x] Code changes required (`cli/main.py`, `cli/commands_scan.py`)
- [x] Regression & static attribute-audit test added (`tests/test_cli_workflow_and_verifier.py`)

## Related Issues
- Follow-up to `SOFTWARE-ENGINEER/reports/FRUGAL-2026-12-21-action-first-cli-and-true-positive-verifier.md`

## References
- `cli/main.py`, `cli/commands_scan.py`, `frugal_tui.py`, `tests/test_cli_workflow_and_verifier.py`

---

**Resolved By:** Antigravity
**Time to Resolution:** 5 minutes
