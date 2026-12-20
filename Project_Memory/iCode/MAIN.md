# iCode — Memory Index

**Last updated:** 2026-12-20 (Phase 6 started: Tauri DAP debug-session viewer)
**Project repo:** /home/shadowe/Projects/iCode (git repo, Rust/cargo project `icode`)
**One-line what-it-is:** An IDE built natively for coding agents (not humans first), replacing contract-less diffs/LSP/git with a contract-driven, proof-obligation-checked core, inspired by Anthropic's Rattle (anthropics/rattle) methodology.

Read this file first, every session, before touching the codebase. It
should be enough to understand what the project is and why it's built the
way it is without reading source. If something here is stale or wrong,
fix it in the same session you notice — don't leave it for later.

## What this project is
iCode is a from-scratch IDE whose primary user is an autonomous coding
agent, with a human reviewer as a first-class but secondary consumer. It
starts from a detailed research survey (`researcg.md` in the project root)
of seven structural bottlenecks that make today's IDEs (VS Code forks,
JetBrains, terminal harnesses) hostile to agents: human-shaped edit/search
interfaces, stateful single-user LSP, GUI-only debuggers, single-workspace
concurrency assumptions, Git's blocking/destructive model, extension APIs
with no real sandboxing, and flat diff-based review. iCode's differentiator
is applying Rattle's contract-driven verification methodology (formal
IR + requires/ensures contracts + a backend that must prove semantics
preserved before trusting output) to agent *edits* rather than to compiled
code — see [[contract-driven-architecture]].

## Current state
**Phase 0 (edit-IR + contract engine) scaffolded and working.** Cargo
binary crate `icode` with:
- `src/ir.rs` — `EditOp` enum (`replace_node`, `write_file`,
  `rename_symbol`).
- `src/contract.rs` — `Contract` trait + `syntax_valid` (new content must
  parse as valid Rust) and `signature_unchanged` (no fn signature present
  before an edit may disappear after it) contracts.
- `src/engine.rs` — `check` (dry run) and `apply` (writes to disk only if
  every contract discharges; a rejected op leaves the file untouched,
  verified by hash comparison).
- `src/main.rs` — `icode check <op.json>` / `icode apply <op.json>` CLI.
- `examples/` — a working demo: `op_ok.json` (benign body edit, commits)
  and `op_signature_break.json` (arity-breaking edit, rejected) against
  `examples/target.rs`.

Phase 0's exit criterion ("catch a signature-breaking edit a flat diff
tool would miss or silently apply") is met and demonstrated in README.md.
Rust/stack choice from `decisions/rust-core-language-choice.md` held up
fine for this phase — no blockers hit yet.

**Not yet done, still Phase 0 gaps:** `imports_resolve`-style contract
was scoped out as too complex for the spike (see TODO note in
`decisions/contract-driven-architecture.md` history); contracts are
Rust-only (no other language support); no `RenameSymbol`/`WriteFile`
contract coverage beyond syntax_valid; no test suite yet, only the manual
`examples/` demo.

**Phase 1 (tiered code intelligence) scaffolded and working.**
`src/index.rs`:
- tree-sitter-based structural indexer (`fn`/`struct`/`enum`/`trait`/
  `impl` symbols, Rust only) — the stateless, fast tier.
- `Index`, persisted to `.icode/index.json` (gitignored — local/per-
  workspace state, not checked in).
- **Freshness contract**: `Index::query` returns `Fresh`, `NotIndexed`,
  or `Stale { indexed_at, mutated_at }` by comparing the file's current
  mtime against the mtime recorded at index time. A query against a
  file mutated since it was indexed is an explicit typed refusal, never
  silently-stale data.
- CLI: `icode reindex <file>`, `icode symbols <file>`.
- Verified via manual demo (see iCode `README.md` Phase 1 section):
  not-indexed → reindex → fresh → external mutation → stale refusal →
  reindex → fresh again.

**Deliberately deferred from Phase 1:** the warm-started LSP sidecar
tier (rust-analyzer) for cross-file references and type-aware queries —
the tree-sitter tier only covers per-file structural symbols. This was a
scope cut to keep Phase 1 bounded, not an oversight; the freshness
mechanism is expected to extend unchanged once an LSP tier is added, but
that's unverified until it's built.

**Phase 2 (capability-scoped isolation) scaffolded and working.**
`src/manifest.rs`:
- `CapabilityManifest { task_id, paths, ports, env_vars, migrations }` —
  loaded from JSON, one per task.
- `conflicts(a, b)` — pre-flight check between two tasks' manifests
  across all four dimensions (shared port, shared env var, shared
  migration id, overlapping/equal path prefix). This is the mechanism
  that catches the researcg.md "two agents both create `0014_*.sql`"
  collision — detected before either sandbox even starts, not after a
  silent `git merge` success.
- `engine::apply_scoped(op, manifest)` — rejects an op whose target file
  falls outside the manifest's `paths`, *before* any edit contract
  (Phase 0) is evaluated. CLI: `icode apply --manifest <m.json> <op.json>`.
- CLI: `icode manifest-check <a.json> <b.json>`.
- Verified via `examples/manifest_task_{a,b,c}.json`: task-a/task-b share
  path+port+env+migration → 4 reported conflicts; task-a/task-c
  (disjoint scopes) → no conflicts; task-a writing outside its scoped
  path → rejected pre-contract; task-c writing the same file (in its
  scope) → committed normally.

**Deliberately deferred from Phase 2** (contract layer only, not OS
enforcement — a cooperative-caller trust model, same as Phase 0/1):
actual process-level sandboxing (Landlock/seccomp), automated
git-worktree-per-task provisioning, microVMs. A task's manifest is
currently a *declared* claim checked by `icode`, not something the OS
prevents a misbehaving/compromised task from violating directly. This
matches the trust-boundary note in
`decisions/contract-driven-architecture.md` — the enforcement gap is
tracked here, not silently assumed away.

**Phase 3 (operation-logged branches + contract-checked merge)
scaffolded and working.** `src/vcs.rs`:
- Append-only branch operation logs at `.icode/branches/<name>.json`
  (gitignored — local state): `branch-append`, `branch-log`,
  `branch-undo` (non-destructive — pops and prints the removed op,
  doesn't rewrite the rest of the log).
- `merge(branch_a, branch_b)` — **reports a verdict, never writes to
  disk.** Groups both branches' ops by target file. A file touched by
  only one branch is reported `disjoint` (explicitly unverified across
  branches, not silently declared safe the way git's merge exit code
  implies). A file touched by both: branch A's ops are replayed in
  memory onto the file's current content, branch B's ops are replayed
  onto that result, and the Phase 0 contracts
  (`syntax_valid`/`signature_unchanged`) are re-checked against the
  combined text.
- Verified three outcomes: a true textual conflict (branch B's
  `old_text` already consumed by branch A's edit → `conflict`); a clean
  same-file merge where both branches touch different regions and the
  combined result still passes both contracts → `merged`; and a
  disjoint-file pair → `disjoint` on both files.

**Scope stated plainly (not a gap found later, declared in README up
front):** this is same-file sequential-replay + contract-recheck only —
**not** full cross-file non-interference. The harder case from
`researcg.md` (a signature change in file X silently breaking a caller
in file Y) needs the Phase 1 index/LSP tier wired into this check and
is not yet done. Every `disjoint` verdict is this tool saying "I didn't
check this," not "this is safe."

**Phase 4 (review surface) scaffolded and working.** `src/review.rs`:
- `ReviewRecord { file, op_summary, discharged, violations,
  blast_radius, verdict }` — produced by `icode review <op.json>
  [--manifest ...]`.
- `blast_radius` = task_ids of any supplied capability manifests
  (Phase 2) that also claim the op's target file — "who else this edit
  could collide with," computed from the exact same `CapabilityManifest
  ::allows_path` Phase 2 already uses, not a new mechanism.
- Refactored `engine::check`/`apply` to share a new `engine::evaluate`
  (passed contracts + violations) so `review` sees exactly the evidence
  `apply` would act on — not a second, potentially-drifting copy of the
  contract loop.
- Verified: a signature-breaking op → `discharged: [syntax_valid]`,
  `violations: [signature_unchanged]` with its reason,
  `verdict: would_reject`; a benign op → both contracts discharged,
  empty blast radius against non-overlapping manifests, non-empty
  (`["task-d-examples-cleanup"]`) once a manifest covering the file is
  included.

**Stated limit (not a gap found later):** `blast_radius` is only as
complete as the manifests passed on the command line — there's no
central "every currently-active task's manifest" registry yet, so an
empty blast radius means "no *given* manifest overlaps," not "provably
no risk." Wiring this to a real task registry is deferred.

**Phase 5 — DAP bridge, now verified against a real adapter (debugpy).** `src/dap.rs`:
- `DapSession`: DAP client over a child process's stdio using real
  `Content-Length` framing (same wire format as LSP), with a state
  machine (`Initialized → Launched → Stopped ⇄ Running → Terminated`)
  guarding every request — stepping/inspecting from the wrong state is
  a typed `state-machine violation` error, not a request sent anyway.
- **Crate split into a library** (`src/lib.rs`, all modules now `pub
  mod` there) plus a thin `icode` binary over it — done specifically so
  `tests/` could exercise the modules directly; this was previously a
  binary-only crate.
- `src/bin/fake_dap_adapter.rs`: a protocol-faithful DAP test double
  (real framing/seq/request_seq/events, canned `stopped`/`terminated`
  responses) — **not a real debugger**, standing in because neither
  `lldb-dap` nor `debugpy` is installed in this environment. `icode
  debug-demo` runs a full guarded session against it.
- `tests/dap_guard.rs` — a real integration test, not a code-inspection
  claim — proving the guard actually rejects an out-of-order call
  (`step` after `Terminated`).
- **Bug found and fixed while building this:** `wait_for_event` only
  read fresh messages; it didn't check events already stashed into the
  session's `events` vec by an earlier `request()` call. Since
  `configurationDone`'s request handling already observes and stashes
  the adapter's `stopped` event (sent before the response, in DAP),
  calling `wait_for_event("stopped", ...)` right after deadlocked
  waiting for a second copy that never arrives. Fixed by having
  `wait_for_event` check the stash first. Worth remembering if this
  pattern (request-then-wait-for-related-event) recurs elsewhere.
- **Real adapter swapped in: debugpy.** Installed via a throwaway venv
  (`python3 -m venv` + `pip install debugpy` — system Python had no
  `pip`). Exposed **two more deadlocks**, both logged in full at
  `Backend_and_API/iCode-2026-12-20-dap-bridge-real-adapter-sequencing.md`:
  (1) debugpy defers its `launch` response until *after*
  `configurationDone` (it only spawns the debuggee once breakpoints are
  configured) — blocking on `launch`'s response first is a deadlock;
  (2) debugpy emits `initialized` only after receiving `launch`, not
  right after `initialize`. Both were invisible against the fake
  adapter because the fake adapter was built from the same wrong
  assumptions — a test double sharing the bug under test proves
  nothing. Fixed via `Transport::send`/`await_response`, generalizing
  the stash-before-blocking pattern above to out-of-order *responses*,
  not just events, and reordering the handshake; the fake adapter was
  updated to match the now-verified real sequencing.
- Added `DapSession::launch_with_config` (generic launch args +
  explicit `setBreakpoints` — required because a real adapter runs to
  completion and never stops without one, unlike the fake adapter) and
  `DapSession::scopes` (a real adapter rejects a guessed
  `variablesReference`; it must come from `scopes` against a real
  frame id).
- **Verified end-to-end against real debugpy 1.8.23**, not just unit
  tests: `icode debug-demo` against a real Python script
  (`examples/debug_target.py`) stopped at a real breakpoint in `add()`,
  inspected real stack frames (`add → main → <module> → runpy
  internals`) and real locals (`a=2, b=3`) via `scopes`+`variables`,
  stepped, continued, and terminated cleanly.
- 18 tests total now pass (`tests/dap_real_adapter_compat.rs` added,
  exercising `launch_with_config`/`scopes` against the fake adapter —
  CI-safe, no external dependency; the real-debugpy run itself was a
  manual, logged verification, not a checked-in regression test, since
  debugpy lives in a venv outside the repo).
- **Second real adapter tried: `lldb-dap`** (LLVM 21, C/C++/Rust),
  installed user-space (no root in this environment: `apt-get download`
  + `dpkg-deb -x`, not a system package install). The debugpy
  sequencing fix held unchanged — but **two new, independent bugs**
  surfaced, logged in full at
  `Backend_and_API/iCode-2026-12-20-dap-bridge-second-adapter-lldb-dap.md`:
  1. lldb-dap requires `pathFormat` in `initialize` — DAP's spec marks
     it optional (default `"path"`); debugpy/the fake adapter don't
     enforce it, so the bridge's hardcoded args never sent it.
  2. lldb-dap reports the real OS thread id, not a normalized `1` the
     way debugpy happens to for a simple script. The bridge hardcoded
     `threadId: 1` in three places; against lldb-dap this **silently
     returned an empty stack trace** rather than erroring — the more
     dangerous failure mode (wrong-but-quiet).
  Both fixed: `pathFormat` sent explicitly; `DapSession` now tracks a
  real `thread_id` from the `stopped` event instead of a hardcoded
  literal. The fake adapter was updated (`stopped` now reports `4242`,
  not `1`, echoing back the thread id a `stackTrace` request used) so
  `tests/dap_guard.rs` catches a regression to a hardcoded id
  automatically, not only a manual real-adapter run.
- **Verified end-to-end against real lldb-dap**: a compiled C program
  (`gcc -g -O0`), real breakpoint hit in `add()`, a real 5-frame stack
  trace (`add → main → __libc_start_call_main → __libc_start_main_impl
  → _start`), real locals (`a=2, b=3`), step, continue, terminate.
- 27 tests total now pass (one new test in `tests/dap_guard.rs`).
- **Pattern worth remembering:** two real adapters now agree on the
  sequencing fix from the first increment, but the `pathFormat`/
  `threadId` bugs were each only caught because a *second*,
  behaviorally different adapter was tried — a bridge validated against
  only one real implementation (even a correct one) can still be
  hiding assumptions that implementation happens to satisfy by
  coincidence. A third adapter could still expose more of the same.

**MCP speaking built.** `src/mcp.rs`:
- MCP server over stdio — newline-delimited JSON-RPC 2.0 (MCP's own
  stdio transport framing; **not** the Content-Length framing DAP/LSP
  use in `src/dap.rs` — don't conflate the two when touching either).
- `handle(Value) -> Value` is the pure protocol dispatch (initialize,
  tools/list, tools/call), deliberately kept separate from
  `serve_stdio()`'s I/O loop — same split as `src/dap.rs`'s
  Transport/DapSession separation, and for the same reason: it's what
  makes dispatch logic unit-testable without spawning a process.
- **All 10 CLI commands that make sense as a stateless per-call tool
  are now wired up** (was 2): `icode_check`, `icode_review`,
  `icode_apply` (optionally manifest-scoped), `icode_reindex`,
  `icode_symbols`, `icode_manifest_check`, `icode_branch_append`,
  `icode_branch_log`, `icode_branch_undo`, `icode_merge`. MCP's own
  success-request/failed-tool distinction is preserved throughout: a
  bad tool name or a failing contract check comes back as
  `isError: true` inside a *successful* JSON-RPC response, never as a
  JSON-RPC `error` object — only a genuinely malformed/unknown method
  is a protocol-level error.
- The filesystem/VCS-touching tools take an explicit optional `root`
  argument rather than always trusting the server process's cwd —
  deliberately, so a harness managing multiple workspaces (or a test)
  never relies on process-global state; defaults to the server's cwd
  if omitted, matching the CLI's own behavior.
- Added `Serialize` to `index::QueryOutcome` (previously
  Debug-only) so `icode_symbols` can return it directly as MCP tool
  output.
- 13 unit tests in `src/mcp.rs` now (up from 6) — one new test per
  tool, each written and confirmed to fail ("unknown tool ...") before
  that tool was wired up. 26 tests total pass across the whole suite.
- **Verified live, not just via unit tests**: a real stdio session
  against the built `icode mcp-serve` binary exercised all 10 tools —
  a real file reindex/symbols round-trip to `Fresh`, a real
  signature-breaking `icode_apply` rejected with the violated
  contract named, two real branches merged as `disjoint`, and a real
  manifest conflict (port + path) reported. Full transcript in
  `change-history/2026-12-20-mcp-full-surface.md`.
- **Built test-first starting this session** (see process note below):
  `src/mcp.rs`'s 6 unit tests and `tests/mcp_stdio.rs`'s stdio
  integration test were written and confirmed to fail — `handle` didn't
  exist, `mcp-serve` was an unrecognized subcommand — before any
  implementation was written.

**ACP speaking built (minimal).** `src/acp.rs`:
- An ACP (Agent Client Protocol, agentclientprotocol.com) agent, the
  complement to MCP: MCP exposes iCode's engine *as tools a harness
  calls*; ACP lets a client drive iCode *as the agent itself* in a
  `session/new` → `session/prompt` conversation.
- Implements `initialize`, `session/new`, `session/prompt`
  (synchronous — checks a prompt's text content for a serialized
  `EditOp` and evaluates it against contracts, folding the result into
  one `end_turn` reply), `session/cancel` (acknowledged no-op).
- Unlike `mcp::handle` (pure/stateless), ACP needs session state —
  `session/prompt` against an unknown `sessionId` must error — so
  `AcpState::handle(&mut self, ...)` holds a session table.
- 5 unit tests on `AcpState::handle` + `tests/acp_stdio.rs` (real
  stdio round trip: initialize → session/new → session/prompt against
  a spawned `icode acp-serve`). (Test count at the time: 15 total; see
  the DAP section above for the current count of 18, after
  `tests/dap_real_adapter_compat.rs` was added.)
- **Wire framing now verified, not assumed.** The docs site
  (overview/schema/introduction) never states stdio framing explicitly
  — only "JSON-RPC over stdio," true of either newline- or
  Content-Length-framing — so this was checked against the reference
  Rust SDK (`agentclientprotocol/rust-sdk`) instead: `stdio.rs` and
  `jsonrpc/transport_actor.rs` write/read newline-delimited JSON (each
  message followed by one `\n`), confirming the implementation already
  matched the reference. Verified against actual SDK code, not docs
  prose or inference.
- **Built in one pass, not strict per-test red/green** — test file was
  written complete first, confirmed to fail (module not wired into
  `lib.rs`), then wired in and confirmed green in one step, looser than
  MCP's tighter per-assertion TDD cycle. Noted so it isn't mistaken for
  that same discipline.

**Remaining Phase 5 work, stated plainly, not silently dropped:**
- ACP: framing is verified (above). Still missing: `session/update`
  streaming (currently fully synchronous);
  `fs/read_text_file`/`fs/write_text_file`; `session/load`;
  authentication; and a real ACP client (editor/harness), as opposed
  to this session's own stdio integration test, hasn't driven it yet.
  None of this is built yet.

**Phase 6 started (first increment): Tauri desktop UI, a live DAP
debug-session viewer.** The repo is now a Cargo workspace: the root
`icode` package (unchanged) plus a new `ui/` crate (Tauri 2.13.1) that
renders a real `DapSession` live — state machine, stack trace,
variables — instead of `debug-demo`'s raw terminal JSON.
- `ui/src/view.rs` is pure data-shaping logic (raw DAP `Value`s in, a
  small typed `SessionView` out), deliberately kept separate from the
  Tauri commands in `ui/src/main.rs` so it's unit-testable the same way
  `mcp::handle`/`acp::AcpState::handle` are. 6 unit tests, written
  test-first (confirmed to fail to run before `mod view;` was wired
  into `main.rs`), cover fake-adapter-shaped and lldb-dap-shaped stack
  frames (lldb-dap's extra fields must be ignored, not break parsing),
  variables with/without an optional type field, missing-array handling,
  and that inspection data is omitted — not stale — when not `Stopped`.
- `ui/src/main.rs`'s Tauri commands (`launch`/`step`/`continue_exec`/
  `terminate`) wrap the exact same `DapSession` calls already proven by
  `tests/dap_guard.rs`/`tests/dap_real_adapter_compat.rs` and by this
  session's earlier debugpy/lldb-dap manual runs — not independently
  unit-tested, same split as `serve_stdio` elsewhere in this project.
- **Verified concretely:** the app was actually run (`cargo run -p
  icode-ui`) against a real X11 display in this environment
  (`DISPLAY=:0`, with `GDK_BACKEND=x11` forced — the session defaults
  to Wayland, where the available X11 tooling here couldn't see the
  window at all). A real screenshot of the running window was captured
  (user-space, no root: `apt-get download x11-apps netpbm` →
  `dpkg-deb -x` → `xwd -id <window id>` → `xwdtopnm` → `pnmtopng`,
  since `gnome-screenshot` crashed on this mixed X11/Wayland compositor)
  and visually inspected — the real window, correctly titled, with all
  four buttons and both panes rendered as designed.
- **Not verified:** actually clicking "Launch" and watching the session
  update live. Synthetic input via `xdotool` didn't land reliably in
  this X11-on-Wayland environment (clicks landed on the wrong window) —
  an environment limitation of automating input here, not a known app
  bug. Left running for the user to click through themselves.
- **Pattern worth remembering:** this environment's X11 tooling only
  sees X11-backed windows, and GTK/Tauri here default to Wayland even
  with `DISPLAY` set — `GDK_BACKEND=x11` is required to get a window
  that `xwininfo`/`xwd` can find at all. Useful for any future GUI work
  in this environment, not just Tauri.
- Honest scope: only the DAP debug-session view exists — no editor
  pane, no review-surface rendering, no MCP/ACP visibility, no
  packaging (`tauri build`), placeholder app icon, no-bundler vanilla
  JS frontend. See `README.md`'s Phase 6 section and
  `change-history/2026-12-20-phase6-tauri-dap-viewer.md` for the full
  write-up.

**Next:** finish Phase 5 (ACP `session/update` streaming, `fs/*`,
`session/load`, auth), then continue Phase 6 (editor pane, review
surface, MCP/ACP visibility, packaging) per
`architecture/phased-build-plan.md`.

## Map
- `architecture/` — system architecture (layered design, language/stack
  choice, phased build plan).
- `decisions/` — why it's built this way: the Rattle-methodology mapping,
  and why Rust was chosen over alternatives.
- `implementation/` — empty so far; fill in once code exists.
- `prompts/significant-tasks.md` — the prompt that produced the initial
  architecture mapping, kept because it's non-obvious and expensive to
  re-derive.
- `change-history/` — real entries now exist (MCP full surface, the two
  real-DAP-adapter swaps, ACP framing verification, and the Phase 6
  Tauri UI increment); see that directory.

## Process note
From Phase 5 onward, iCode is built **test-first** (see
`decisions/tdd-from-phase5-onward.md`) — write the failing test, confirm
it fails for the expected reason, then implement. Phases 0–4 predate
this and have no automated test suite; don't assume new work can skip
straight to implementation the way those phases did.

## Known gaps / don't trust this for
- The Rust/Tauri UI-framework choice has now had its first real
  prototype (Phase 6 first increment, above) — no longer purely
  hypothetical, though only one small increment of it is built.
- `researcg.md`'s market/tool landscape (Grok Build, Devin Desktop,
  Antigravity, etc.) is a late-2026 snapshot and will go stale; verify
  current tool state before citing it as current.

## Related
- Bug/issue log entries for this project: see `SOFTWARE-ENGINEER`
  technical-area folders, filename prefix `iCode-`.
- Reports: see `SOFTWARE-ENGINEER/reports/`, filename prefix `iCode-`.
