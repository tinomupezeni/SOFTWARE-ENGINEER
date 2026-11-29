# Image processing pipeline (`modules/utils/image_processing.py`)

Replaces the deleted Bytescale client. All product images and chat image
attachments flow through this module before being stored via Django's
`default_storage` (MinIO-backed in dev/prod) and served back through
`/api/media/<key>` (the bucket is private — this view is the only path
browsers use to reach them).

## Call contract (unchanged across the 2026-11-29 hardening pass)
- `process_product_image(image_file)` → `(full_key, thumbnail_key)`
- `process_attachment_image(image_file)` → `key`
- `media_url_for_key(key)` → absolute URL
- Both `process_*` functions raise `ValueError` on any validation failure.
  Callers (`modules/listings/serializers.py::store_product_image`,
  `modules/messaging/serializers.py::upload_attachment`) already catch
  broad `Exception` and degrade to "skip this image" (`None`/no
  attachment URL) rather than failing the whole request — this is the
  existing, deliberately preserved contract. There is no project-specific
  validation exception class; `ValueError` was the right choice precisely
  because it fits that existing broad catch.

## Pipeline, in order
1. **Byte-size cap** (before any decode): 10 MB product / 8 MB attachment.
2. **Pre-decode probe**: open, check `format` ∈ {JPEG, PNG, WEBP, GIF} and
   `width`/`height` ≤ 8000px, then `img.verify()`. `Image.MAX_IMAGE_PIXELS`
   is set to 25MP module-wide as a decompression-bomb guard
   (`Image.DecompressionBombError` is caught and re-raised as
   `ValueError`). The file handle must be reopened after `verify()`
   invalidates it.
3. **Animated check**: `is_animated` + `n_frames > 1`. Product images
   reject animation outright. Attachments preserve it, capped at 60 frames
   / 600px bounding box (`_encode_animated_webp`); excess frames are
   silently truncated, not rejected.
4. **Per-frame prep** (`_prepare_frame`): `exif_transpose` → alpha-aware
   mode normalization (`RGBA` only kept when real transparency exists;
   otherwise `RGB`) → `thumbnail()` resize. Nothing from `img.info`/EXIF is
   passed back into `save()`, so output WebP carries no EXIF/GPS/XMP.
5. **Flat-graphic quality bump**: `getcolors()` on a 128×128 downsample
   detects screenshot/logo-like images and adds +6 quality (capped at 95),
   since those compress far more cheaply than photos.
6. **Size-bounded encode** (`_encode_webp_bounded`): quality steps down by
   8 to a floor of 60, then — if still over the byte target — iteratively
   downscales by 0.85x (up to 6 passes, floor 64px dimension) at the floor
   quality. Product `method=6` (optimize for read-heavy, encode-once
   assets); attachments `method=4` (favor upload latency).
7. Store under the **unchanged** key scheme: `products/full/<uuid>.webp`,
   `products/thumbnail/<uuid>.webp`, `messaging/attachments/<uuid>.webp`.

## Known non-obvious gotchas
- `img.verify()` consumes the file object — you must reopen it to get a
  usable `Image` for pixel access. Easy to silently get a "no data" image
  if you forget this.
- The downscale retry loop exists because a *single* downscale pass proved
  insufficient for genuinely high-entropy (non-photographic-noise) images
  during testing — it needs to be iterative with a hard pass cap, not a
  one-shot "try once more."
- Targets are soft, not guaranteed: a sufficiently adversarial/incompressible
  image can still exceed `FULL_SIZE_TARGET_BYTES`/`THUMBNAIL_SIZE_TARGET_BYTES`
  once the dimension floor (64px) is hit — there's no hard byte ceiling.

## Tests
`modules/utils/tests.py` — mocks `default_storage` with an in-memory
`FakeStorage` so tests never touch real MinIO/S3. Covers EXIF orientation +
metadata stripping, alpha vs. RGB conversion, all three rejection paths
(oversized bytes/dimensions/unsupported format), decompression bomb
rejection, animated GIF handling (both branches), and the size-fallback
loop under a high-entropy fixture.

## Related
- Bug log: `Database_and_State/SWAP-O-SELL-2026-11-29-productimage-thumbnail-url-missing-migration.md`
  (found while verifying regressions — unrelated missing migration for
  `ProductImage.thumbnail_url`, now fixed)
- Report: `reports/SWAP-O-SELL-2026-11-29-image-processing-hardening.md`
