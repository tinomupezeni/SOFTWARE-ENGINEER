# Harden and optimize the MinIO/Pillow image-processing pipeline

**Date:** 2026-11-29
**Project:** SWAP-O-SELL
**Type:** Refactor / Security hardening
**Status:** Completed

## Summary
`backend/modules/utils/image_processing.py` (added earlier this cycle as
part of the Bytescale → self-hosted MinIO image pipeline migration) was a
minimal first pass: a fixed-quality WebP re-encode with no input
validation. This pass added pre-decode security guards, EXIF/metadata
stripping with correct alpha handling, animated-image support, and a
size-bounded adaptive compression retry loop, backed by a new unit test
suite — without changing the module's public function signatures, storage
key format, or output paths.

## Context / Trigger
User asked to take the image-compression algorithm further and harden it
for production, per a detailed implementation spec (security/input
validation, animated image handling, metadata stripping, adaptive
compression with a size-bounded retry).

## Scope
**Included:** `modules/utils/image_processing.py` internals only — the
pre-decode validation, encoding, and compression logic used by
`process_product_image` and `process_attachment_image`.
**Excluded:** `modules/listings/serializers.py` and
`modules/messaging/serializers.py` (callers) were deliberately left
unchanged — they already catch broad `Exception` and treat a raised error
as "skip this image", which is the existing contract this change
preserves. No AVIF support, no new dependencies beyond Pillow, no change
to storage directory layout.

## Method
Read the existing module and its two callers first to confirm the call
contract (return shapes, exception handling) before changing anything.
Checked neighboring modules for an existing domain validation-error class
before deciding to raise plain `ValueError` (none existed). Verified no
custom error class convention was being bypassed.

## Decisions & Findings
- **Validation error type:** no project-specific validation exception
  class exists near this module, so `ValueError` is used, consistent with
  the callers' existing `except Exception` handling (confirmed by reading
  `store_product_image` / `upload_attachment`).
- **Decompression bomb guard:** `Image.MAX_IMAGE_PIXELS = 25_000_000` set
  at module level, plus an explicit `Image.DecompressionBombError` catch
  around both the initial probe-open and verified reopen.
- **Byte-size caps:** 10 MB (product), 8 MB (attachment), checked before
  any decode via `seek(0, 2)` / `tell()`.
- **Format/dimension pre-checks:** `img.format` restricted to
  JPEG/PNG/WEBP/GIF; `img.width`/`img.height` capped at 8000px — checked
  before `img.verify()` to reject cheaply.
- **Alpha handling:** preserves `RGBA` only when real transparency exists
  (`mode in RGBA/LA/PA` or `"transparency" in img.info`); otherwise
  converts to `RGB` to avoid carrying an unnecessary alpha channel.
- **Metadata stripping:** EXIF is applied via `exif_transpose` (bakes
  orientation into pixel order) and then never passed back into
  `img.save()` — WebP output carries no EXIF/GPS/XMP.
- **Animated images:** product images reject animation outright (business
  rule: a product photo shouldn't be a GIF). Chat attachments preserve
  animation via `save_all=True`, capped at `ANIMATED_MAX_FRAMES=60` frames
  and a 600px bounding box; excess frames are silently truncated rather
  than rejected, since a truncated animation is still useful in chat.
- **Content-aware quality:** a cheap flat-graphic heuristic (`getcolors`
  on a 128×128 downsample) bumps quality for screenshot/logo-like images,
  since they compress losslessly-ish and the fixed q75/q82 was leaving
  easy wins on the table for that image class.
- **Size-bounded compression:** `method=6` for product variants
  (higher-effort encode since they're read far more than written),
  `method=4` for attachments (favor upload latency). A retry loop first
  steps quality down in increments of 8 to a floor of q60, then — if still
  over budget — iteratively downscales by 0.85x (up to 6 passes, floor
  64px) rather than a single downscale attempt, since a single pass proved
  insufficient for genuinely high-entropy images in testing.

## Changes Made
- Rewrote `backend/modules/utils/image_processing.py` (kept under 350
  lines; signatures and storage key format/paths unchanged).
- Added `backend/modules/utils/tests.py` — 11 new unit tests covering EXIF
  orientation + metadata stripping, alpha preservation vs. RGB conversion,
  oversized-byte/-dimension/unsupported-format/decompression-bomb
  rejection, animated GIF handling (rejected for products, preserved and
  frame-capped for attachments), and the size-bounded compression
  fallback on a high-entropy image.
- Added `backend/swapapp/migrations/0010_productimage_thumbnail_url.py`
  (see linked bug-log entry — unrelated pre-existing gap found while
  verifying regressions).

## Verification
- `python manage.py test modules.utils` — 11/11 pass.
- `python manage.py test` (full backend suite) — 34 tests; 4 failures
  remain, all confirmed pre-existing via `git stash` (unrelated to this
  change or to the migration fix) — `TrustHardeningTests` (3) and
  `test_home_sections_validate_partial_location`, already noted in
  `Project_Memory/SWAP-O-SELL/MAIN.md` as known-broken, predating this
  session.

## Follow-ups / Deferred
- CI guardrail for `makemigrations --check` (see linked bug-log entry).
- Separate investigation into the unrelated `swapapp_prod_status_cat` /
  `swapapp_prod_stock` index drift surfaced by `makemigrations` during
  this session (not touched here).
- No AVIF/next-gen format support added — out of scope per the task spec.

## References
- `Database_and_State/SWAP-O-SELL-2026-11-29-productimage-thumbnail-url-missing-migration.md`
- `backend/modules/utils/image_processing.py`
- `backend/modules/utils/tests.py`

---

**Completed By:** tinomupezeni (with Claude Sonnet 5)
**Duration:** ~1 session
