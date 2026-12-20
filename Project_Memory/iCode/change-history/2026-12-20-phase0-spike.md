# 2026-12-20 — Phase 0 spike built and verified

Scaffolded the `icode` Rust cargo binary crate at
`/home/shadowe/Projects/iCode` per `architecture/phased-build-plan.md`'s
Phase 0: an `EditOp` IR, a `Contract` trait with `syntax_valid` and
`signature_unchanged` checks, and an engine where `apply()` only writes
to disk after every contract discharges.

Verified end-to-end with two example ops against `examples/target.rs`:
a benign body-only edit (`op_ok.json`, commits normally) and an
arity-breaking edit to `fn add` (`op_signature_break.json`, rejected).
Confirmed via file hash before/after that a rejected `apply` leaves the
target file completely untouched — no silent partial write.

This is the first concrete evidence for the thesis in
`decisions/contract-driven-architecture.md`: a flat text/line diff tool
would have applied the signature-breaking op without complaint (it's a
syntactically valid, localized text replacement); the contract engine
catches it because it reasons about the parsed function signature set,
not the text diff.

No blockers against the Rust choice in
`decisions/rust-core-language-choice.md` — `syn`/`quote` made signature
extraction straightforward.
