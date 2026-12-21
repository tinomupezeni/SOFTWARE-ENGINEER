# Frugal btop TUI: Broken Dynamic Tab Completion, Missing Scrolling, Concurrent Command Race, and 10 FPS Disk Churn

**Date:** 2026-12-21
**Project:** FRUGAL
**Environment:** Development (`main`)
**Severity:** Medium
**Status:** Resolved

## Summary
During a live UI audit and PTY smoke test of Frugal's btop-inspired curses TUI (`cli/tui/app.py`, `cli/tui/widgets.py`), five usability and concurrency defects were found and fixed: Tab autocomplete ignored dynamic IDs shown in the popup, the incident ledger and detail modals could not scroll past the visible height, rapid `o`/`u`/slash invocations could run overlapping async threads stomping on shared `TuiContext` state, and `_draw_all()` re-read and parsed all JSON/JSONL state files from disk 10 times per second while idle.

## Symptoms
- Typing `/arsenal show http` or `/upgrades eval UP` showed matching IDs in the popup, but pressing `Tab` did nothing because `extra_ids` was not passed to `match_slash_autocomplete()`.
- Navigating down (`↓`/`j`) in the Incident Ledger past the pane height moved selection off-screen with no scroll offset.
- Opening an incident JSON or verdict modal taller than the terminal truncated content with no way to scroll.
- Pressing `o` or `u` twice spawned overlapping worker threads sharing `ctx.phase` and `busy_label`, allowing the first thread's cleanup to clear the second's active status.
- `_draw_all()` parsed `scope.json`, `probe_state.json`, `incidents.jsonl`, `arsenal/`, and `candidates/` at 10 Hz even while idle.

## Environment Details
- **Server/Host:** Local Linux dev host (`/home/shadowe/Projects/Frugal`)
- **Services Affected:** `cli/tui/` (`./frugal` interactive TUI)
- **Related Components:** `cli/tui/app.py`, `cli/tui/widgets.py`, `tests/test_btop_tui.py`
- **Time First Observed:** 2026-12-21 during UI readiness audit

## Investigation Steps

### 1. Initial Diagnosis
Ran live PTY tests against `./frugal --tui` and audited the event loop and rendering code in `cli/tui/app.py` and `cli/tui/widgets.py`.

### 2. Root Cause Analysis
- `app.py:284` passed `extra_ids` when drawing the popup, while `app.py:330` omitted `extra_ids` on `ch == 9` (Tab).
- `app.py:247-253` always rendered `incs[0..tbl_h-1]` ignoring `selected_inc >= tbl_h`.
- `widgets.py:174-193` rendered `lines[0..mh-3]` with no `scroll` parameter or keybindings in `app.py:310-313`.
- `app.py:134-149` spawned a daemon thread unconditionally with no in-flight guard.
- `app.py:181-185` performed 5 synchronous filesystem reads/globs inside the 100ms redraw loop.

### 3. Key Findings
- Extracting pure helpers (`apply_tab_completion`, `window_slice`, `modal_slice`) in `widgets.py` makes all three UI behaviors unit-testable without a TTY.
- Caching the filesystem snapshot for `0.5s` with explicit invalidation on command/probe completion eliminates idle disk churn while keeping state instant after mutations.

## Root Cause
Divergent popup vs. Tab completion call sites, missing scroll windowing in list/modal widgets, missing single-flight guard on async TUI commands, and uncached disk I/O inside the 10 FPS render loop.

## Prevention / Rule
**Guardrail:** Interactive TUI input handlers (Tab completion, list selection, modal scrolling) must delegate to pure functions in `cli/tui/widgets.py` shared by both rendering and key handling, and all filesystem reads inside the `curses` redraw loop must go through the TTL/dirty-flag snapshot cache (`_load_snapshot()`).

Sharing one completion/windowing helper between rendering and key events prevents popup-vs-Tab drift and makes scrolling/completion regressions catchable by headless unit tests.

## Solution

### Immediate Fix
Updated `cli/tui/widgets.py` and `cli/tui/app.py`:
- Added `apply_tab_completion()`, `window_slice()`, and `modal_slice()`; wired `_autocomplete_ids()` (including `UPGRADE_REQUEST-*`, arsenal IDs, `VERDICT-*`, and `INC-*`) to both the popup and Tab key.
- Added `↑`/`↓`/`j`/`k`/`PgUp`/`PgDn`/`Home`/`End` modal scrolling with live range indicator and incident-table scroll windowing with `[pos/total]` indicator.
- Guarded `_run_async_cmd()` with `self._cmd_running` under `self.lock`.
- Added 0.5s TTL + dirty-flag `_load_snapshot()` cache invalidated whenever a command or probe completes.
- Added regression unit tests in `tests/test_btop_tui.py` and verified in a live PTY (`rc=0`, 20/20 CLI/REPL/TUI tests passing).

### Long-term Fix
Keep all TUI state transforms pure in `widgets.py` and covered in `tests/test_btop_tui.py`.

## Prevention
- [x] Code changes required (`cli/tui/app.py`, `cli/tui/widgets.py`)
- [x] Unit + live PTY regression tests added (`tests/test_btop_tui.py`)

## Related Issues
- `Project_Memory/FRUGAL/MAIN.md`

## References
- `/home/shadowe/Projects/Frugal` (`cli/tui/app.py`, `cli/tui/widgets.py`, `tests/test_btop_tui.py`)

---

**Resolved By:** Antigravity
**Time to Resolution:** 15 minutes
