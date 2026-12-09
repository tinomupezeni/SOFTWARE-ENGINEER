# ChemgleeERP — System Architecture

Mirrors `/home/shadowe/Projects/ChemgleeERP/memory-intelligence/architecture/system-architecture.md` (last verified 2026-12-09 on `main` `a823423`).

## Topology
- **Frontend:** React + TypeScript SPA (`frontend/src/{app,shared,modules/<module>}`), talking to `/bff/v1` (read-only screen composition) and `/api/v1/<module>` (commands & resource reads).
- **Backend:** Django modular monolith (`backend/apps/<module>`) with strict `public.py` module boundaries enforced by `import-linter` in CI.
- **Database:** PostgreSQL in production (with DB-level immutability triggers on posted ledger entries) and SQLite + PostgreSQL both tested in CI. All money uses `Decimal` (6-dp prices/quantities per ADR 0018).
- **Verification:** `backend/verification/` contains an independent double-entry accounting oracle, Hypothesis property-based business sequences, and endpoint fuzzing.

## Layering (higher may call lower, never the reverse)
1. `bff` (composition root; nothing imports `bff`)
2. `reporting`
3. `pos`, `sales`, `payroll`, `website`, `tenders`, `commissions`, `performance`, `fleet`, `facilities`
4. `manufacturing` (may raise RFQs for missing components)
5. `purchasing`
6. `crm`, `accounting`, `payments`, `documents`, `notifications`, `ai`, `messaging`
7. `inventory`
8. `ledger`, `rea` (`ledger` imports no business module)
9. `identity`
10. `kernel` (shared money, sequences, provenance, outbox events, permissions — imports no app)
