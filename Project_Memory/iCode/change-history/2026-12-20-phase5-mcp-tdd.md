# 2026-12-20 — Phase 5: MCP speaking, built test-first

Added `src/mcp.rs`: an MCP server over stdio (newline-delimited
JSON-RPC 2.0, distinct from DAP/LSP's Content-Length framing), exposing
`icode_check` and `icode_review` as MCP tools. `handle(Value) -> Value`
is the pure protocol dispatch, separated from `serve_stdio()`'s I/O
loop — same architectural split as the DAP bridge's
Transport/DapSession separation, and for the same reason.

Per [[tdd-from-phase5-onward]], this was the first iCode work built
test-first: wrote `src/mcp.rs`'s 6 unit tests (initialize,
tools/list contents, a passing tools/call, a failing one that names
the violated contract in its output, an unknown method as a JSON-RPC
protocol error, an unknown tool name as a tool-level error rather than
a protocol error) and `tests/mcp_stdio.rs`'s stdio integration test,
ran them, confirmed they failed for the right reason (`handle`
unresolved; `mcp-serve` an unrecognized CLI subcommand), then
implemented until all 9 total tests (including the pre-existing
`dap_guard.rs` tests) passed.

Scope stated plainly: only two tools wired up so far, not the rest of
the CLI surface (manifests, branches, merge); ACP speaking not started
at all; the real-DAP-adapter gap from the previous Phase 5 entry is
still open.
