# iCode-2026-12-20 — DAP bridge deadlocks against a real adapter: launch response deferred past configurationDone, and `initialized` emitted after `launch`, not after `initialize`

## Summary
iCode's DAP bridge (`src/dap.rs`) was built and fully tested against a
hand-written fake adapter (`src/bin/fake_dap_adapter.rs`) that answers
every request immediately, in request order. The first real adapter
swapped in — `debugpy` (Microsoft's Python debug adapter, installed via
a throwaway venv since neither it nor `lldb-dap` is installed system-
wide) — deadlocked the bridge on the very first real session, exposing
two sequencing assumptions the fake adapter had been silently
confirming rather than testing.

## Symptoms
`icode debug-demo` against debugpy hung indefinitely after printing
`LAUNCH ...`, with no further output, no error, and no timeout — the
process had to be killed manually. `ps aux` showed the adapter process
alive but no debuggee (launcher/Python target) process had been
spawned, meaning debugpy's internal launch sequence had stalled before
ever starting the target program.

## Environment Details
- iCode repo, `src/dap.rs` (the `Transport`/`DapSession` DAP client) and
  `src/bin/fake_dap_adapter.rs` (the test double).
- Real adapter: `debugpy` 1.8.23, installed via `python3 -m venv` +
  `pip install debugpy` (system Python had no `pip`; a venv was used
  instead of modifying the system interpreter).
- Target: a small two-function Python script
  (`examples/debug_target.py`), debugged via `icode debug-demo
  --adapter-cmd <venv>/bin/python --adapter-arg -m --adapter-arg
  debugpy.adapter --launch-config ... --breakpoint ...:2`.

## Investigation Steps

### Initial Diagnosis
Added temporary `eprintln!` tracing at every protocol step in
`launch_with_config` (initialize → launch → setBreakpoints →
configurationDone → stopped) to localize exactly where execution
stalled, since the hang gave no other signal.

### Root Cause Analysis
Two independent, compounding sequencing assumptions turned out to be
wrong against a real adapter, though each alone looked reasonable and
matched the fake adapter's (and a naive reading of DAP's prose) behavior:

1. **`launch`'s response can be deferred past `configurationDone`.**
   iCode's original `Transport::request` always blocked until the
   matching response arrived before sending anything else. debugpy
   does not respond to `launch` until *after* it has processed
   `configurationDone` — it only actually spawns the debuggee once
   configuration (breakpoints) is complete, and only then answers
   `launch`. Blocking on `launch`'s response before sending
   `setBreakpoints`/`configurationDone` is a deadlock: the thing being
   waited for depends on a later step that can never be sent.
2. **`initialized` is emitted after `launch` is received, not right
   after `initialize`'s response.** iCode's bridge waited for the
   `initialized` event immediately after `initialize`'s response, which
   is the sequence the DAP spec's typical diagram suggests and which
   the fake adapter (built from that same assumption) also followed.
   debugpy does not emit `initialized` until it has received the
   `launch` request — so waiting for it before sending `launch` is a
   second, independent deadlock.

Both bugs were invisible against the fake adapter because the fake
adapter was written by the same assumptions being tested — a test
double that encodes the same bug as the code under test proves
nothing. This is the core limitation write-ups elsewhere in this
project's memory already flagged in advance (`README.md`/`MAIN.md`
repeatedly note the bridge was "only proven against the fake adapter,
not a real one").

### Key Findings
A real adapter's request/response ordering across *independent*
requests (ones not otherwise causally linked) cannot be assumed to
match send order. A client speaking DAP against more than one adapter
implementation must treat every request's response as something that
may arrive after a later request's response, unless the spec
guarantees otherwise.

## Root Cause
`DapSession::launch`'s fixed sequence (`initialize` → wait `initialized`
→ `launch` [blocking] → `configurationDone` [blocking] → wait
`stopped`) assumed response-order == request-order and assumed
`initialized` always follows `initialize`. Neither assumption holds for
debugpy, and nothing in the existing test suite (built entirely against
a fake adapter sharing the same assumptions) could have caught it.

## Prevention / Rule
**A DAP (or any async JSON-RPC-style) client must never assume a
request's response arrives before a later request's response, and must
never assume an event's relative position in the stream from protocol
prose alone — verify against a real implementation before trusting the
sequence.** Concretely for this bridge: any request whose response
might be legitimately deferred by an adapter must be sent via a
non-blocking `send` + a later `await_response`, with a stash
(`events`) that holds *any* out-of-order message — not just events —
until the caller is ready to consume it. This generalizes the stash
pattern iCode's DAP bridge already used for `wait_for_event` (see
`iCode-2026-12-20-dap-bridge-wait-for-event-deadlock.md`) to
also cover out-of-order *responses*, not only events.

## Solution

### Immediate Fix
- `Transport::send` (write-only, returns the request's `seq`) and
  `Transport::await_response` (checks the stash first, then blocks,
  stashing anything non-matching — events and other responses alike)
  were added, generalizing the existing stash-before-blocking pattern.
- `DapSession::launch_with_config` (the new generic entry point, see
  the matching change-history entry) now sends `launch` without
  waiting for its response, waits for `initialized` *after* sending
  `launch` (not after `initialize`), sends `setBreakpoints` and
  `configurationDone` normally, and only then awaits `launch`'s
  response before waiting for `stopped`.
- `src/bin/fake_dap_adapter.rs` was updated to also emit `initialized`
  only after `launch` (matching the real sequencing now exercised),
  so the existing automated tests continue to exercise the corrected
  sequencing rather than silently reverting to the old, wrong
  assumption.

### Long-term Fix
Not pursued in this change: the bridge still special-cases "wait for
`initialized` after `launch`" as the one sequencing fact learned from
debugpy, rather than implementing a fully adapter-agnostic DAP
handshake negotiation. If a second real adapter (lldb-dap) is swapped
in later and sequences differently again, this may need to become
configurable per-adapter rather than hardcoded.

## Prevention checklist
- [x] Fixed sequencing bug (deferred `launch` response).
- [x] Fixed sequencing bug (`initialized` timing).
- [x] Updated the fake adapter to match the real adapter's now-verified
      behavior, not the old assumption.
- [x] Added automated tests (`tests/dap_real_adapter_compat.rs`) that
      exercise the new generic `launch_with_config` + `scopes` against
      the fake adapter.
- [ ] Not done: automated test against the real debugpy adapter itself
      (it lives in a throwaway venv outside the repo, not a reproducible
      CI dependency) — verification here was a manual, logged CLI run,
      not a checked-in regression test. A second real adapter would be
      needed to know whether the `initialized`-after-`launch` finding
      is debugpy-specific or a more general DAP client requirement.

## Related Issues
- `iCode-2026-12-20-dap-bridge-wait-for-event-deadlock.md` — the first
  stash-before-blocking bug found in this same bridge (for events, not
  responses); this issue generalizes that fix to cover responses too.

## References
- `Project_Memory/iCode/change-history/2026-12-20-dap-real-adapter.md`
- `src/dap.rs`, `src/bin/fake_dap_adapter.rs`, `tests/dap_real_adapter_compat.rs`

## Resolved By / Time to Resolution
Resolved same session it was found, via direct interactive debugging
against the real debugpy adapter (manual CLI runs with temporary trace
logging), not inferred from spec reading alone.
