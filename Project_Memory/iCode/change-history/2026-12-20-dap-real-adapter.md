# 2026-12-20 — DAP bridge verified against a real adapter (debugpy)

## What changed
Swapped a real DAP adapter into `src/dap.rs`'s bridge, which had only
ever been exercised against `src/bin/fake_dap_adapter.rs`. Installed
`debugpy` (Microsoft's Python debug adapter) into a throwaway venv
(system Python had no `pip`) and drove a full session through
`icode debug-demo`.

## What it found
Two independent deadlocks, both invisible against the fake adapter
because the fake adapter was built from the same wrong sequencing
assumptions it was meant to test against — logged in full as
`Backend_and_API/iCode-2026-12-20-dap-bridge-real-adapter-sequencing.md`:
1. debugpy defers its `launch` response until after `configurationDone`.
2. debugpy emits `initialized` only after receiving `launch`, not right
   after `initialize`.

## What changed in the code
- `Transport::send`/`await_response` added, generalizing the existing
  stash-before-blocking pattern (previously only used for
  `wait_for_event`) to cover out-of-order *responses* too.
- `DapSession::launch_with_config(cmd, args, launch_args, breakpoints)`
  — the new generic entry point: `launch_args` sent verbatim (adapter-
  specific keys), `breakpoints` sent via `setBreakpoints` before
  `configurationDone` (required — a real adapter runs to completion
  and never stops without one). `launch` (the old 3-arg form) is now a
  thin wrapper calling this with no breakpoints.
- `DapSession::scopes(frame_id)` — a real adapter rejects a guessed
  `variablesReference`; it must come from `scopes` first.
- `src/bin/fake_dap_adapter.rs` updated to emit `initialized` after
  `launch` (not after `initialize`) and to handle `setBreakpoints`/
  `scopes`, so the fake adapter now matches the real, verified
  sequencing rather than the old wrong assumption.
- `tests/dap_real_adapter_compat.rs` — written before
  `launch_with_config`/`scopes` existed, confirmed to fail to compile,
  then implemented. Exercises the new API against the fake adapter
  only (CI-safe); the real-debugpy run itself is documented as a
  manual verification, not an automated regression test, since debugpy
  isn't a repo/CI dependency.

## How it was verified
`icode debug-demo` against real debugpy 1.8.23 and a real two-function
Python script (`examples/debug_target.py`): stopped at a real
breakpoint inside `add()`, inspected real stack frames (`add → main →
<module> → runpy internals`) and real local variables (`a=2`, `b=3`)
via `scopes`+`variables`, stepped, continued to exit, terminated
cleanly. Full automated suite: 18 tests passing (up from 15).

## Scope limit, stated plainly
Only debugpy has been tried. `lldb-dap` (or any non-Python adapter) is
still unverified — the `initialized`-after-`launch` finding is
confirmed for debugpy specifically, not proven as a universal DAP
requirement.

## Related
- `Backend_and_API/iCode-2026-12-20-dap-bridge-real-adapter-sequencing.md`
  — the bug write-up this change-history entry summarizes.
- `2026-12-20-phase5-dap-bridge-partial.md` — the original fake-adapter-
  only increment this one supersedes.
