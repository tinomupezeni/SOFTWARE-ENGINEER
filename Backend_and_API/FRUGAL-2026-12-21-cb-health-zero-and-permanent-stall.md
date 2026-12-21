# Circuit Breaker Latency Trip Slammed `HEALTH` to `0%` & Permanently Stalled Autonomous Loop

**Date:** 2026-12-21
**Project:** FRUGAL
**Environment:** Development
**Severity:** Medium
**Status:** Resolved

## Summary
When a sequential multi-endpoint probe (such as `http_endpoint_enum`) experienced a single slow HTTP request above 3000ms, the circuit breaker tripped permanently (`OPEN` with no cooldown recovery) and the TUI slammed `HEALTH` to `0% • HALTED` even when real probe pass rate was 100% (`PASS: 17 / ERR: 0`).

## Symptoms
- Header bar reported `HEALTH: 0% ● HALTED` alongside `PASS: 17 / ERR: 0`.
- Autonomous probing loop (`p`) terminated permanently on a latency trip instead of pausing for a cooldown and attempting `HALF-OPEN` recovery.
- Single isolated request jitter during an 8-endpoint sequential sweep tripped the circuit breaker.

## Environment Details
- **Services Affected:** `orchestrator/probe_loop.py`, `cli/tui/textual_state.py`, `cli/tui/textual_app.py`
- **Time First Observed:** 2026-12-21

## Investigation Steps

### 1. Initial Diagnosis
Inspected `LiveTelemetryEngine.health_pct()` in `cli/tui/textual_state.py` and `evaluate_target_health()` / `run_probe_pass()` in `orchestrator/probe_loop.py`.

### 2. Root Cause Analysis
- `LiveTelemetryEngine.health_pct()` returned `0` unconditionally whenever `self.circuit_state == "OPEN"`, ignoring actual probe pass/error ratio and trip kind (`latency` vs `errors`/`unreachable`).
- `evaluate_target_health()` tripped on a single isolated `latency > 3000ms` event inside multi-request sweeps, and `probe_loop.py` had no `circuit_tripped_epoch` / `circuit_cooldown_s` state to transition `OPEN -> HALF-OPEN`.

### 3. Key Findings
- Execution health (real probe pass rate + sandbox runtime availability) is orthogonal to circuit breaker throttling state (`CLOSED` / `HALF-OPEN` / `OPEN`).
- Differentiating isolated jitter from sustained latency (`>= 2` consecutive slow requests `> 3000ms` or severe single stall `> 6000ms`) prevents false trips during sequential endpoint enumeration.

## Root Cause
Coupling `health_pct()` directly to `circuit_open == True` and lacking a cooldown-based `OPEN -> HALF-OPEN -> CLOSED` state machine in `orchestrator/probe_loop.py`.

## Prevention / Rule
**Guardrail:** `orchestrator/probe_loop.py::get_circuit_breaker_status()` enforces a timed `OPEN -> HALF-OPEN` recovery state machine with structured `circuit_trip_kind`, and `LiveTelemetryEngine.health_pct()` computes execution health from real probe pass ratio (capped modestly on latency trips rather than returning `0%`), locked by `test_engine_health_decoupled_from_latency_cb_trip_and_graph_persists` and `test_single_isolated_latency_jitter_does_not_trip_cb_and_cooldown_recovers`.

This permanently separates probe pass health from latency-based backpressure and ensures autonomous loops recover automatically once target latency normalizes.

## Solution

### Immediate Fix
- Updated `orchestrator/probe_loop.py` (`DEFAULT_CB_COOLDOWN_S=30`, `DEFAULT_MAX_LATENCY_STREAK=2`, `classify_trip_kind`, `get_circuit_breaker_status`, `HALF-OPEN` recovery trial in `run_probe_pass`).
- Decoupled `LiveTelemetryEngine.health_pct()` from CB state and updated header bar (`CB: OPEN (LATENCY · <N>s)` + `HEALTH: 85% ● PAUSED`).
- Updated `_start_auto_loop` in `cli/tui/textual_app.py` to sleep through cooldown and automatically retry in `HALF-OPEN`.
- Committed in Frugal `main` (`461d293`).

### Long-term Fix
Keep execution health metrics strictly derived from actual pass/error counts + runtime dependencies; never overload `0%` health as a boolean proxy for backpressure pause.

## Prevention
- [x] Unit test verifying 100% pass rate + latency CB trip yields `85%` health (`PAUSED`) and transitions to `HALF-OPEN` after cooldown
- [x] Unit test verifying isolated jitter does not trip CB while 2 consecutive slow requests trip and recover cleanly

## Related Issues
- `SOFTWARE-ENGINEER/reports/FRUGAL-2026-12-21-braille-graph-cb-recovery-and-global-packaging.md`

## References
- Commit: `/home/shadowe/Projects/Frugal` `main` `461d293`

---

**Resolved By:** Antigravity
**Time to Resolution:** ~15 minutes
