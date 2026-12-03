# Cart-to-quotation wording rename shipped incomplete, and the drawer auto-opened on every add

**Date:** 2026-12-03
**Project:** LEC Biotec
**Environment:** Production
**Severity:** Low
**Status:** Resolved

## Summary
LEC-107 renamed the storefront's "Add to Cart" control to "Add to Quotation"
wording, but only touched the add-button keys (`cart.add`, `cart.adding`,
`cart.add_named`) and `cart.test.tsx`. The rest of `site_text.py`'s `cart.*`
block — the drawer/page title, breadcrumb, empty states, clear/remove
controls, the summary heading — and the Quick Order feature's
`quick.add_one`/`quick.add_many`/`quick.sign_in` keys still read "cart",
so a user adding items to their quotation list saw a drawer titled "Your
cart" with a "Checkout" button straight through. Separately, the drawer was
opening automatically on every successful signed-in add, which is fine for
a single purchase-style cart but wrong for a quotation list built from many
adds across many searches.

## Symptoms
- User report, with a screenshot of the cart/quotation drawer: title read
  "Your cart", not "Your quotation list"; wording throughout still assumed a
  checkout cart.
- User: "that modal shouldnt open on very time a user clicks add to
  quotation" — the drawer opened after every single add, even when the user
  was still browsing for more items.

## Environment Details
- **Server/Host:** storefront (`apps/storefront`), content served by
  `apps/api/apps/content/site_text.py`
- **Services Affected:** quotation list / cart drawer, cart page, Quick
  Order bulk-add
- **Related Components:** `AddToCart.tsx`, `CartDrawer.tsx`, `CartPage.tsx`,
  `QuickOrderPage.tsx`, `site_text.py`
- **Time First Observed:** 2026-12-03, reported by the user after LEC-106/107
  were deployed

## Investigation Steps

### 1. Initial Diagnosis
Grepped `site_text.py`'s `cart.*` block against what LEC-107 actually
changed in its commit — only three keys (`cart.add`, `cart.adding`,
`cart.add_named`) had been touched; everything else (title, breadcrumb,
empty states, clear/remove, summary) was untouched "cart" wording.

### 2. Root Cause Analysis
Checked `AddToCart.tsx`'s `submit()` function: the signed-in path always
called `add.mutate({ skuId, quantity }, { onSuccess: () => openCart() })`,
unconditionally opening the drawer after every add, regardless of whether
the user was adding one item or building a list of twenty.

```bash
grep -rn 'cart\.' apps/api/apps/content/site_text.py
grep -rn '"to cart"\|/to cart/\|Clear cart\|Your cart' apps/storefront/src/features --include="*.test.tsx"
```

### 3. Key Findings
- `quick.add_one` / `quick.add_many` / `quick.sign_in` (Quick Order) were
  never touched by LEC-107, even though they're the same "add to
  cart/quotation" family of copy.
- Several tests (`shop-card.test.tsx`, `quick-order.test.tsx`,
  `cart-page.test.tsx`) asserted the literal old strings, so once the
  wording was fully corrected these tests would have failed — they were
  effectively pinning the incomplete rename in place.
- Quick Order's bulk add (`QuickOrderPage.tsx`) is a different motion from a
  single shop-card add — checking and adding many lines in one deliberate
  action — so it correctly keeps opening the drawer; only the shop card's
  per-item `AddToCart.tsx` needed the behavior change.

## Root Cause
LEC-107's scope was defined as "rename the Add to Cart button," so the
rename only touched the three keys directly on that button and its own
test file. Every other occurrence of "cart" in `site_text.py`, and in Quick
Order's add copy, was out of that literal scope and so never got renamed,
even though it's user-visible in the same flow. Separately, the
"open the drawer on every add" behavior had never been revisited for a
quotation-building flow where adds are frequent and exploratory rather than
one-shot.

## Prevention / Rule
**Guardrail:** when a site_text.py rename PR changes a prefix's purpose
(e.g. "cart" → "quotation"), grep the full key prefix (`cart.*`, in this
case) across `site_text.py` *and* its test assertions before considering
the rename done, not just the keys the triggering ticket named. The
`ui-text-gate.mjs` content gate already catches a hardcoded literal; it
does not catch a renamed concept whose sibling keys still use the old
word, so that check has to be manual at rename time.

This closes the gap because the failure mode here wasn't a missing
site_text key (the gate would have caught that) — it was a key that exists,
passes the gate, and is simply still using pre-rename wording.

## Solution

### Immediate Fix
- Renamed the remaining `cart.*` keys in `site_text.py` to quotation-list
  wording (title, breadcrumb, empty states, clear/remove, summary heading),
  keeping `cart.checkout`/`cart.proceed` as "Checkout"/"Proceed to
  checkout" since the priced checkout/payment flow underneath is unaffected
  by LEC-106/107 — only price *display* was hidden.
- Renamed `quick.add_one`, `quick.add_many`, `quick.sign_in` to quotation
  wording.
- Ran `manage.py export_site_text` to regenerate
  `apps/storefront/src/test/site-text.json`.
- Updated `AddToCart.tsx`: a signed-in add no longer calls `openCart()`;
  the under-button "N in your quotation list" confirmation and the drawer
  link remain the way to check progress. The signed-out path is unchanged
  (still opens the drawer to prompt sign-in, via `requestAdd`).
- Updated every test asserting the old strings or the old open-drawer
  behavior: `shop-card.test.tsx`, `quick-order.test.tsx`,
  `cart-page.test.tsx`.
- Verified via `npm run api:verify` (1208 passed, 96% coverage) and
  `npm run verify` (318 + 11 storefront/api-client tests, lint, types,
  build, secret scan, content/UI-text gates) — all green.

```bash
node scripts/py.mjs manage.py export_site_text
npx vitest run src/features/cart src/features/catalogue/shop-card.test.tsx src/features/quick-order src/features/quote-requests src/features/checkout/checkout.test.tsx
npm run api:verify
npm run verify
```

### Long-term Fix
Shipped as LEC-114 (PR #79): `winston/LEC-114-finish-quotation-wording-rename`.

## Prevention
- [x] Code changes required (this PR)
- [ ] Configuration changes needed
- [ ] Monitoring/alerts to add
- [ ] Documentation to update

## Related Issues
- LEC-106 (hide prices, show banded stock) — #78
- LEC-107 (rename Add to Cart to Add to Quotation) — #77
- LEC-114 (this fix) — #79

## References
- `apps/api/apps/content/site_text.py`
- `apps/storefront/src/features/cart/AddToCart.tsx`

---

**Resolved By:** Claude Code (session with tinomupezeni)
**Time to Resolution:** Same session as report
