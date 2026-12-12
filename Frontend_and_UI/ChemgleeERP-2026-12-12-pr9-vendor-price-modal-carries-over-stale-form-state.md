# "New Vendor Price" Modal Carries Over Previous Entry's Field Values

**Date:** 2026-12-12
**Project:** ChemgleeERP
**Environment:** Development (pre-merge code review, PR #9)
**Severity:** Medium
**Status:** Resolved

## Summary
`NewVendorPriceModal` (`frontend/src/modules/purchasing/pages/VendorPriceListPage.tsx`) is always mounted (`open={creating}` on an unconditionally rendered component, unlike other new-record modals that mount conditionally). Its `close()` handler only called `create.reset()` and `onClose()`, never resetting the local `form` state, so reopening it for a new entry showed the previous vendor/product/price/dates.

## Symptoms
- User opens "New vendor price", fills in vendor/product/price/dates, then cancels or saves and reopens for a different vendor or product: every field is still populated from the last entry instead of defaulting to blank.
- Risk of an accidental duplicate or wrong-value submission if the user doesn't notice the stale values.

## Environment Details
- **Related Components:** `frontend/src/modules/purchasing/pages/VendorPriceListPage.tsx` (`NewVendorPriceModal`)
- **Time First Observed:** 2026-12-12, during `/code-review high` of PR #9

## Investigation Steps

### 1. Initial Diagnosis
Compared `NewVendorPriceModal`'s `close()` against sibling always-mounted modals added in the same PR (`NewExpenseBillModal`, `NewLandedCostModal`), which do reset their local form state on close.

### 2. Root Cause Analysis
`close()` reset the mutation (`create.reset()`) but never called `setForm(...)` back to a blank initial value — an omission unique to this one modal among its siblings.

## Root Cause
Inconsistent close-handler implementation across modals sharing the same "always mounted" pattern; one modal's `close()` was written without the form reset the others already had.

## Prevention / Rule
**Guardrail:** Any modal that stays mounted across open/close cycles (as opposed to unmounting, which would naturally reset `useState`) must reset every piece of its own local state in the same handler that resets the mutation — a code-review checklist item: "always-mounted modal's close handler resets form state, not just the mutation."

## Solution

### Immediate Fix
```tsx
const blank = { vendor_id: '', product_id: '', unit_price: '', uom: '', currency: 'USD' as 'USD' | 'ZWG', min_quantity: '0',
  date_from: '', date_to: '', lead_time_days: '0', vendor_product_code: '' };
const [form, setForm] = useState(blank);
...
const close = () => {
  create.reset();
  setForm(blank);
  onClose();
};
```

### Long-term Fix
No automated UI test exists for this flow yet; verified by `npm run typecheck`, `npm run lint`, `npm run build` all passing.

## Prevention
- [x] Code changes applied
- [ ] UI regression test (follow-up, not yet added)

## Related Issues
- Reviewed and fixed as part of PR #9 (`ChemgleeERP` `experimental`, commit `24acd2c`).

## References
- `ChemgleeERP` commit `24acd2c` (`experimental`, merged to `main` via PR #9)

---

**Resolved By:** Claude Sonnet 5 (code review + fix)
**Time to Resolution:** ~5 minutes
