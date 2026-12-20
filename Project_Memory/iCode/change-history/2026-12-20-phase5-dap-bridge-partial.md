# 2026-12-20 — Phase 5 (partial): DAP bridge built and verified

Added `src/dap.rs`: a DAP client over a child process's stdio using real
`Content-Length` framing (same wire format LSP uses), wrapped in a state
machine (`Initialized → Launched → Stopped ⇄ Running → Terminated`)
that rejects any request sent from a state the protocol doesn't allow.

Split the crate into a library (`src/lib.rs`, all modules moved to `pub
mod` there) plus a thin `icode` binary over it, specifically so
`tests/` could exercise the DAP session directly instead of only
through the CLI.

Added `src/bin/fake_dap_adapter.rs`, a DAP test double that speaks the
real wire protocol (framing, seq/request_seq, events) but doesn't
actually debug anything — canned `stopped`/`terminated` responses
stand in for a real adapter, because neither `lldb-dap` nor `debugpy`
is installed in this environment. `icode debug-demo` runs a full
session against it: launch → stopped → stack_trace → variables → step
→ continue → terminated.

Added `tests/dap_guard.rs`, a real integration test (not a
code-inspection claim) proving the guard actually rejects an
out-of-order call: stepping after the session reaches `Terminated`
returns a typed `state-machine violation` error.

**Bug found and fixed in the same session** — logged separately per
house rule at
`Backend_and_API/iCode-2026-12-20-dap-bridge-wait-for-event-deadlock.md`:
`wait_for_event` only read fresh messages, not events already stashed
by a prior `request()` call, which deadlocked the very first
`debug-demo` run (the adapter's `stopped` event was sent — and
stashed — during `configurationDone`'s own request, before the code
later asked to wait for it).

**Remaining Phase 5 work, stated plainly:** a real DAP adapter
(lldb-dap/debugpy) has not been swapped in and verified — only the
fake test double has been exercised. ACP/MCP speaking (so Claude Code
and other agent harnesses can attach to iCode's core) has not been
started at all.
