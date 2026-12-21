# FRUGAL V1.4 Real-Time High-Density Textual Cyber Ops TUI

**Date:** 2026-12-21
**Project:** FRUGAL
**Type:** Feature Delivery / Architecture Decision
**Status:** Completed

## Summary
Built a real-time, high-density Python Textual terminal user interface for FRUGAL V1.4 featuring a pitch-black cyber operations theme (`#000000` / `#1E293B`), 250ms dual-color Braille latency oscilloscope, animated `(-_•)` swarm heartbeat and 5-tool progress matrix, deduplicated incident ledger with severity badges and modal inspection, 4-gate IGM self-improvement pipeline tree, live scrolling autonomous action log, and `/` slash command bar with inline Tab autocomplete — wired to Frugal's real backend with an interactive `--demo` simulation toggle and zero-regression fallback to the legacy stdlib `curses` TUI (`--curses`) and REPL (`--repl`).

## Context / Trigger
After fixing curses TUI usability bugs (`afde3db`), the operator requested a richer, alive, high-density Textual TUI (min `120x36`, dark ANSI palette) displaying continuous active cyber probing, tool coordination, finding discovery, and 4-gate self-improvement loop telemetry in real time.

## Scope
**Included:**
- Project-local `.venv` provisioned with `uv` (`textual==8.2.8`, `pytest==9.2.0`), added to `.gitignore`, and wired into `./frugal` launcher (with automatic fallback to system `python3` when `.venv` is absent).
- Pure-Python reactive state & telemetry engine (`cli/tui/textual_state.py`) integrating real `scope.py`, `orchestrator/probe_loop.py`, `reporter/incident_ledger.py`, `arsenal/registry.py`, `candidates/`, and `iem/verdicts/`, plus `--demo` / `d` live simulation mode.
- Full Textual application (`cli/tui/textual_app.py`) and stylesheet (`cli/tui/textual_app.tcss`) implementing the Header Bar, 4 high-density panes, `DetailModal`, `CommandInput` (inline Tab autocomplete + `select_on_focus=False`), single-flight background command worker, and daemon continuous prober.
- CLI flags (`--demo`, `--curses`) in `cli/main.py` and automatic Textual -> curses -> REPL fallback chain in `cli/tui/__init__.py`.
- Comprehensive unit, async Textual `Pilot`, and live PTY smoke tests (`tests/test_textual_tui.py`).

**Excluded:**
- Removing or rewriting the stdlib `curses` TUI (`cli/tui/app.py`): intentionally preserved as a zero-dependency fallback (`--curses` or interpreters without `textual`).
- Bypassing ADR-005 human approval in live mode: live mode strictly routes `/approve` and `/deploy` through Frugal's existing separation-of-duties handlers in `cli/tui/commands.py`.

## Method
1. Separated pure-Python state transitions and disk snapshot loading (`textual_state.py`) from Textual widgets (`textual_app.py`) so telemetry, swarm progress, 4-gate IGM stepping, and badge counts are deterministically unit-testable without a TTY or Textual installed.
2. Reused Frugal's existing `BrailleCanvas` (`cli/tui/braille.py`), slash-command executor (`cli/tui/commands.py`), and autocomplete registry (`cli/tui/widgets.py`) to avoid logic drift between the Textual TUI, curses TUI, and REPL.
3. Exercised interactive flows with Textual's headless `Pilot` test harness (`app.run_test(size=(132, 40))` and `(100, 30)`), which caught two real UX defects during development before shipping:
   - `Input.select_on_focus=True` caused pressing `/` followed by typing a command to overwrite the leading `/`. Fixed via `select_on_focus=False`.
   - `Screen`'s default `Tab` focus-cycling binding preempted `App.on_key` when `#cmd-input` was focused. Fixed by subclassing `CommandInput(Input)` and handling `tab` / `escape` in `CommandInput._on_key`.
4. Verified end-to-end rendering and clean shutdown in real Linux PTYs for both `./frugal --demo` (`132x40`) and `./frugal --curses` (`120x36`).

## Decisions & Findings
- **Local `.venv` + fallback chain over global pip install:** System Python 3.14 on the host does not include `textual`; provisioning `.venv` via `uv` and preferring `.venv/bin/python` inside `./frugal` keeps the host Python clean while preserving zero-dependency stdlib operation (`cli/tui/app.py`) whenever `textual` is unavailable.
- **Incremental `ListView` diffing:** Rebuilding `#incident-list` on every 250ms tick would clobber selection and scroll position; tracking an incident tuple signature ensures `ListView` only refreshes when ledger state actually changes.
- **Monotonic event drain queue (`drain_events()`):** Prevents missed or duplicated log writes in `RichLog` even after the 250-event ring buffer wraps.

## Changes Made
Committed to `/home/shadowe/Projects/Frugal` on `main` (`245846c`):
- `cli/tui/textual_state.py` (new) — `TelemetryEngine`, `SwarmToolState`, `IgmGateState`, `IgmPipelineState`, `LogEvent`, real backend loader + demo loop.
- `cli/tui/textual_app.tcss` (new) — Pitch-black `#000000` / `#1E293B` layout stylesheet with 55%/45% middle split, autocomplete overlay, and `DetailModal`.
- `cli/tui/textual_app.py` (new) — `FrugalTextualApp`, `CommandInput`, `DetailModal`, `render_dual_oscilloscope`, single-flight command worker, and background prober.
- `cli/tui/__init__.py` — Primary Textual launcher with `--curses` / `ImportError` / non-TTY fallback chain.
- `cli/main.py` — Added `--demo` and `--curses` CLI flags.
- `frugal` — Launcher prefers `.venv/bin/python` when present, else falls back to `python3`.
- `.gitignore` — Added `.venv/`.
- `tests/test_textual_tui.py` (new) — 8 unit + async Textual `Pilot` tests.

## Verification
- Full Frugal test suite in `.venv`: **78 passed in 170.30s** (`.venv/bin/python -m pytest -q`, including live Docker sandbox IEM tests and all 8 new Textual tests).
- System Python 3.14 fallback check (no `textual` installed): **13 passed, 5 skipped in 1.36s** (`python3 -m pytest tests/test_textual_tui.py tests/test_btop_tui.py -v`), proving pure-Python engine + curses fallback remain 100% healthy.
- Live PTY smoke test of `./frugal --demo` at `132x40`: rendered `181,338` bytes containing `FRUGAL V1.4` header + all 4 panes, exited cleanly with code `0` on `q`, zero tracebacks.
- Live PTY smoke test of `./frugal --curses` at `120x36`: exited cleanly with code `0` on `q`.

## Follow-ups / Deferred
- Add an optional `pyproject.toml` / `requirements-tui.txt` if Frugal is later packaged for distribution outside the local repo `.venv`.
- Consider adding a mouse-clickable filter bar on Pane 2 (`ALL | CRIT | HIGH | OPEN | MITIGATED`) once multi-target live sweeps grow larger ledgers.

## References
- Commit: `/home/shadowe/Projects/Frugal` `main` `245846c`
- Prior TUI bug-log entry: `SOFTWARE-ENGINEER/Frontend_and_UI/FRUGAL-2026-12-21-tui-autocomplete-scrolling-and-concurrency-fixes.md`
- Key files: `cli/tui/textual_app.py`, `cli/tui/textual_state.py`, `cli/tui/textual_app.tcss`, `tests/test_textual_tui.py`

---

**Completed By:** Antigravity
**Duration:** ~15 minutes
