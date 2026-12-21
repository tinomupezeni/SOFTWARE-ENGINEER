# FRUGAL — Decluttered Findings-First Interactive TUI as Default Entry Point

- **Date:** 2026-12-21
- **Project:** FRUGAL (`/home/shadowe/Projects/Frugal`)
- **Type:** Engineering Initiative Report

## 1. Context / Trigger
After pivoting Frugal to soft-404 true-positive verification and `scan -> verify -> report`, printing a static quickstart menu on bare `frugal` forced operators to memorize and re-type CLI subcommands. The goal was to restore `frugal` (no arguments) as a clean, transparent, findings-first interactive TUI while keeping headless `frugal scan`, `frugal verify`, `frugal report`, `frugal doctor`, and `frugal igm` intact for CI/scripting.

## 2. Scope
- `cli/main.py`: restore zero-arg `frugal` -> `run_tui()` directly (preserving non-TTY REPL fallback and all headless subcommands).
- `cli/tui/textual_app.py`, `cli/tui/textual_app.tcss`, `cli/tui/textual_state.py`: decluttered findings-first transparent layout with in-app `s` (verified scan), `v` (single/all verify), `f` (false-positive toggle), `r` (report preview/copy), `p` (auto loop), `a` (opt-in local AI interpreter), `c` (copy), `/target`, `/igm`, `e`, and `q`.
- `tests/test_textual_tui.py`: unit & Textual Pilot verification for the redesigned UI.

## 3. Method
1. Restored zero-arg `frugal` to call `run_tui()` directly.
2. Redesigned the TUI into a 4-element transparent layout:
   - Compact 1-line header: Target URL, `HEALTH`, `CB`, live mode (`IDLE`/`SCANNING`/`VERIFYING`/`AUTO`), clock.
   - Left 62% (`#pane-incidents`): Verified Findings table showing CONFIRMED deduplicated rows (`INC-id · rule · N paths [STATUS]`), muted footer (`N soft-404 false positive(s) suppressed — press 'f' to view`), and `Enter` -> `DetailModal` with redacted evidence, root cause, remediation spec, `[v] Verify now`, and `[c] Copy`.
   - Right 38% (`#pane-status`): Claude-style animated status widget, session-only checks (hiding idle/pending boilerplate), and live `security_report.md` path + mtime. Zero IGM/upgrade clutter unless `/igm` is explicitly invoked.
   - Bottom compact 6-line activity log (`#pane-events`) + `frugal >` command bar with inline Tab completion.
3. Wired background workers for `s`/`/scan`, `v`/`/verify`, `f`, `r`/`/report`, `p`/`/auto`, `a`/`/ai`, `/target <url>`, `/igm`, and `c`/`C`/`y`.

## 4. Decisions & Findings
- **Context-aware `r` key:** When the opt-in AI panel is open and focused, `r` refreshes the AI interpretation; otherwise `r` refreshes, copies, and previews `security_report.md`.
- **IGM isolation:** Even when `candidates/UPGRADE_REQUEST-*.json` files exist on disk, zero upgrade chatter appears in the default TUI; `/igm` opens a dedicated modal (and `/igm eval` triggers evaluation on demand).

## 5. Changes Made
- Modified: `cli/main.py`, `cli/tui/textual_app.py`, `cli/tui/textual_app.tcss`, `cli/tui/textual_state.py`, `tests/test_textual_tui.py`

## 6. Verification
- **Unit & Pilot tests:** `30 passed in 17.85s` (`test_textual_tui.py`, `test_ai_interpreter.py`, `test_cli_workflow_and_verifier.py`, `test_cli.py`, `test_repl_session.py`).
- **Live TUI check against `https://hbca.tech`:**
  1. Zero-arg `frugal` dispatches directly to `run_tui()`.
  2. Startup shows clean header & zero `UPGRADE_REQUEST-*` clutter.
  3. Pressing `s` runs soft-404 verified scan -> displays 2 CONFIRMED findings (`missing_csp`, `missing_hsts`) + `4 soft-404 false positive(s) suppressed — press 'f' to view`.
  4. Pressing `f` toggles the 4 suppressed soft-404 rows (`4 -> 8` rows) and hides them again.
  5. Pressing `v` live-verifies `INC-73dae60dc017` (`missing_csp -> STILL OPEN`) and updates ledger + `security_report.md`.
  6. `/igm` opens the IGM modal strictly on demand.

## 7. Follow-ups
- None.
