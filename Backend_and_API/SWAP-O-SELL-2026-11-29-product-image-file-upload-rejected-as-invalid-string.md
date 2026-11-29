# Product image file uploads always rejected with "Not a valid string"

**Date:** 2026-11-29
**Project:** SWAP-O-SELL
**Environment:** Development (confirmed via API-level test; affects production)
**Severity:** Critical
**Status:** Resolved

## Summary
`ProductCreateSerializer.images` (`backend/modules/listings/serializers.py`)
was declared as `serializers.ListField(child=serializers.CharField())`, but
the storefront (`swappify-social-hub/src/server/Server.tsx`) appends real
`File` objects under that same `images` form-data key whenever the user
picks local image files (as opposed to pasting a URL, which goes under
`images_urls`). Every product-creation request that included an actual
image file — i.e. the normal "upload a photo" flow — was rejected with a
`400` and `"images": {"0": ["Not a valid string."]}`, before the request
ever reached `create()`'s `hasattr(image_data, 'read')` file-handling
branch. Only the URL-string path (`images_urls`) ever worked.

## Symptoms
- A brand-new API-level test posting a real `SimpleUploadedFile` under
  `images` to `POST /api/listings/` returned `400` with
  `{"images": {"0": ["Not a valid string."]}}` instead of `201`.

## Environment Details
- **Server/Host:** local dev (confirmed via test; same code path runs in
  production, so this affects every real deploy)
- **Services Affected:** product creation with uploaded image files
  (`POST /api/listings/`)
- **Related Components:** `modules/listings/serializers.py:ProductCreateSerializer`,
  `swappify-social-hub/src/server/Server.tsx`

## Investigation Steps

### 1. Initial Diagnosis
Writing an API-level test for the image-processing hardening pass (see
`reports/SWAP-O-SELL-2026-11-29-image-processing-hardening.md`) — posting
a real uploaded JPEG through the actual product-creation endpoint, rather
than calling `process_product_image()` directly — immediately failed with
a 400 before the image pipeline was ever reached.

### 2. Root Cause Analysis
```bash
grep -n "images = serializers.ListField" backend/modules/listings/serializers.py
grep -n "formData.append(\"images\"" swappify-social-hub/src/server/Server.tsx
```
`CharField.to_internal_value()` runs on every list item regardless of
type; passed an `InMemoryUploadedFile`, it raises "Not a valid string"
before `create()` is ever called. The `hasattr(image_data, 'read')` branch
in `create()` was dead code for this field — it could only ever be
reached via `images_urls`, which is declared the same way but is meant to
carry URL strings, not files.

### 3. Key Findings
- `images_urls` (string URLs) worked correctly the whole time — this is
  why the bug went unnoticed: any test or manual check using a URL string
  passed.
- `ProductUpdateSerializer` has no file-upload field at all (only
  `images_urls`), so it isn't affected by this bug — out of scope here.

## Root Cause
A field meant to carry uploaded files was typed as `CharField`, matching
its sibling field (`images_urls`, meant for URL strings) instead of the
actual data the frontend sends for it.

## Prevention / Rule
**Guardrail:** an API-level test for every file-upload endpoint that
posts an actual `SimpleUploadedFile`/`InMemoryUploadedFile` through the
real view, not just a unit test of the downstream processing function.
A unit test of `process_product_image()` alone (as added in the
image-processing hardening pass) could never have caught this — the
bug was entirely in serializer field typing, one layer above it.

## Solution

### Immediate Fix
```python
images = serializers.ListField(
    child=serializers.FileField(),  # was CharField()
    required=False,
    write_only=True
)
```

### Long-term Fix
Covered by the guardrail above — `modules/listings/test_image_upload_api.py`
now asserts a real multipart file upload returns 201 with a populated
`thumbnail_url`.

## Prevention
- [x] Code changes required (field type fixed)
- [x] Regression test added (`modules/listings/test_image_upload_api.py`)

## Related Issues
- Found while completing API-level verification requested as a follow-up
  to `reports/SWAP-O-SELL-2026-11-29-image-processing-hardening.md`.
- Companion bug, same investigation session:
  [[SWAP-O-SELL-2026-11-29-attachment-only-messages-rejected-content-required]]

## References
- `backend/modules/listings/serializers.py`
- `backend/modules/listings/test_image_upload_api.py`
- `swappify-social-hub/src/server/Server.tsx`

---

**Resolved By:** tinomupezeni (with Claude Sonnet 5)
**Time to Resolution:** ~20 minutes
