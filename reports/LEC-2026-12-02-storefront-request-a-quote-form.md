# Storefront request-a-quote form (LEC-111)

**Date:** 2026-12-02
**Project:** LEC Biotec
**Type:** Feature implementation
**Status:** Completed

## Summary

Added the customer-facing entry point for the ADR-021 quote-request
lifecycle: a storefront form at `/request-a-quote` that lets a signed-in
customer describe what they want (free-text items, no catalogue browsing
required) and send it, plus `/request-a-quote/:id`, the page they land on
afterward. Before this session, the backend lifecycle and the staff admin
inbox both existed, but nothing could actually create a quote request from
the customer side.

## Context / Trigger

Directive from the user: "Now build the storefront quote-request form,"
following the admin-inbox session earlier the same day. This was already
flagged as the next open item in `docs/QUOTE_INTEGRATION_PLAN.md` §4.2 and
in `Project_Memory/LEC/MAIN.md`'s running list of what's not started.

## Scope

**In:** the submission form, its confirmation/status page, the site-text
keys and header nav entry needed to ship it, and the `site.ts` client
wrappers it depends on.

**Out, deliberately:** the customer-facing `/quote/[token]` accept/decline
page (a separate, larger piece — pricing a request in ProjectFlow and then
letting the customer pick which lines to accept into an order), the
quote-lookup page for a lost email, and anything on ProjectFlow's own
repo (other developer's track). None of these were asked for in this
directive.

## Method

Delegated a research pass (a subagent) before writing any code, to avoid
guessing at conventions: it surveyed the existing `site.ts` wrapper
patterns, the cart drawer's sign-in-without-losing-the-cart flow, whether
any "request a quote" entry point already existed (a CMS-driven WhatsApp
link did; no form), the storefront's form conventions (plain `useState`,
no Zod/react-hook-form — confirmed by grep, zero hits), routing, the
`site_text.py`/`useText()` rule that no literal JSX string is allowed, and
the closest existing precedent for a repeatable-item form (Quick Order,
LEC-061's free-text/resolve flow).

Followed `QuickOrderPage.tsx`'s sign-in pattern specifically rather than
the cart drawer's: Quick Order keeps drafted state in the component and
shows `AuthPanel` inline without an auto-replay-on-success hook, which is
the right fit here since this form has no shared store the way the cart
does. Followed `AddressForm.tsx`'s form-field conventions (curried
setters, no client-side schema validation, a single top-level error
rather than per-field errors).

## Decisions & Findings

- **No HTML `required` on an item's description field.** The first draft
  had it, which meant a browser's native constraint validation silently
  blocked submission before the component's own "add at least one item"
  check could ever run or be tested — the same effect a user would see,
  but an untestable one, and inconsistent with how Quick Order handles the
  equivalent case (a JS check, not a required attribute, because the
  business rule is "at least one item among possibly several," not "every
  rendered field must be non-empty"). Removed the attribute; quantity's
  `required` was kept since it always has a non-empty default value and
  can never actually block submission.
- **Repeatable structured item rows, not Quick Order's free-text parse.**
  `QuoteRequestItemInputSerializer.product_ref` is optional free text with
  graceful fallback server-side, so a paste-and-resolve flow like Quick
  Order's would have worked too — but the brief was "a form," and a
  requisition-paste flow is a different, already-solved problem (Quick
  Order itself). Built structured fields (description, quantity, unit,
  catalogue number, notes) instead, which is also what the serializer's
  shape actually models directly.
- **Reused `AuthPanel` as-is**, no new sign-in UI. Its existing
  `reason`/`onDone` props already fit.

## Changes Made

All on branch `winston/LEC-111-quote-request-lifecycle`, commit `7ca572e`
(local only, not pushed):

- `apps/storefront/src/features/quote-requests/` (new folder) —
  `QuoteRequestPage.tsx` (the form), `QuoteRequestStatusPage.tsx` (landing
  page after sending), `useQuoteRequests.ts` (submit/read hooks), and
  `quote-requests.test.tsx` (9 new tests).
- `apps/storefront/src/App.tsx` — two new routes.
- `apps/storefront/src/features/navigation/components/Navbar.tsx` — a
  "Request a quote" nav link (desktop and the phone menu), pointing at the
  new form; the existing WhatsApp quote link on `ProductCard` is unchanged.
- `apps/api/apps/content/site_text.py` — a new `quote.*` area (~45 keys:
  form labels/hints, the "add/remove item" controls, submit states, and
  `quote.status_*` for every `QuoteRequestStatus` value) plus
  `header.request_quote`. Regenerated
  `apps/storefront/src/test/site-text.json` via `manage.py
  export_site_text`.
- `packages/api-client/src/site.ts`, `packages/api-client/src/index.ts` —
  `submitQuoteRequest`/`quoteRequest` wrapper functions and
  `QuoteRequest`/`QuoteRequestItem`/`SubmitQuoteRequest`/
  `QuoteRequestItemInput` type exports. No OpenAPI/codegen step was
  needed — the backend admin-inbox session earlier the same day had
  already generated these schema shapes; this session only added the
  hand-written client wrappers around them.

## Verification

- `npm run verify` (web gate): lint, types (`tsc --build` across
  storefront + api-client), build, unit tests, secret scan, content gate,
  ui-text gate — all PASS. 285/285 storefront tests (9 new), 166/166 admin
  (unaffected by this session, re-checked for regression).
- `npm run api:verify`-equivalent gates run individually (ruff
  check/format, mypy, pytest) — all PASS. 1176/1176 tests, 96.25%
  coverage. The `site_text.py` change was caught once by its own
  regression test (`test_the_storefront_test_fixture_matches_the_registry`)
  until `manage.py export_site_text` was run, exactly as that test's
  docstring describes — not a bug, the gate working as designed.

## Follow-ups / Deferred

- The customer-facing `/quote/[token]` accept/decline page — the largest
  remaining piece of this integration, not started.
- The quote-lookup page for a lost email (mirroring `OrderLookupPage`) —
  not started.
- ProjectFlow's own side of the integration — other developer's track.
- The branch has not been pushed or opened as a PR yet; it now carries
  three commits' worth of LEC-111 work (backend lifecycle, admin inbox,
  storefront form).

## References

- `docs/decisions/ADR-021-quote-request-lifecycle.md`
- `docs/QUOTE_INTEGRATION_PLAN.md`
- `reports/LEC-2026-12-02-adr-021-quote-request-lifecycle.md`
- `reports/LEC-2026-12-02-quote-fulfillment-lifecycle-implementation.md`
- `reports/LEC-2026-12-02-quote-request-admin-inbox.md`

---

**Completed By:** Claude (Sonnet 5), with tinomupezeni
**Duration:** ~1 session
