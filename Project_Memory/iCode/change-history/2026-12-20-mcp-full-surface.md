# 2026-12-20 — Full CLI surface wired into MCP tools, verified live

## What changed
Wired the remaining iCode CLI commands into `src/mcp.rs` as MCP tools,
test-first: `icode_apply`, `icode_reindex`, `icode_symbols`,
`icode_manifest_check`, `icode_branch_append`, `icode_branch_log`,
`icode_branch_undo`, `icode_merge` — 10 tools total now, up from the 2
(`icode_check`, `icode_review`) built in the prior MCP increment.

Each new tool's test was written first and run to confirm it failed
with `"unknown tool '...'"` (the only possible red state for a `match`
dispatch add) before that tool's `call_icode_*` function and dispatch
arm were added.

## Design note: explicit `root`, not implicit cwd
`icode_reindex`/`icode_symbols`/the branch tools/`icode_merge` all take
an optional `root` argument instead of always using
`std::env::current_dir()`. Two reasons: (1) unit tests calling these
tools directly, in the same test binary, would otherwise race on
process-global cwd if run in parallel (the default for `cargo test`);
(2) a real agent harness managing more than one workspace shouldn't
have to spawn a separate `mcp-serve` process per workspace just to get
a different implicit root. `root` defaults to the server's actual cwd
if omitted, so this is additive, not a behavior change for the CLI.

Also added `#[derive(Serialize)]` to `index::QueryOutcome` (previously
`Debug`-only, matched by the CLI with `match` + manual `println!`
per variant) so `icode_symbols` can hand it back as MCP tool output
directly without a parallel hand-rolled serialization.

## How it was verified
- 13 unit tests in `src/mcp.rs` (up from 6) — each new tool gets a
  round-trip test against a fresh scratch directory (never the process
  cwd). 26 tests total pass across the whole suite.
- **Verified live, not only via unit tests**, against the actual built
  `icode mcp-serve` binary over real stdio, from a fresh scratch
  directory (`/tmp/.../mcp-demo`, outside the repo). Full exchange:

  1. `initialize` → `serverInfo.name == "icode"`.
  2. `tools/list` → all 10 tools present with descriptions.
  3. `icode_reindex` on a real `target.rs` (`pub fn add(a: i32, b:
     i32) -> i32 { a + b }`) → `"reindexed .../target.rs"`.
  4. `icode_symbols` on the same file → `{"Fresh":[{"name":"add",
     "kind":"fn","line":1}]}` — a real tree-sitter symbol extraction,
     not a canned value.
  5. `icode_apply` with a signature-breaking `replace_node` op (drops
     the `b` parameter) → `isError: true`, body names
     `"signature_unchanged"` with the dropped signature's text — the
     real contract engine, not a stub.
  6. Two `icode_branch_append` calls on non-overlapping files
     (`a.rs`, `b.rs`) in different branches, then `icode_merge` →
     both files reported `"disjoint"` with the real "not cross-branch
     verified" caveat text from `src/vcs.rs`.
  7. `icode_manifest_check` on two manifests sharing a path and a port
     → `isError: true`, body lists both the `port` and `path`
     conflicts.
  8. Closed stdin → the server process exited cleanly (exit 0), the
     same shutdown behavior `tests/mcp_stdio.rs` already covers.

  This run used a disposable Python driver script
  (`/tmp/claude-1000/.../mcp_demo.py`, scratch-only, not committed)
  to speak newline-delimited JSON-RPC to the spawned process — the
  same pattern `tests/mcp_stdio.rs` automates, just interactive and
  covering every tool instead of two.

## Scope limit
`debug-demo`, `mcp-serve`, and `acp-serve` remain CLI-only —
process-control/server commands, not something a stateless per-call
MCP tool invocation would sensibly wrap.

## Related
- `2026-12-20-phase5-mcp-tdd.md` — the original 2-tool MCP increment
  this one extends.
- `decisions/tdd-from-phase5-onward.md` — the TDD practice this work
  followed throughout (new-tool-per-test, confirmed red first).
