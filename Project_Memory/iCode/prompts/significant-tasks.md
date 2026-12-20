# Significant prompts

## 2026-12-20 — Rattle methodology → iCode architecture mapping
User asked to read Anthropic's Rattle research (anthropics/rattle) and
apply its contract-driven verification methodology to iCode, an IDE for
coding agents being designed to avoid the architectural bottlenecks
surveyed in `researcg.md`. Produced the layer-by-layer mapping (MIR →
edit-IR, contracts → task contracts, verified backend → verified apply
layer) now recorded in `decisions/contract-driven-architecture.md`, then
the Rust-core language decision and the 7-phase build plan. Worth
re-reading before proposing any alternative architecture for iCode —
re-derives expensive context (the Rattle research + the bottleneck
survey) that isn't cheap to redo from scratch.
