# ChemgleeERP — Standing Decisions

Full ADR texts live in `/home/shadowe/Projects/ChemgleeERP/memory-intelligence/decisions/`. Key standing constraints that any feature plan or implementation must respect:

- **ADR 0001 / 0004 (Modular monolith + BFF):** Cross-module calls go through `public.py` only (enforced by `import-linter`). Screen reads compose in `bff/`; writes go to module APIs.
- **ADR 0002 / 0017 (Single immutable posting engine):** Only `ledger` writes journal entries. Entries are balanced, hash-chained (v2), immutable in ORM and PostgreSQL triggers, and respect fiscal-year close + two-person reopen.
- **ADR 0003 / 0008 / 0009 (Clean-room REA + integrity checks):** Every economic event is mirrored in `rea` and reconciled against the GL. Every control account (AR, AP, stock, WIP, interim, payroll) must tie to its sub-ledger.
- **ADR 0005 / 0011 (Anglo-Saxon perpetual AVCO):** COGS posts at invoice via interim accounts; credit notes never exceed their invoice; bill price variance revalues on-hand stock.
- **ADR 0006 / 0016 / 0018 (Decimal precision & multi-currency):** `Decimal` everywhere, 6-dp prices and quantities, units with density, actual consumption & yield; USD functional currency with ZiG transactions.
- **ADR 0007 (Branching):** Feature work lands on `experimental` and reaches `main` via PR (CI green on both SQLite and PostgreSQL).
- **ADR 0014 / 0015 (Lots & partial fulfilment):** Lot/batch traceability with expiry, FEFO, recall genealogy, and partial deliveries/receipts/invoicing/production.
- **ADR 0019–0021 (Dashboards, VAT, POS provenance):** Honest dashboards with provenance stamps, VAT return & settlement controls, POS posting provenance and sales units.
