# Hand-authored indexes across four models were never mirrored into Meta.indexes

**Date:** 2026-11-29
**Project:** SWAP-O-SELL
**Environment:** Development
**Severity:** Low
**Status:** Resolved

## Summary
Five database indexes (`swapapp_prod_status_cat`, `swapapp_prod_stock` on
`Product`; `ord_buyer_status`, `ord_seller_status` on `Order`;
`exp_hyp_created` on `ExperimentEvent`; `payout_seller_status` on
`Payout`) were created by hand-authored migrations (`0004_product_indexes`,
`0005_hot_indexes`, `0006_payout`) in the original "Publish Swap-O-Sell
marketplace platform" commit, but the indexes were never added to their
models' `Meta.indexes`. Since Django's migration autodetector compares the
migration-derived state against the live model code (not just the
migration graph), every `makemigrations` run proposed dropping all five —
a one-line oversight that, if run unattended, would have silently deleted
indexes backing hot listing-browse and order-lookup query paths.

## Symptoms
- `python manage.py makemigrations --check --dry-run` proposed
  `RemoveIndex` operations for all five indexes, plus an unrelated
  `RenameIndex` for `ProductNotification`'s auto-named index (a
  deterministic-hash artifact, not drift — see Key Findings).

## Environment Details
- **Server/Host:** local dev (SQLite)
- **Services Affected:** none at runtime (indexes still existed in any
  already-migrated database) — this was a model/migration-state
  inconsistency, not a live schema problem, until someone ran
  `makemigrations` and applied the result.
- **Related Components:** `swapapp.Product`, `modules.listings.Order`,
  `modules.listings.ExperimentEvent`, `modules.listings.Payout`

## Investigation Steps

### 1. Initial Diagnosis
`makemigrations --check --dry-run` proposed dropping indexes that were
clearly deliberate ("Phase 5: indexes for hot listing-browse paths" /
"Phase 5: indexes for hot filter paths" migration comments).

### 2. Root Cause Analysis
```bash
git log -S "swapapp_prod_status_cat" --oneline -p -- backend/swapapp/
git log -S "exp_hyp_created" --oneline -p -- backend/modules/listings/
```
Each index name appears in exactly one commit — the migration that
created it — and never again. None of the four models declared a
matching `Meta.indexes` entry. This rules out "intentionally removed
later": the indexes were simply never written into the model source in
the first place, only into the migration.

### 3. Key Findings
- The `ProductNotification` index rename
  (`modules_lis_recipie_5f4e0c_idx` → `...0721f3_idx`) is a different,
  benign phenomenon: that model's `Meta.indexes` already existed and
  matched; the hash Django computes for an auto-named index apparently
  changed between the Django version that generated the original
  migration and the current one. Accepted via a `RenameIndex` migration —
  not a removal, no action needed beyond that.

## Root Cause
When the original migrations added these five indexes by hand (rather
than via `makemigrations` from a model change), the author didn't also
add the corresponding `Meta.indexes` entries to the model source — so the
migration graph and the live model definitions disagreed from the start.

## Prevention / Rule
**Guardrail:** the same CI step as the companion
[[SWAP-O-SELL-2026-11-29-productimage-thumbnail-url-missing-migration]]
entry — `python manage.py makemigrations --check --dry-run` in CI — also
catches this class of bug (a hand-written migration whose index isn't
mirrored in the model), not just a model change missing its migration.
One guardrail, both directions of drift.

## Solution

### Immediate Fix
Added the matching `Meta.indexes` entries to all four models
(`swapapp/models.py: Product`, `modules/listings/models.py: Order,
ExperimentEvent, Payout`), using the exact field lists and names from the
original migrations so no new migration was needed for them. Generated
one migration to accept the unrelated `ProductNotification` index rename.

```bash
python manage.py makemigrations --check --dry-run   # confirms: No changes detected
```

### Long-term Fix
CI guardrail above prevents recurrence in either direction (model without
migration, or migration without matching model state).

## Prevention
- [x] Code changes required (Meta.indexes restored on 4 models)
- [ ] CI check to add (`makemigrations --check`, shared with the
      companion entry above)

## Related Issues
- [[SWAP-O-SELL-2026-11-29-productimage-thumbnail-url-missing-migration]]
  — found together while verifying the image-processing hardening report.

## References
- `backend/swapapp/models.py`
- `backend/modules/listings/models.py`
- `backend/modules/listings/migrations/0010_sync_productnotification_index_hash.py`
- `backend/swapapp/migrations/0004_product_indexes.py`
- `backend/modules/listings/migrations/0005_hot_indexes.py`
- `backend/modules/listings/migrations/0006_payout.py`

---

**Resolved By:** tinomupezeni (with Claude Sonnet 5)
**Time to Resolution:** ~20 minutes
