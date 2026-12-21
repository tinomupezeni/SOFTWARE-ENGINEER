# Circuit Breaker Stuck in Infinite 30s Cooldown Spam Loop

**Date:** 2026-12-21
**Project:** FRUGAL
**Environment:** Development
**Severity:** High
**Status:** Resolved

## Summary
When `orchestrator/probe_state.json` contained a tripped breaker without `circuit_tripped_epoch` (or when recovery re-ran a full multi-endpoint sweep), `get_circuit_breaker_status()` permanently returned `cooldown_remaining_s = 30`, causing the header to stay frozen at `CB: OPEN (LATENCY · 30s)` and the auto loop to spam `cooling down 30s before HALF-OPEN recovery probe` every ~31 seconds indefinitely.

## Symptoms
- Event stream repeated `[CIRCUIT BREAKER] CB OPEN (LATENCY) — cooling down 30s before HALF-OPEN recovery probe.` every ~31s forever.
- Header stayed frozen at `CB: OPEN (LATENCY · 30s)`, `retry in 30s`, `PROBES: 0`, `RATE: 0.0/5.0 RPS`.
- Pressing `o` refused with `Circuit breaker OPEN` instead of allowing an operator override.

## Environment Details
- **Services Affected:** `orchestrator/probe_loop.py`, `cli/tui/textual_state.py`, `cli/tui/textual_app.py`, `cli/tui/commands.py`
- **Time First Observed:** 2026-12-21 17:00 UTC+2

## Investigation Steps

### 1. Initial Diagnosis
Inspected `orchestrator/probe_state.json` and `orchestrator/probe_loop.py::get_circuit_breaker_status`.

### 2. Root Cause Analysis
```json
{
  "circuit_open": true,
  "circuit_reason": "Target latency spike detected (6943ms > 3000ms).",
  "circuit_tripped_at": "2026-12-21T07:45:36Z",
  "consecutive_failures": 1
}
```

### 3. Key Findings
- `probe_state.json` had `circuit_tripped_at` (ISO timestamp) but lacked `circuit_tripped_epoch` because it had been written prior to the cooldown fields being added.
- `get_circuit_breaker_status()` had a fallback `if tripped_ep is None: return {..., "cooldown_remaining_s": cooldown_s}` which returned `30` on every call forever instead of parsing `circuit_tripped_at`.
- `_start_auto_loop` slept `cd + 1` (31s) and re-logged `cooling down 30s` on every wakeup without deduplicating per `(opened_at, retry_count)` or stopping after max failed retries.
- `HALF-OPEN` recovery ran a full rotating arsenal item (e.g. `http_endpoint_enum`, 8 requests) rather than a lightweight single-request HTTP health probe, and had no exponential backoff or `PAUSED (MANUAL RESUME)` cap.

## Root Cause
Returning a constant non-decrementing `cooldown_remaining_s = 30` when `circuit_tripped_epoch` was absent, combined with no exponential backoff cap (`max_retries`) and no single-request `HALF-OPEN` health probe.

## Prevention / Rule
**Guardrail:** `get_circuit_breaker_status()` is strictly read-only, parses legacy ISO `circuit_tripped_at` via `calendar.timegm`, computes `math.ceil(max(0, cooldown_until - now))` without ever mutating `opened_at`, transitions `HALF-OPEN` through a lightweight single-request `run_health_probe()` with exponential backoff (`30s -> 60s -> 120s`) and hard stop at `max_retries=3` (`PAUSED (MANUAL RESUME)`). Locked by mocked-clock unit tests (`test_cb_state_machine_mocked_clock_backoff_and_never_resets_opened_at`) and live TUI countdown test (`test_textual_cb_live_countdown_ticks_down_and_cb_reset_works`).

Because `opened_at` / `cooldown_until` can never be overwritten on reads and missing epochs fall back to ISO parsing (or immediate `HALF-OPEN`), a frozen non-decrementing cooldown loop is impossible.

## Solution

### Immediate Fix
- Updated `orchestrator/probe_loop.py` with `circuit_opened_at`, `circuit_cooldown_until`, `circuit_retry_count`, `circuit_manual_resume`, `_parse_iso_epoch`, `run_health_probe`, `attempt_half_open_recovery`, exponential backoff (`30s -> 60s -> 120s`, cap at 3 retries -> `PAUSED (MANUAL RESUME)`), and `reset_breaker=True` support on `run_probe_pass`.
- Updated `cli/tui/textual_state.py` to anchor a monotonic countdown deadline once per `(opened_at, retry_count)` so the TUI ticks smoothly `30 -> 29 -> ... -> 0 -> HALF-OPEN`.
- Updated `cli/tui/textual_app.py` and `cli/tui/commands.py` to deduplicate cooldown logs in `_start_auto_loop`, stop cleanly on `PAUSED (MANUAL RESUME)`, add `/cb reset` & `/cb status`, and allow `o` (and `frugal probe once --reset-breaker`) to override/reset a tripped breaker.
- Committed and pushed in Frugal `main` (`63b1cac`).

### Long-term Fix
Keep circuit breaker transitions strictly state-machine-driven with persisted absolute `cooldown_until` deadlines and unit-tested mocked-clock coverage.

## Prevention
- [x] Mocked-clock unit test verifying `CLOSED -> OPEN -> wait -> HALF-OPEN -> CLOSED` and `HALF-OPEN -> OPEN` exponential backoff (`60s -> 120s -> PAUSED`) without ever resetting `opened_at`
- [x] Live TUI verification confirming countdown ticks `4 -> 3 -> 2 -> 1 -> 0 -> HALF-OPEN -> CLOSED` with a single `cooling down` log and real `1105ms` HTTP `HEAD` recovery probe

## Related Issues
- `SOFTWARE-ENGINEER/Backend_and_API/FRUGAL-2026-12-21-cb-health-zero-and-permanent-stall.md`

## References
- Commit: `/home/shadowe/Projects/Frugal` `main` `63b1cac`

---

**Resolved By:** Antigravity
**Time to Resolution:** ~15 minutes
