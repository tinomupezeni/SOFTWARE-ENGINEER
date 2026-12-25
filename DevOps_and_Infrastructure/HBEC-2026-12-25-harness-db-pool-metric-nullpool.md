# The harness database pool metric fails on every reading

**Date:** 2026-12-25
**Project:** HBEC
**Environment:** Production (`hbca-vps`), green
**Severity:** Low
**Status:** Investigating (not fixed)

## Summary
The harness reads pool sizes from a database engine that has no pool, so the metric never has a value and a traceback is logged each time.

## Symptoms
- `db_pool_gauge_failed`: `'NullPool' object has no attribute 'size'`, 32 times in the first minutes after the deploy

## Environment Details
- **Server/Host:** `hbca-vps`
- **Services Affected:** monitoring and logs only
- **Related Components:** `AGENTIC_HARNESS/app/main.py`, `_poll_db_pool_gauges`
- **Time First Observed:** 2026-12-25

## Investigation Steps

### 1. Initial Diagnosis
Counted errors in every container after the deploy.

### 2. Root Cause Analysis
Read the traceback and the history of the log line.

### 3. Key Findings
- `39f75bf16` started logging this failure. Blue runs older code and logs nothing.

## Root Cause
The code assumes a pooled engine; this one uses `NullPool`.

## Prevention / Rule
**Guardrail:** a test that runs the gauge poll against the engine the production settings create.

The failure depends on the engine type, which no test covers.

## Solution

### Immediate Fix
None needed: learners are not affected.

### Long-term Fix
Do not start the poll when the engine has no pool.

## Related Issues
- None

## References
- Logs of `hbec-harness-green`
