# 2026-12-20 — Second real DAP adapter (lldb-dap) tried, two new bugs found

## What changed
Tried a second real DAP adapter — `lldb-dap` (LLVM 21, for C/C++/Rust)
— specifically to check whether the debugpy sequencing fix from the
prior increment generalized, or was debugpy-specific. Installed
user-space (`apt-get download lldb-21 liblldb-21` + `dpkg-deb -x` into
`/tmp/lldb-local`), since this environment has no passwordless sudo and
a system package install wasn't available without it. Compiled a small
C program (`examples/debug_target.c`, `gcc -g -O0`) as the debuggee.

## What it found
The debugpy sequencing fix (deferred `launch` response, `initialized`
timing) held unchanged against lldb-dap — no regression there. Two
*new*, independent bugs surfaced instead, logged in full at
`Backend_and_API/iCode-2026-12-20-dap-bridge-second-adapter-lldb-dap.md`:
1. lldb-dap requires `pathFormat` in `initialize` (DAP marks it
   optional with a default; debugpy/the fake adapter don't enforce it).
2. lldb-dap reports the real OS thread id, not a normalized `1` the way
   debugpy happens to for a simple single-threaded script. The bridge
   had hardcoded `threadId: 1` in three places
   (`stack_trace`/`step_next`/`continue_to_exit`); against lldb-dap
   this silently returned an **empty** stack trace rather than an
   error — a more dangerous failure mode than the deadlocks debugpy
   produced, because nothing visibly signals the problem.

## What changed in the code
- `"pathFormat": "path"` added to the bridge's hardcoded `initialize`
  arguments.
- `DapSession` gained a `thread_id: i64` field, set from the `stopped`
  event's `body.threadId` on launch and refreshed after every
  `step_next`, read from instead of a hardcoded `1` in `stack_trace`,
  `step_next`, `continue_to_exit`.
- `src/bin/fake_dap_adapter.rs`'s `stopped` event now reports thread id
  `4242` (not `1`) and its `stackTrace` handler echoes back the thread
  id a request actually used, so the fake adapter exercises the fix
  automatically rather than only a manual real-adapter run.
- `tests/dap_guard.rs` gained
  `stack_trace_uses_the_real_stopped_thread_id_not_a_hardcoded_one`,
  written and confirmed to fail (expected `4242`, bridge sent `1`)
  before the fix.

## How it was verified
27 tests total pass (up from 18). End-to-end, against real `lldb-dap`:
`icode debug-demo` stopped at a real breakpoint in a compiled C
`add()` function, inspected a real 5-frame stack trace (`add → main →
__libc_start_call_main → __libc_start_main_impl → _start`) and real
local variables (`a=2`, `b=3`) via `scopes`+`variables`, stepped,
continued to exit, terminated cleanly.

## Pattern worth remembering
Two real adapters now agree on the sequencing fix from the first
increment, but the `pathFormat`/`threadId` bugs were each only caught
because a *second*, behaviorally different adapter was tried — a
bridge validated against only one real implementation can still hide
assumptions that implementation happens to satisfy by coincidence
(here: debugpy's thread id always being `1`). A third adapter could
still expose more of the same family of bug.

## Scope limit
The `lldb-dap`/`liblldb-21` install is a throwaway user-space
extraction outside the repo (`/tmp/lldb-local`), not a reproducible
CI/repo dependency — this, like the debugpy run before it, is a
manual, logged verification rather than a checked-in regression test
against the real binary.

## Related
- `Backend_and_API/iCode-2026-12-20-dap-bridge-second-adapter-lldb-dap.md`
  — the bug write-up this change-history entry summarizes.
- `2026-12-20-dap-real-adapter.md` — the first real-adapter increment
  (debugpy) this one builds on and re-verifies.
