# 2026-12-20 — ACP stdio framing verified against the reference SDK

## What changed
The previous increment (`2026-12-20-phase5-acp-minimal.md`) implemented
`src/acp.rs`'s stdio transport as newline-delimited JSON *by assumption*,
flagged as unverified. This step closed that gap.

## How it was verified
Two web-fetch subagent passes:
1. Checked agentclientprotocol.com's `protocol/overview`,
   `protocol/schema`, and `overview/introduction` pages directly —
   confirmed none state stdio framing explicitly; the only transport
   text found is "JSON-RPC over stdio" / "communicating via JSON-RPC
   over stdio," which is consistent with either newline-delimited or
   Content-Length framing and settles nothing on its own.
2. Fetched the reference Rust SDK
   (`github.com/agentclientprotocol/rust-sdk`) and read its actual
   transport code: `src/agent-client-protocol/src/stdio.rs` and
   `src/agent-client-protocol/src/jsonrpc/transport_actor.rs`. The
   write side (`LineWriter`) appends a single `\n` after each
   serialized message and is documented as yielding
   "newline-terminated strings"; `lib.rs` names this path explicitly as
   the "newline-delimited JSON" option (alongside a `TransportFrame`/
   `Channel` option not used over stdio). No `Content-Length` framing
   exists anywhere in the code read.

## Result
iCode's existing `src/acp.rs` implementation (newline-delimited,
written before this verification) already matches the reference SDK.
No code change was needed — only removing the "unverified assumption"
caveat from `src/acp.rs`'s module doc comment and `README.md`, since it
is no longer accurate to call it unverified.

## Residual gap
The read side of the reference SDK's default stdio path (`ByteStreams`)
was not traced line-by-line by the fetching subagent — only the write
side (`LineWriter`) and `lib.rs`'s prose were directly confirmed. This
is a minor residual gap (the write side alone is strong evidence, and
nothing found anywhere suggests asymmetric framing) but is noted here
rather than silently rounded up to "fully read and confirmed."

## Related
- `2026-12-20-phase5-acp-minimal.md` — the increment this verifies.
