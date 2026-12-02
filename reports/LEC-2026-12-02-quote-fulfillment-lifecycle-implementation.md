# Implement the ADR-021 no-payment quote-fulfilment lifecycle (LEC-111)

**Date:** 2026-12-02
**Project:** LEC Biotec
**Type:** Implementation (new lifecycle + app)
**Status:** Complete (local branch, not pushed/merged)

## Context / Trigger

Follow-on to the same session's `reports/LEC-2026-12-02-adr-021-quote-request-lifecycle.md`:
ADR-021 was drafted and the user asked to implement and test it — "let's
write the code and test it." This is LEC's side of the ProjectFlow quote
integration (`docs/QUOTE_INTEGRATION_PLAN.md`) and also unblocks the
previously-paused PR3 from the hide-prices/add-to-quotation program
(`reports/LEC-2026-11-30-hide-prices-add-to-quotation.md`).

## Scope

**Included:**
- `apps.orders`: `Order.kind` (`standard` | `quote_fulfillment`),
  `OrderStatus.CONFIRMED`, kind-gated `REFUND_ON_CANCEL`, a new
  `create_quote_fulfillment_order` service, a migration, and a confirmation
  email template entry.
- New `apps.quote_requests` app: `QuoteRequest`/`QuoteRequestItem`/
  `QuoteRequestEvent` models, a table-and-door lifecycle service mirroring
  `orders.services`'s shape, serializers, views (submit/list/detail/respond,
  plus an internal stand-in for ProjectFlow's "mark quoted" call), urls, and
  a `pm_client` transport module for the future outbound call to ProjectFlow.
- Branch `winston/LEC-111-quote-request-lifecycle`, one commit, full TDD
  (tests written alongside/before each piece, not after), OpenAPI/TS client
  contract regenerated, full `api:verify` gate green.

**Explicitly excluded (deferred, not overlooked):**
- Anything on the ProjectFlow repo side — that is the other developer's
  track per `docs/QUOTE_INTEGRATION_PLAN.md` §4.1. `pm_client.create_quote_request`
  degrades to a no-op when `PM_API_BASE_URL`/`PM_API_KEY` are unset, so this
  website works today with no live ProjectFlow to call.
- Frontend work (the quote-request form, the `/quote/[token]` page, the
  item-selection UI) — this session was backend-only; the plan's §4.2
  checklist still has those items open.
- ADR-022 (payments/pricing disposition, PR4) — untouched, separately
  deferred.
- Replacing the stand-in internal mark-quoted endpoint with a real signed
  webhook once ProjectFlow's own side exists.

## Method

1. Read `Project_Memory/LEC/MAIN.md` (mandatory first step) before any code,
   which is what surfaced the PR3/ADR-021 connection in the first place
   (previous session in this same conversation).
2. Mapped the existing `orders` app's conventions (table-and-door lifecycle,
   layering gate, serializer/view/url shape, email task pattern,
   `payments.gateway`'s transport-injection style) before writing anything,
   so the new code reads as part of the same codebase rather than a bolt-on.
3. Implemented backend-first, TDD throughout: wrote each test file alongside
   its service/model, ran it immediately, fixed failures one at a time
   (transaction-rollback-swallows-the-expiry-write bug, celery
   on-commit-callback capture in tests, a monkeypatch late-binding issue in
   the transport seam, DRF's 403-not-401 convention, drf-spectacular schema
   generation needing explicit `request=` serializers and an
   `ENUM_NAME_OVERRIDES` entry for the new `kind` field name collision).
4. Ran the full `api:verify` gate (layering, contract regen, ruff, ruff
   format, mypy strict, full pytest with coverage) before committing.

## Decisions & Findings

- **`Order.kind` discriminant, not a second order-shaped model** — see
  ADR-021 for the reasoning; implementation confirmed it's workable: sharing
  `ALLOWED`/`HOLDS_STOCK`/`EMAILED` between kinds works because `confirmed`
  and `pending_payment`/`paid` never occur on the same row, and only
  `REFUND_ON_CANCEL` needed an explicit kind check (both kinds can be
  `processing`, and only `standard`'s `processing` implies a refund on
  cancel).
- **A bug found and fixed during TDD, not a pre-existing one**: the first
  draft of `respond_accept` wrapped the whole function (including the
  quote-expiry check) in one `@transaction.atomic`. Raising `QUOTE_EXPIRED`
  after writing the `expired` status rolled that write back too, along with
  everything else in the transaction — so the caller got told "expired" but
  the database still said `quoted`. Fixed by giving the expiry check (and
  its possible `transition_locked` write) its own short transaction that
  commits before the exception is raised, with the main accept logic moved
  to a separate `_accept_locked` helper under its own atomic block. Caught
  by a test (`test_refuses_after_expiry_and_marks_it_expired`) that asserted
  the post-condition, not just the exception.
- **`pm_client`'s transport default must be a runtime lookup, not a bound
  default argument** — `def create_quote_request(..., transport=http_transport)`
  binds the function object at import time, so
  `monkeypatch.setattr(pm_client, "http_transport", fake)` in a test has no
  effect. Changed to `transport: Transport | None = None` with
  `send = transport or http_transport` inside the body, which resolves the
  name from the module's globals at call time and picks up the patch.
- **`AdminOrderSerializer` already inherits `OrderSerializer.Meta.fields`**,
  so adding `"kind"` to `OrderSerializer` once propagated to the admin
  serializer for free — worth checking inheritance before duplicating a
  field addition across serializers.
- Confirmed the documented house convention holds under test: an anonymous
  request to the new endpoints answers 403, not 401 (DRF's
  `SessionAuthentication` sends no challenge) — a first draft of the test
  asserted 401 and had to be corrected to match CLAUDE.md's own stated rule.

## Changes Made

Branch `winston/LEC-111-quote-request-lifecycle`, commit `a4a607c`:
- `apps/api/apps/orders/{models,services,serializers,tasks}.py`,
  `apps/api/apps/orders/migrations/0006_order_kind_and_confirmed_status.py`,
  `apps/api/apps/orders/tests/test_quote_fulfillment.py` (new, 12 tests)
- `apps/api/apps/quote_requests/` (new app: models, selectors, services,
  serializers, views, urls, pm_client, migration, 27 tests)
- `apps/api/config/{settings/base.py,urls.py}` — new app registered, new
  `PM_API_BASE_URL`/`PM_API_KEY`/`PM_INBOUND_TOKEN` settings,
  `ENUM_NAME_OVERRIDES` entry for `OrderKind`, new url includes
- `apps/api/.env.example`, `apps/api/openapi.yaml`,
  `packages/api-client/src/schema.d.ts` (regenerated)
- `docs/decisions/ADR-021-quote-request-lifecycle.md` (Proposed → Accepted),
  `docs/state-machines.md`, `docs/QUOTE_INTEGRATION_PLAN.md` (both updated to
  describe the built lifecycle instead of the proposed one)

## Verification

```
VERIFICATION REPORT
==================
Build:     PASS
Types:     PASS (0 errors, mypy strict)
Lint:      PASS (ruff check + ruff format)
Tests:     PASS (1164/1164 passed, 96.21% coverage)
Security:  PASS (secret scan clean)
Diff:      AUDITED
```
Full `npm run api:verify` gate run end to end (layering gates, OpenAPI/TS
contract regeneration with zero diff after commit, lint, format, mypy
strict, full pytest suite).

## Follow-ups / Deferred

- Frontend: the quote-request form, `/quote/[token]` page, and item-selection
  UI (`docs/QUOTE_INTEGRATION_PLAN.md` §4.2) are not started.
- ProjectFlow's own intake/webhook endpoints (other developer's track,
  §4.1) — this website's `pm_client` and the internal mark-quoted endpoint
  are built to the contract but have nothing real to talk to yet.
- Replace the internal mark-quoted endpoint with a real signed webhook once
  ProjectFlow's side exists.
- ADR-022 (payments/pricing disposition, PR4) is still separately deferred.
- Branch is local only — not pushed, no PR opened, per "don't push/merge
  unless asked."

## References

- `docs/decisions/ADR-021-quote-request-lifecycle.md`
- `docs/QUOTE_INTEGRATION_PLAN.md`
- `reports/LEC-2026-12-02-adr-021-quote-request-lifecycle.md` (the decision
  this implements)
- `reports/LEC-2026-11-30-hide-prices-add-to-quotation.md` (the PR3 this
  unblocks)

---

**Completed By:** Claude (agent session), on behalf of tinomupezeni
**Duration:** ~1 session (implementation + TDD + full verify gate)
