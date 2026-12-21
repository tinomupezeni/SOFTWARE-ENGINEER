# FRUGAL V1.4 — `MISSING_IMAGE` Diagnostics, Built-In Clipboard Copy & 7-Row Continuous Braille Graph

**Date:** 2026-12-21
**Project:** FRUGAL
**Type:** UX & Observability Polish
**Status:** Completed

## Summary
Delivered three targeted TUI and diagnostics upgrades to Frugal V1.4: (1) first-class `MISSING_IMAGE` status with crisp `docker pull` remediation hints in `frugal doctor` and all TUI panes; (2) full built-in clipboard copy (`c` selected item, `C`/`y` diagnostics bundle, `[c] Copy Full Details` modal button/binding, OSC 52 + `wl-copy`/`xclip`/`xsel` fallback, and `Shift+drag` terminal selection tips); and (3) a 7-row continuous Bresenham Braille latency graph with faint stippled area fill, fixed-width 7-char Y-axis gutter, and a non-destructive muted gray threshold pass.

## Context / Trigger
During live runs, missing `projectdiscovery/nuclei:latest` showed up as a truncated exit-3 error, Textual's mouse capture prevented quick copy-paste of incidents/errors, and the 4-row Braille chart looked vertically cramped with threshold dots overlapping the curve.

## Scope
**Included:**
- `prober/adversarial_runner.py`, `cli/commands_doctor.py`, `cli/tui/textual_state.py`, `cli/tui/textual_app.py`: structured `MISSING_IMAGE` state + `docker pull <image>` hint.
- `cli/tui/textual_app.py`, `cli/tui/textual_state.py`, `cli/tui/textual_app.tcss`, `cli/tui/commands.py`: `copy_text_to_clipboard` (OSC 52 + `wl-copy`/`xclip`/`xsel`), `c` / `C` / `y` hotkeys with toast notifications, `[c] Copy Full Details` button in `DetailModal`, and `Shift+drag` hints in Pane 4 subtitle, command bar, and `/help`.
- `cli/tui/textual_app.py`, `cli/tui/textual_app.tcss`: expanded `#pane-telemetry` (`16` rows, `#telemetry-top` `8` rows -> 7 Braille rows + 1 sub-stats row), continuous Bresenham interpolation + faint stippled area fill + fixed-width right-aligned `7-char` Y-axis gutter + separate muted gray dashed threshold pass.
- `tests/test_textual_tui.py`: unit & Pilot tests for 7-row Braille curve, `MISSING_IMAGE`, and `c`/`y`/modal clipboard copy.

## Method
1. Separated active curve, stippled area fill, and dashed threshold onto three independent `BrailleCanvas` layers so active curve cells always render cleanly without threshold dots fracturing the waveform.
2. Verified `frugal doctor`, 31 unit/Pilot tests, and a live probe pass (`o`) against `https://hbca.tech` inspecting the exact 7-row Braille output and clipboard payloads.

## Decisions & Findings
- **OSC 52 + native Linux clipboard fallback (`wl-copy` / `xclip` / `xsel`):** Ensures clipboard copy works seamlessly across local Wayland/X11 terminals as well as remote SSH/tmux sessions.
- **Keep `MISSING_IMAGE` distinct from `ERROR` and `TIMEOUT`:** Prevents an unpulled optional scanner image from polluting `reports/tui_errors.log` or appearing like a runtime crash.

## Changes Made
Committed and pushed to `/home/shadowe/Projects/Frugal` on `main` (`fd98974`, 7 files, `+370/-64`).

## Verification
- `frugal doctor`: all 5 required checks `PASS`; `nuclei_scanner` cleanly prints `[WARN] MISSING_IMAGE — run: docker pull projectdiscovery/nuclei:latest`.
- `.venv/bin/python -m pytest tests/test_textual_tui.py tests/test_probe_loop_and_cli.py tests/test_security_report_and_nuclei.py tests/test_btop_tui.py -v`: **31 passed in 12.16s**.
- Live TUI pass (`o` against `https://hbca.tech`): rendered 7-row continuous Bresenham Braille curve with faint area fill, aligned `8337ms ┤ / 4168ms ┤ / 0ms ┤` gutter, and verified `c` + `y` clipboard copies cleanly.

## Follow-ups / Deferred
- None.

## References
- Commit: `/home/shadowe/Projects/Frugal` `main` `fd98974`

---

**Completed By:** Antigravity
**Duration:** ~10 minutes
