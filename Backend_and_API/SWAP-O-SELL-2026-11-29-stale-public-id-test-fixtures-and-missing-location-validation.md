# Stale integer-ID test fixtures and a missing partial-location 400 check

**Date:** 2026-11-29
**Project:** SWAP-O-SELL
**Environment:** Development / CI
**Severity:** Medium
**Status:** Resolved

## Summary
Four tests in `modules.listings` had been failing on every single CI run
for an unknown length of time (confirmed, per `Project_Memory/SWAP-O-SELL/MAIN.md`,
to predate the public-ID/UUID migration) — but they were never actually
investigated for fixability; they were only ever logged as "known
broken, not yet fixed." Since the new mywealth-vm CD pipeline's `deploy`
job depends on the `backend` CI job passing (`needs: [backend, ...]`),
these 4 failures meant **the CD pipeline could never run at all**,
forcing an actual investigation instead of continuing to defer it.

## Symptoms
- `TrustHardeningTests.test_full_order_lifecycle_with_otp` /
  `test_fee_tiers_snapshot_on_create`: `404 != 201`, `"Product not found"`.
- `TrustHardeningTests.test_stock_confirm_seller_only`: `404 != 403`.
- `ListingSearchTests.test_home_sections_validate_partial_location`:
  `200 != 400`.

## Environment Details
- **Server/Host:** GitHub Actions CI
- **Services Affected:** none in production (these were test-only bugs,
  except the 4th one — see Root Cause) — but blocked all CD entirely
- **Related Components:** `modules/listings/tests.py`, `modules/listings/views.py`

## Investigation Steps

### 1. Initial Diagnosis
Three of the four failures all showed the identical symptom shape
(`404`, "Product not found" or a URL-pattern mismatch), suggesting one
shared root cause rather than three independent application bugs.

### 2. Root Cause Analysis
```bash
grep -n "product_id.*\.id\b\|p\.id" backend/modules/listings/tests.py
grep -n "Product.objects.get(public_id=" backend/modules/listings/views.py
```
The three tests posted/interpolated `Product.id` (the internal integer
PK) where the API has required `Product.public_id` (a UUID) ever since
an earlier migration — `orders()` does
`Product.objects.get(public_id=request.data.get('product_id'))`, and the
`confirm-stock` URL pattern is `<uuid:product_id>/confirm-stock/`, so an
integer either matches nothing or fails to match the URL converter at
all.

The 4th failure was genuinely different: `home_sections()` only
validated `lat`/`lng` when **both** were present
(`if raw_lat is not None and raw_lng is not None`), so a request with
just `lat` silently skipped validation entirely and returned `200`
instead of the test's expected `400` — a real, separate application bug,
not test staleness.

## Root Cause
The 3 test-fixture bugs: nobody updated these specific test call sites
when the public-ID migration landed elsewhere in the codebase. The 4th:
the `home_sections` validation only ever handled the "both present" and
"both absent" cases, missing the "exactly one present" case outright.

## Prevention / Rule
**Guardrail:** "known broken, not yet fixed" is not a terminal state —
re-investigate pre-existing failing tests whenever something new
depends on the suite passing (here: a CD pipeline gate), rather than
continuing to carry them as accepted debt indefinitely. In this case,
3 of 4 turned out to be trivial fixes once actually looked at.

## Solution

### Immediate Fix
- `modules/listings/tests.py`: replaced `p.id` with `p.public_id` in the
  3 affected call sites (`orders/` POST body, `confirm-stock/` URL path).
- `modules/listings/views.py::home_sections`: added
  `if (raw_lat is None) != (raw_lng is None): return 400` ahead of the
  existing "both present" branch.

Full suite: 39 tests, 0 failures (1 skipped: Postgres-only trigram test
under SQLite, expected).

### Long-term Fix
None needed beyond the fix itself; the CI job now actually gates on a
genuinely passing suite.

## Prevention
- [x] Code changes required (both fixed)
- [x] This directly unblocks CD — see `reports/SWAP-O-SELL-2026-11-29-mywealth-vm-cd-pipeline.md`

## Related Issues
- Supersedes the "known broken, not yet fixed" note previously in
  `Project_Memory/SWAP-O-SELL/MAIN.md` (now updated to reflect this fix).

## References
- `backend/modules/listings/tests.py`
- `backend/modules/listings/views.py`
- Commit `2c8651b`

---

**Resolved By:** tinomupezeni (with Claude Sonnet 5)
**Time to Resolution:** ~20 minutes
