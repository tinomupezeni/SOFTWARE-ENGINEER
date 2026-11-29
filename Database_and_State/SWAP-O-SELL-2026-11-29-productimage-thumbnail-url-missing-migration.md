# ProductImage.thumbnail_url field added without a migration

**Date:** 2026-11-29
**Project:** SWAP-O-SELL
**Environment:** Development
**Severity:** Medium
**Status:** Resolved

## Summary
`backend/swapapp/models.py` had a `thumbnail_url` field added to
`ProductImage` as part of the in-progress Bytescale → MinIO image-pipeline
migration, but no corresponding migration file was committed alongside it.
Any environment not re-running `makemigrations` manually was left with a
schema mismatch.

## Symptoms
- `python manage.py test` failed across `modules.listings` with
  `django.db.utils.OperationalError: no such column: swapapp_productimage.thumbnail_url`
  on every code path that serialized a `ProductImage` (search, product
  create/detail, order lifecycle tests).

## Environment Details
- **Server/Host:** local dev (SQLite)
- **Services Affected:** `modules.listings` product creation/search,
  `modules.messaging` image attachments indirectly (same model family)
- **Related Components:** `swapapp.ProductImage`, `modules/utils/image_processing.py`
- **Time First Observed:** running the backend test suite while hardening
  `modules/utils/image_processing.py`

## Investigation Steps

### 1. Initial Diagnosis
Ran `python manage.py test` and saw `OperationalError: no such column`
pointing at a field (`thumbnail_url`) that exists in `models.py` but wasn't
in the test DB schema.

### 2. Root Cause Analysis
```bash
grep -n "thumbnail_url" swapapp/models.py
grep -rln "thumbnail_url" swapapp/migrations/
```
The field exists in the model but no migration referenced it — confirming
the migration was never generated when the field was added.

### 3. Key Findings
- `makemigrations` also wanted to drop two pre-existing indexes
  (`swapapp_prod_status_cat`, `swapapp_prod_stock`) that aren't declared in
  `Product.Meta.indexes` — unrelated drift, left untouched and NOT rolled
  into this migration; resolved separately, see
  [[SWAP-O-SELL-2026-11-29-orphaned-indexes-missing-from-model-meta]].

## Root Cause
A model field was hand-edited without running `makemigrations` before the
change was left uncommitted.

## Prevention / Rule
**Guardrail:** add a CI step (`python manage.py makemigrations --check
--dry-run`) that fails the build whenever model state and migrations
diverge.
This catches exactly this class of bug — an edited model with no matching
migration — before it reaches a shared branch, instead of surfacing as a
runtime `OperationalError` in whichever environment runs the stale schema
first.

## Solution

### Immediate Fix
Generated a minimal, hand-trimmed migration containing only the
`AddField` operation (the auto-generated one also tried to drop the two
unrelated indexes, which was deliberately excluded):

```bash
python manage.py makemigrations swapapp
# then trimmed to just the AddField and renamed
```
→ `swapapp/migrations/0010_productimage_thumbnail_url.py`

### Long-term Fix
Add the CI guardrail above. The `swapapp_prod_status_cat` /
`swapapp_prod_stock` index drift noted during investigation was resolved
separately — see
[[SWAP-O-SELL-2026-11-29-orphaned-indexes-missing-from-model-meta]].

## Prevention
- [x] Code changes required (migration added)
- [ ] CI check to add (`makemigrations --check`)
- [x] Investigate unrelated index drift separately (done, see linked entry)

## Related Issues
- Found while verifying zero regressions for the image-processing
  hardening report: see `reports/SWAP-O-SELL-2026-11-29-image-processing-hardening.md`

## References
- `backend/swapapp/models.py`
- `backend/swapapp/migrations/0010_productimage_thumbnail_url.py`

---

**Resolved By:** tinomupezeni (with Claude Sonnet 5)
**Time to Resolution:** ~10 minutes
