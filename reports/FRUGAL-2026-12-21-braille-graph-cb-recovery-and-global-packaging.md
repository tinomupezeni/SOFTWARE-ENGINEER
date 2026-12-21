# FRUGAL V1.4 — High-Res Braille Graphing, Decoupled CB Health/Recovery & Global Packaging

**Date:** 2026-12-21
**Project:** FRUGAL
**Type:** Feature Delivery / Packaging
**Status:** Completed

## Summary
Upgraded Frugal V1.4 with (1) a `btop`-style 2×4 Unicode Braille latency line graph with horizontal dashed CB threshold, dynamic latency-based curve coloring, cross-trip series persistence, and smooth Unicode block bars (`█ ▓ ▒ ░ ━ ─`); (2) decoupled execution health from circuit breaker state with timed `OPEN -> HALF-OPEN -> CLOSED` cooldown recovery; and (3) global single-command installation (`pyproject.toml`, XDG directories `~/.config/frugal/` & `~/.local/share/frugal/`, `frugal doctor`, and `install.sh` using `uv tool install` / `pipx`).

## Context / Trigger
Operator requested removing ASCII `.`/`|` progress/chart artifacts in favor of smooth Braille curves and Unicode block bars, fixing `HEALTH: 0%` on latency-based CB trips, and packaging Frugal like Claude Code so `frugal` can be installed and run globally from any directory.

## Scope
**Included:**
- `cli/tui/textual_app.py` + `cli/tui/textual_state.py`: persisted `latency_history` (backed by `probe_state.json["recent_latencies"]`), layered Braille curve + dashed threshold renderer, dynamic cyan/emerald/amber/red per-column curve coloring, smooth Unicode block bars (`render_smooth_pulse_bar`, `render_block_meter`), decoupled `health_pct()`, and `HALF-OPEN` cooldown countdown in header & Claude status widget.
- `orchestrator/probe_loop.py`: `DEFAULT_CB_COOLDOWN_S=30`, `DEFAULT_MAX_LATENCY_STREAK=2`, `classify_trip_kind`, `get_circuit_breaker_status`, `HALF-OPEN` trial recovery, and `recent_latencies` persistence.
- `config.py`: XDG Base Directory support (`~/.config/frugal`, `~/.local/share/frugal`), `.env` loader, `init_xdg_dirs()`, and dual-mode detection (repo-local in git checkouts vs XDG when installed globally or `FRUGAL_USE_XDG=1`).
- `pyproject.toml`, `cli/commands_doctor.py`, `cli/main.py` (`app` entry point + `frugal doctor`), `install.sh`.
- Unit & integration tests in `tests/test_textual_tui.py` and `tests/test_probe_loop_and_cli.py`.

**Excluded:**
- Publishing to public PyPI (packaged for direct `uv tool install` / `pipx install` from repo/local checkout).

## Method
1. Upgraded `render_latency_oscilloscope` to layer two `BrailleCanvas` instances (active curve + horizontal dashed threshold line) with per-column peak tracking so every cell colors smoothly relative to `DEFAULT_MAX_LATENCY_MS`.
2. Verified global installation with `uv tool install --force -e .`, executed `frugal doctor --init` and `FRUGAL_USE_XDG=1 frugal doctor --json` from `/tmp`, and verified global `frugal` PTY output from `/tmp` (Unicode Braille cells, smooth block bars, zero ASCII `||||` bars, zero opaque RGB backgrounds).

## Decisions & Findings
- **Dual-mode XDG vs repo-local paths in `config.py`:** Automatically uses `~/.config/frugal/` and `~/.local/share/frugal/` when installed as a non-git wheel or when `FRUGAL_USE_XDG=1` / `FRUGAL_CONFIG_DIR` / `FRUGAL_DATA_DIR` are set, while preserving repo-local paths during in-repo development and test runs.
- **Live `/sandbox/out` write probe inside `frugal doctor`:** Runs an actual 1-second `--cap-drop=ALL --read-only --network=none --user <uid>:<gid>` Docker write test instead of merely checking `docker info`, guaranteeing sandbox bind-mount permissions work on any host.

## Changes Made
Committed to `/home/shadowe/Projects/Frugal` on `main` (`461d293`, 11 files, `+906/-214`).

## Verification
- `.venv/bin/python -m pytest tests/test_textual_tui.py tests/test_probe_loop_and_cli.py tests/test_security_report_and_nuclei.py tests/test_scope_and_sandbox.py tests/test_adversarial_runner.py tests/test_btop_tui.py tests/test_cli.py -q`: **44 passed in 9.76s**.
- `uv tool install --force -e .` -> installed global `/home/shadowe/.local/bin/frugal` (`frugal==1.4.0`).
- `cd /tmp && frugal doctor --init` and `FRUGAL_USE_XDG=1 frugal doctor --json`: all 5 required checks `PASS` (`python_runtime`, `runtime_dirs`, `docker_sandbox`, `sandbox_out_write`, `iem_upg_safety_hashes` 21/21).
- Global `frugal` PTY from `/tmp`: `GLOBAL_FRUGAL_PTY_AND_BRAILLE_OK` (exit `0`, Unicode Braille cells present, smooth block bars present, zero ASCII `||||`, zero opaque RGB backgrounds).
- `bash -n install.sh`: `INSTALL_SH_SYNTAX_OK`.

## Follow-ups / Deferred
- Optional: add a GitHub Release / curl-pipe-bash URL in `README.md` once the repo is tagged for distribution.

## References
- Commit: `/home/shadowe/Projects/Frugal` `main` `461d293`
- Bug entry: `SOFTWARE-ENGINEER/Backend_and_API/FRUGAL-2026-12-21-cb-health-zero-and-permanent-stall.md`

---

**Completed By:** Antigravity
**Duration:** ~20 minutes
