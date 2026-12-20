# 2026-12-20 — Phase 1: index freshness contracts built and verified

Added `src/index.rs` to the `icode` crate: a tree-sitter-based
structural indexer for Rust files (`fn`/`struct`/`enum`/`trait`/`impl`
symbols) persisted to `.icode/index.json`, plus a freshness contract on
queries (`Index::query` → `Fresh` / `NotIndexed` / `Stale`).

Verified end-to-end with the CLI (`icode reindex`, `icode symbols`):
querying an unindexed file refuses explicitly rather than returning
empty/wrong data; querying right after indexing returns fresh symbols;
mutating the file externally (simulating another process/agent editing
it) and querying again returns an explicit `STALE` refusal with both
the recorded and current mtimes, instead of silently serving outdated
symbols; reindexing restores `FRESH`.

This is the concrete version of the Phase 1 exit criterion in
`architecture/phased-build-plan.md`: "an agent task can query symbols
and get either a fresh verified result or an explicit 'stale,
reindexing' — never silent wrong data."

Scope cut made deliberately: no LSP sidecar (rust-analyzer) integration
yet — tree-sitter only gives per-file structural symbols, not
cross-file references or types. Recorded in MAIN.md as a known gap, not
silently dropped.
