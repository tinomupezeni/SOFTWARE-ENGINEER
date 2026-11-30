# SLVL — Significant Task Prompts

**Last updated:** 2026-11-30

## Initial engineering assignment ("THE SYSTEM") — 2026-11-30
**Prompt:** A full product-vision brief (pasted) establishing the Lead
Software Architect role, product vision for a Solo Leveling-inspired
personal life-progression platform, ten non-negotiable philosophy
principles, proposed domain scope (Player/Attributes/Progression
Engine/Quests/Skills/AI Admin/Immersive Interface), proposed stack
(Flutter/Spring Boot/PostgreSQL/SQLite), and an explicit instruction to
run a discovery phase producing six named documents
(PRODUCT_REQUIREMENTS.md, SYSTEM_ARCHITECTURE.md, DOMAIN_MODEL.md,
PROGRESSION_RULES.md, IMPLEMENTATION_ROADMAP.md, TECHNICAL_DECISIONS.md)
rather than implementing the application.
**Why it's worth keeping:** The framing itself is the reusable artifact —
it sets hard constraints (deterministic ledger, AI advisor-only, no
premature microservices, offline-first) that should govern every future
session on this project, not just the first one. Any future prompt
proposing a progression formula or AI feature should be checked against
these principles before being accepted.
**Result:** `reports/SLVL-2026-11-30-initial-architecture-discovery.md`
and the six documents in `/home/shadowe/Projects/Solo Levelling/`.
