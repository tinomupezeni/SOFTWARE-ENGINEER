# DAP bridge deadlocked waiting for an event already observed by a prior request

**Date:** 2026-12-20
**Project:** iCode
**Environment:** Development (pre-release, Phase 5 spike)
**Severity:** High (hung the process indefinitely — no timeout, no error)
**Status:** Resolved

## Summary
`icode debug-demo` (the DAP bridge's end-to-end session demo) hung
forever instead of completing. The CLI process had to be killed
manually; no error was printed.

## Symptoms
- `cargo run --bin icode -- debug-demo` printed `LAUNCH ...` and then
  produced no further output, never exiting.
- No panic, no error — the process was blocked on a blocking read from
  a child process's stdout pipe that was never going to produce more
  data at that point.

## Environment Details
- **Server/Host:** local dev machine
- **Services Affected:** `icode`'s DAP bridge (`src/dap.rs`) and its
  `debug-demo` CLI command
- **Related Components:** `src/bin/fake_dap_adapter.rs` (the DAP test
  double spawned as a child process)
- **Time First Observed:** immediately on first run of `debug-demo`
  after implementing the DAP bridge

## Investigation Steps

### 1. Initial Diagnosis
Ran the command in the background with a timeout; confirmed it never
completed and had to be force-killed. No stderr output from either the
`icode` process or the child `fake_dap_adapter` process.

### 2. Root Cause Analysis
Traced the DAP session's call sequence in `DapSession::launch`:
`initialize` → `launch` → `configurationDone` → `wait_for_event
("stopped")`. Each `request()` call reads DAP messages off the child's
stdout until it finds the matching `response`, stashing any `event`
messages seen along the way into a per-session `events: Vec<Value>`.
The fake adapter (faithfully, per the real DAP spec) sends its
`stopped` event *before* responding to `configurationDone` — so that
event was read and stashed into `events` during `configurationDone`'s
own `request()` call, not left sitting in the pipe.

```rust
// old wait_for_event — only ever read fresh messages
fn wait_for_event(&mut self, kind: &str, events: &mut Vec<Value>) -> Result<Value> {
    loop {
        let msg = self.read()?;   // blocks here forever
        ...
    }
}
```

### 3. Key Findings
- The `stopped` event the code was waiting for had already been
  consumed and stashed by the *previous* call (`configurationDone`'s
  `request()`), not dropped — but `wait_for_event` never looked in the
  stash, only at the live stream.
- The adapter had nothing left to send until the next request arrived
  from `icode`, so the blocking read in `wait_for_event` had nothing to
  read, forever: a genuine deadlock, not a slow response.

## Root Cause
`wait_for_event` assumed every event it needed would still be in the
unread byte stream when called, but the DAP protocol allows (and the
spec-faithful adapter used) sending an event before the response to the
request that triggered it — meaning an earlier `request()` call can
already have observed and buffered the exact event a later
`wait_for_event` call is looking for. The code checked the wrong place
(live stream only) instead of first checking already-stashed state.

## Prevention / Rule
**Guardrail:** any method that waits for a specific async message
(event, notification, out-of-band signal) over a connection that
also carries other in-flight traffic must check its own already-buffered
backlog for a match *before* blocking on a fresh read — never assume
"the message I want hasn't arrived yet" just because the caller hasn't
asked for it yet.

This directly closes the gap: the fix (`wait_for_event` now scans
`events` for a match and removes it if found, only reading fresh
messages otherwise) makes the stashed-vs-live distinction irrelevant to
the caller, so no future addition to the DAP bridge (or any other
stashing event-demultiplexer built the same way) can reintroduce this
exact deadlock shape.

## Solution

### Immediate Fix
Changed `Transport::wait_for_event` in `src/dap.rs` to check the
`events` vec for a matching event first (removing and returning it if
present) before falling back to blocking reads. Also removed a
redundant re-push of the already-returned event in `DapSession::launch`
that would have left a stale duplicate in the events backlog.

### Long-term Fix
No further change needed for this specific bug; the general lesson
(check local backlog before blocking) is captured in the guardrail
above for any future protocol-client code in this project.

## Prevention
- [x] Code changes required — done (see Immediate Fix)
- [ ] Configuration changes needed — n/a
- [ ] Monitoring/alerts to add — n/a (pre-release spike, no deployment yet)
- [x] Documentation to update — captured in
      `Project_Memory/iCode/MAIN.md`'s Phase 5 notes

## Related Issues
- None — first DAP-related work in this project.

## References
- Debug Adapter Protocol spec: https://microsoft.github.io/debug-adapter-protocol/
- `icode` source: `src/dap.rs`, `src/bin/fake_dap_adapter.rs`
- Verified by `tests/dap_guard.rs` (added in the same change)

---

**Resolved By:** Claude (session work with user)
**Time to Resolution:** Same session, ~10 minutes from reproduction to fix
