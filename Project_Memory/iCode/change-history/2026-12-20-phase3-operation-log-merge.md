# 2026-12-20 — Phase 3: operation-logged branches + contract-checked merge

Added `src/vcs.rs` to the `icode` crate: append-only branch operation
logs (`branch-append`/`branch-log`/`branch-undo`, the last being
non-destructive — pops and returns the removed op rather than rewriting
history), and a `merge(branch_a, branch_b)` that reuses the Phase 0
contract engine instead of line-based diffing.

`merge` only reports a verdict — it never writes to disk. It groups
both branches' ops by target file: a file touched by only one branch is
reported `disjoint` (explicitly unverified across branches, in contrast
to git's merge exit code, which implies safety it hasn't actually
checked). A file touched by both branches gets branch A's ops replayed
in memory onto the file's current content, then branch B's ops replayed
onto that result, then the Phase 0 contracts re-checked against the
combined text.

Verified three outcomes with `examples/shared.rs` (two functions,
`rate()` and `describe()`): branch A changing `rate`'s literal and
branch B independently changing the *same* literal produces a
`conflict` (branch B's `old_text` is gone once branch A's edit lands
first); branch A changing `rate`'s literal and branch B changing
`describe`'s string in the same file produces `merged`, with both
`syntax_valid` and `signature_unchanged` re-passing on the combined
result; branch A and a third branch touching an entirely different file
produces `disjoint` on both files.

**Scope limitation stated in both README.md and this entry, not
discovered later:** this is same-file sequential-replay +
contract-recheck only, not full cross-file non-interference. The
harder case from `researcg.md` — a signature change in one file
silently breaking a caller in a different file — would need the Phase
1 index/LSP tier wired into this merge check, and that integration
hasn't been built. Every `disjoint` verdict from this tool means "not
checked," not "safe."
