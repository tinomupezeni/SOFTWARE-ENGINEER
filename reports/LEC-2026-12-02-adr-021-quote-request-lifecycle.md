# ADR-021: the quote-request lifecycle, unblocking PR3 and the ProjectFlow integration

**Date:** 2026-12-02
**Project:** LEC Biotec
**Type:** Architecture Decision
**Status:** ADR drafted (Proposed), implementation not started

## Context / Trigger

User asked to start building the LEC-side of a new ProjectFlow ⇄ website quote
integration (`docs/QUOTE_INTEGRATION_SPEC.md`): customer requests a quote on
the site, ProjectFlow staff price it, customer returns to the site to view it
and pick which quoted items to go ahead with — entirely on the LEC site;
ProjectFlow is never customer-facing.

Before writing code, `Project_Memory/LEC/MAIN.md` was read per the mandatory
first-step rule, and it surfaced that this is effectively PR3 of an
already-in-progress, deliberately paused program
(`reports/LEC-2026-11-30-hide-prices-add-to-quotation.md`): PR1/PR2 (hide
prices, rename "Add to Cart" → "Add to Quotation") are done locally; PR3 (a
no-payment `QuoteRequest` lifecycle replacing checkout) was explicitly
deferred pending ADR-021, to avoid building another implicit lifecycle on top
of the ADR-020 sweep that had just finished converting the app's ~30 implicit
state machines into declared ones.

## Scope

Drafted `docs/decisions/ADR-021-quote-request-lifecycle.md`, which covers both
the original PR3 scope (an in-house no-payment quote flow) and the
ProjectFlow-sourced path, since both land on the same underlying lifecycle.
Also wrote `docs/QUOTE_INTEGRATION_PLAN.md` (a prior deliverable this session,
before the memory check) reconciling the original generic
`QUOTE_INTEGRATION_SPEC.md` with ProjectFlow's actual architecture (it is a
single-tenant Django app organized by `Workspace`, not a generic multi-tenant
PM system with `tenant_id`/scoped API keys as the spec assumed), and then
updated it again after ADR-021 to remove a since-resolved open question about
reconciling quoted prices with the cart's live-price snapshot rule.

No code was written this session — ADR-021 is **Proposed**, not yet accepted,
and implementation (new `QuoteRequest` model, `Order.kind`, server routes) is
the next session's work once it's reviewed.

## Decisions & Findings

- **`Order.kind` discriminant, not a second `Order`-shaped model.** A
  no-payment `quote_fulfillment` order reuses stock reservation, `OrderEvent`
  history, Order Lookup, and the admin order screens exactly as-is, extending
  `orders.services.ALLOWED` with a per-kind state subset — the same
  `STATUSES_FOR` pattern ProjectFlow's own `FinanceDocument` already uses for
  invoice vs. quote. Per this project's anti-duplication stance, duplicating
  that machinery in a parallel model was rejected.
- **A separate `QuoteRequest` model for the pre-price stage.** Before a quote
  exists there's no guaranteed SKU resolution (free-text items allowed), no
  address, and no stock implication — forcing that into `Order` would
  recreate exactly the scattered, nullable-field state shape ADR-020 was
  written to eliminate. `QuoteRequest` gets its own table-and-door
  (`quote_requests.services.ALLOWED`/`transition`), mirroring
  `orders.services.transition`'s shape.
- **No cart step for a ProjectFlow-sourced quote.** Accepting selected lines
  creates the `Order(kind=quote_fulfillment)` directly, with lines frozen at
  the **quoted** price — the same freeze-at-placement discipline ADR-014
  already applies to a paid order's live SKU price, just applied to a
  lifecycle that collects no payment. This resolved the open question in the
  first draft of `QUOTE_INTEGRATION_PLAN.md` about reconciling a quoted price
  against the cart's `unit_price_minor` drift-detection rule — the cart is
  simply never involved.
- **`apps/payments` and PR4 are untouched by this decision.** ADR-021 is
  purely additive (`Order.kind` defaults to `standard`, every existing order
  unaffected); the disposition of the payments/pricing machinery for the
  `standard` path is still separately deferred behind ADR-022, per the
  original program's own scoping.

## Changes Made

- `docs/decisions/ADR-021-quote-request-lifecycle.md` (new, Status: Proposed)
- `docs/state-machines.md` — added the `Order` row's `quote_fulfillment` kind
  split and a new `Quote request` row (both marked proposed/not yet built, per
  ADR-020's registry rule)
- `docs/QUOTE_INTEGRATION_PLAN.md` (new earlier this session) — updated to
  remove the resolved cart/price open question and point at ADR-021
  throughout

## Verification

N/A — documentation/decision only, no code changed. `npm run verify` /
`api:verify` not run this session.

## Follow-ups / Deferred

- ADR-021 needs the user's explicit acceptance (Status: Proposed → Accepted)
  before implementation starts, per this project's "deviate only with
  sign-off, record it" convention already set by the deferred-PR3 precedent.
- Once accepted: build `QuoteRequest`/`QuoteRequestEvent` models + migration,
  `Order.kind` migration (additive), the intake/token/respond server routes
  from `QUOTE_INTEGRATION_PLAN.md` §4.2, and the quote page's item-selection
  UI — as its own directive/branch per "one directive per branch."
- ADR-022 (payments/pricing disposition, PR4) remains separately deferred —
  not touched or unblocked by this session.
- ProjectFlow-side work (`docs/QUOTE_INTEGRATION_PLAN.md` §4.1) is a
  different developer's track; ADR-021 only commits the LEC website repo.

## References

- `docs/decisions/ADR-021-quote-request-lifecycle.md`
- `docs/QUOTE_INTEGRATION_PLAN.md`
- `docs/QUOTE_INTEGRATION_SPEC.md` (superseded by the plan above for this
  project)
- `reports/LEC-2026-11-30-hide-prices-add-to-quotation.md` (the deferred PR3
  this ADR unblocks)
- Repo ADRs referenced: ADR-014 (order lifecycle), ADR-020 (every lifecycle is
  a declared table with one door)

---

**Completed By:** Claude (agent session), on behalf of tinomupezeni
**Duration:** ~1 session (spec review, architecture reconciliation, ADR draft)
