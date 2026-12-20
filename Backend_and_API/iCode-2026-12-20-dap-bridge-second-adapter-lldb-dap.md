# iCode-2026-12-20 — Second real DAP adapter (lldb-dap) exposes two more bugs: hardcoded threadId, and a required `pathFormat`

## Summary
After swapping debugpy in as iCode's first real DAP adapter (see
`iCode-2026-12-20-dap-bridge-real-adapter-sequencing.md`), a second,
non-Python adapter — `lldb-dap` (LLVM 21, for C/C++/Rust) — was
installed and tried specifically to check whether the debugpy findings
generalized. The sequencing fix from the first adapter held unchanged.
Two *new*, independent bugs surfaced instead, both the kind a second
real implementation reveals that a first one (and the fake adapter,
which was itself updated from the first adapter's lessons) cannot.

## Environment Details
- `lldb-dap` has no system package install available without root in
  this environment; installed user-space by downloading the `.deb`
  packages directly (`apt-get download lldb-21 liblldb-21`, no `sudo`
  required for download-only) and extracting them with `dpkg-deb -x`
  into `/tmp/lldb-local`, then running the binary directly with
  `LD_LIBRARY_PATH` pointed at the extracted `liblldb-21.so.1` (the one
  dependency not already present from other system LLVM packages).
- Target: a small two-function C program compiled with
  `gcc -g -O0` (`examples/debug_target.c` / `examples/debug_target`),
  analogous to the Python target used for debugpy.
- Driven via `icode debug-demo --adapter-cmd .../lldb-dap
  --launch-config examples/lldb_launch_config.json --breakpoint
  .../debug_target.c:4`.

## Investigation Steps

### Initial Diagnosis
Before touching the Rust bridge, manually probed `lldb-dap`'s raw DAP
protocol with a small Python driver (the same technique used for the
debugpy probe), sending `initialize` → `launch` → `setBreakpoints` →
`configurationDone` → `stackTrace` → `continue` directly, to see its
real message sequence before assuming anything from debugpy carried
over.

### Root Cause Analysis
Two bugs, found in this order:

1. **`initialize` requires `pathFormat` explicitly.** The probe (and
   then the real bridge) failed immediately with a DAP-level error:
   `"invalid arguments for request 'initialize': missing value at
   arguments.pathFormat"`. The DAP spec marks `pathFormat` optional
   (defaulting to `"path"`), and neither debugpy nor the fake adapter
   enforce it — but lldb-dap does. iCode's bridge's hardcoded
   `initialize` arguments never sent it.
2. **lldb-dap reports the real OS thread id, not a normalized `1`.**
   The manual probe's `stackTrace` request (sent with a hardcoded
   `threadId: 1`, copying debugpy's apparent behavior) returned
   `"stackFrames": []` — empty, not an error, which is the more
   dangerous failure mode: a silently wrong/empty result rather than a
   loud one. Inspecting the probe's `stopped` event showed
   `"threadId": 1446947` — the actual process id lldb-dap uses as the
   thread id, confirmed by checking the OS process tree
   (`ps`/`$systemProcessId` in the `process` event matched). debugpy
   happens to always report thread id `1` for a simple single-threaded
   script; iCode's bridge had silently generalized that coincidence
   into a hardcoded constant in three places
   (`stack_trace`/`step_next`/`continue_to_exit`).

### Key Findings
A DAP client must never hardcode a value one adapter happens to use
as if it were protocol-guaranteed. Two of DAP's genuinely
optional-by-spec fields (`pathFormat`) and genuinely
adapter/target-dependent values (`threadId`) were each treated as
constants by this bridge, and each was invisible until a *second*,
behaviorally different real implementation was tried. The fake
adapter, built and even already revised once from the first real
adapter's lessons, still could not have caught either: it neither
validates `pathFormat` nor assigns a realistic (non-1) thread id,
because nothing in building it from spec-reading and one real example
demanded that.

## Root Cause
`DapSession::launch_with_config`'s hardcoded `initialize` arguments
omitted an optional-by-spec field one real adapter requires in
practice; `DapSession`'s `stack_trace`/`step_next`/`continue_to_exit`
hardcoded `threadId: 1` instead of reading the actual thread id a real
adapter reports in its `stopped` event body.

## Prevention / Rule
**Never hardcode a DAP value that the spec marks optional-with-default
or that varies by adapter/target — read it from the adapter's own
response or event instead, even when every adapter tried so far
happens to agree on one value.** Concretely: a field the spec calls
"default X if omitted" should still be sent explicitly if any
implementation has been observed requiring it (as `pathFormat` now
is); a runtime identifier like `threadId` must always come from the
most recent relevant event (`stopped`), never be assumed constant.
This generalizes the earlier two DAP rules found with debugpy (never
assume request/response order; never assume event timing from spec
prose) to cover **argument/value content**, not just protocol timing —
the same family of bug (trusting one implementation's behavior as if
it were the spec), a third time, in a new dimension.

## Solution

### Immediate Fix
- Added `"pathFormat": "path"` to the bridge's hardcoded `initialize`
  arguments.
- Added a `thread_id: i64` field to `DapSession`, set from the
  `stopped` event's `body.threadId` both on initial launch and after
  every subsequent `step_next` (a step can, in principle, report a
  different thread stopping), and read from it instead of a literal
  `1` in `stack_trace`, `step_next`, and `continue_to_exit`.
- Updated `src/bin/fake_dap_adapter.rs`'s `stopped` event to report
  thread id `4242` (deliberately not `1`) and echo the thread id a
  `stackTrace` request actually used, specifically so the automated
  test suite — not just a manual real-adapter run — now catches a
  regression to a hardcoded thread id.
- `tests/dap_guard.rs` gained
  `stack_trace_uses_the_real_stopped_thread_id_not_a_hardcoded_one`,
  written and confirmed to fail (asserting `4242`, got `1`) before the
  fix, confirmed to pass after.

### Long-term Fix
Not pursued: the bridge still hardcodes several other DAP argument
defaults (e.g. always requesting thread id for `next`/`continue`
rather than supporting multi-thread target selection, no
`supportsRunInTerminalRequest`/`supportsStartDebuggingRequest`
negotiation). A third, more exotic adapter would likely surface more
of the same pattern; this fix only closes what lldb-dap specifically
exposed.

## Prevention checklist
- [x] Fixed: `pathFormat` sent explicitly.
- [x] Fixed: real thread id tracked and used instead of hardcoded `1`.
- [x] Fake adapter updated to exercise the fix automatically (thread id
      4242, not 1), not just rely on the manual real-adapter run.
- [x] Verified end-to-end against real lldb-dap: real breakpoint hit in
      a compiled C function, real multi-frame stack trace (`add` →
      `main` → libc internals → `_start`), real locals (`a=2, b=3`),
      step, continue, terminate — all via the fixed bridge.
- [ ] Not done: no third adapter tried yet to see if more hardcoded
      assumptions remain; `lldb-dap`'s own install here is a throwaway
      user-space extraction (`/tmp/lldb-local`), not a reproducible
      CI/repo dependency, so this remains a manual, logged verification
      rather than a checked-in regression test against the real binary.

## Related Issues
- `iCode-2026-12-20-dap-bridge-wait-for-event-deadlock.md` — the first
  DAP bug (fake-adapter-only, stash-before-blocking for events).
- `iCode-2026-12-20-dap-bridge-real-adapter-sequencing.md` — the first
  real-adapter bugs (debugpy: deferred `launch` response,
  `initialized`-after-`launch` ordering). This entry's sequencing
  findings were re-verified as still correct against lldb-dap (no
  regression), and are a different bug family from the two found here.

## References
- `Project_Memory/iCode/change-history/2026-12-20-dap-second-adapter.md`
- `src/dap.rs`, `src/bin/fake_dap_adapter.rs`, `tests/dap_guard.rs`

## Resolved By / Time to Resolution
Resolved same session it was found, via direct interactive debugging
(a raw Python DAP probe, then the real Rust bridge) against the real
lldb-dap adapter, not inferred from spec reading alone.
