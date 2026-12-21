# FRUGAL V1.4 Live-Only Textual TUI & Phase 1–3 Backend Wiring

**Date:** 2026-12-21
**Project:** FRUGAL
**Type:** Refactor / Architecture Decision
**Status:** Completed

## Summary
Removed all mock/demo data, synthetic latency waveforms, fake progress ticks, hardcoded targets, and `--demo` flags from Frugal's Textual TUI, and wired every pane, widget, and hotkey directly to Frugal's real Phase 1–3 backend modules via a thread-safe `queue.Queue` telemetry pipeline and backward-compatible `on_telemetry` / `on_gate` hooks.

## Context / Trigger
Following delivery of the initial Textual TUI (`245846c`), the operator directed that all simulated/demo paths be eliminated so the console strictly reports live system truth — showing honest idle/empty/error states rather than fabricated metrics whenever nothing is running or a backend/sandbox failure occurs.

## Scope
**Included:**
- Complete removal of `DEMO_INCIDENTS`, `ACTION_FOOTERS`, `toggle_demo`, `--demo`, `d` demo hotkey, `/demo`, `random` / `math.sin` waveform generation, and hardcoded `hbca.tech` strings across `cli/tui/` and `cli/main.py` (enforced by an automated static guard test).
- Optional, backward-compatible structured hooks added to backend modules:
  - `prober/adversarial_runner.py`: `on_telemetry` emitting `tool_start`, `health` (real per-probe or measured elapsed latency), and `tool_done` (including full error tracebacks).
  - `orchestrator/probe_loop.py`: forwards `on_telemetry` into `adversarial_runner.execute_arsenal_item`.
  - `scenario_harness/run_upgrade_eval.py` & `iem/run_evaluation.py`: `on_gate` emitting live `running` / `passed` / `failed` transitions for all 4 gates.
  - `cli/tui/commands.py`: `/upgrade` alias + passes `on_telemetry` and `on_gate` through `TuiContext`.
- Rebuilt `cli/tui/textual_state.py` (`LiveTelemetryEngine`) and `cli/tui/textual_app.py` (`FrugalTextualApp`) wired to real `scope.py`, `sandbox/runner.py`, `iem/integrity_check.py`, `orchestrator/probe_loop.py`, `orchestrator/run_cycle.py`, `prober/adversarial_runner.py`, `arsenal/registry.py`, `reporter/incident_ledger.py`, `igm/generate_upgrade.py`, `scenario_harness/run_upgrade_eval.py`, and `deploy_actor/version_ledger.jsonl`.
- Full error/traceback capture (`reports/tui_errors.log` + in-TUI `e` / `/errors` modal) with clean 1-line root-cause summaries in the live event stream.

**Excluded:**
- Modifying `prober/adversarial_runner.py`'s `TemporaryDirectory` permissions for `/sandbox/out` (observed live during verification and surfaced cleanly as a real finding/follow-up rather than masked).

## Method
1. Audited every backend module (`config.py`, `scope.py`, `probe_loop.py`, `run_cycle.py`, `adversarial_runner.py`, `sandbox/runner.py`, `integrity_check.py`, `run_evaluation.py`, `run_upgrade_eval.py`, `deploy.py`, `arsenal/registry.py`) to map exact fields and callback boundaries.
2. Introduced a thread-safe `queue.Queue` in `LiveTelemetryEngine` drained on Textual's 4Hz (`250ms`) interval, keeping the UI responsive while background workers execute Docker containers, probes, and IGM/IEM evaluations.
3. Verified live end-to-end against the real configured target (`scope.json` → `https://hbca.tech`) with real `probe_loop.run_probe_pass` passes (`web-baseline-headers` and sandboxed `http_endpoint_enum`), which immediately surfaced and let us fix three real telemetry polish issues:
   - Duplicate `0ms` fallback latency appended after profile tools when `health_events` was empty.
   - Python tracebacks displaying `"Traceback (most recent call last):"` as their 1-line summary instead of the actual final exception line (`_summarize_error_line()`).
   - Duplicate `✖ <tool> error` and `▶ Firing ...` event lines emitted by both `probe_loop` and `adversarial_runner`.

## Decisions & Findings
- **Indeterminate pulse bars over fake percentages:** Tools that only emit start/done events render an honest animated spinner (`⠋..⠏`) and indeterminate sliding bar (`[...====.........]`) while `EXECUTING`, transitioning to `COMPLETE` (with real elapsed ms + finding count) or `ERROR` (with root-cause summary).
- **Real sandbox error observed during live verification:** Running `http_endpoint_enum` in `--cap-drop=ALL` Docker (`python:3.12-slim`) raised `PermissionError: [Errno 13] Permission denied: '/sandbox/out/events.jsonl'` because `tempfile.TemporaryDirectory()` creates a `0700` host dir owned by UID 1000 while container UID 0 lacks `CAP_DAC_OVERRIDE`. The TUI captured the full traceback in `reports/tui_errors.log`, surfaced the exact exception line in Pane 4 and Pane 1 (`http_endpoint_enum -> ERROR`), and remained completely responsive without crashing.

## Changes Made
Committed to `/home/shadowe/Projects/Frugal` on `main` (`e93c550`):
- `cli/tui/textual_state.py` — `LiveTelemetryEngine` (thread-safe `queue.Queue`, rolling 60s latency window, live sandbox check, real IEM/scope/CB/arsenal/incident/IGM/deploy state, error capture).
- `cli/tui/textual_app.py` — Live-only `FrugalTextualApp` (empty oscilloscope grid when idle, indeterminate spinner for executing tools, live selected-incident footer, `e`/`/errors` modal, `p` auto loop driving `probe_loop` + `orchestrator/run_cycle.py`).
- `cli/tui/textual_app.tcss` — Scrollable `#swarm-scroll` and `#arsenal-scroll` containers for dynamic registry lists.
- `cli/tui/__init__.py`, `cli/main.py` — Removed `--demo` flag and `demo` argument.
- `prober/adversarial_runner.py`, `orchestrator/probe_loop.py`, `scenario_harness/run_upgrade_eval.py`, `iem/run_evaluation.py`, `cli/tui/commands.py` — Added optional `on_telemetry` and `on_gate` hooks and `/upgrade` alias.
- `tests/test_textual_tui.py` — Replaced demo tests with static zero-mock guard + live-only unit & Textual `Pilot` tests.

## Verification
- `.venv/bin/python -m pytest tests/test_textual_tui.py tests/test_btop_tui.py tests/test_repl_session.py tests/test_probe_loop_and_cli.py tests/test_adversarial_runner.py tests/test_upgrade_igm_iem.py -v`: **33 passed** (including real Docker 4-gate sandbox upgrade eval).
- `python3 -m pytest tests/test_textual_tui.py tests/test_btop_tui.py -q` (system Python 3.14 without Textual): **14 passed, 4 skipped**.
- Live end-to-end Textual verification pressing `o` against real `scope.json` (`https://hbca.tech`):
  - `web-baseline-headers`: `EXECUTING -> COMPLETE`, real latency `3903ms`, Pane 2 badges `[MED: 1] [OPEN: 1]` synced with `reports/incidents.jsonl`.
  - `http_endpoint_enum`: `PENDING -> EXECUTING -> ERROR` (`22664ms`), real `/sandbox/script.py` `PermissionError` surfaced cleanly in Pane 4 & `reports/tui_errors.log` without crashing the TUI.
- Live PTY smoke test of `./frugal` at `132×40`: `LIVE_PTY_OK` (`112,328` bytes, exit `0`, zero tracebacks).

## Follow-ups / Deferred
- Fix `prober/adversarial_runner.py::_default_probe_executor` temporary `/sandbox/out` directory permissions (`os.chmod(out_dir, 0o777)` or matching `--user` / `tmpfs`) so `http_endpoint_enum` can write `/sandbox/out/events.jsonl` under `--cap-drop=ALL`.

## References
- Commit: `/home/shadowe/Projects/Frugal` `main` `e93c550`
- Supersedes demo-mode portions of: `SOFTWARE-ENGINEER/reports/FRUGAL-2026-12-21-textual-realtime-tui.md`

---

**Completed By:** Antigravity
**Duration:** ~20 minutes
