# Django Admin static files returning 404 in production and staging (no WhiteNoise or nginx alias)

**Date:** 2026-12-26
**Project:** TESC (ScalarEye)
**Environment:** Production & Staging (`tesc-prod`, `blue` and `green` containers)
**Severity:** Medium
**Status:** Resolved (on staging `green` at `1af0fd1`; pending cutover to `blue`)

## Summary
Django Admin stylesheets (`/static/admin/tesc_admin.css`, `/static/admin/css/base.css`) returned `404 Not Found` on both `tesc-staging.zchpc.ac.zw` and `tesc.zchpc.ac.zw` even though `backend/Dockerfile` ran `python manage.py collectstatic --noinput` (`164 static files copied to '/app/staticfiles'`). Additionally, adding `whitenoise` directly to `backend/requirements.txt` invalidated the base Docker pip layer cache on `tesc-prod`'s slow PyPI link (~12–22 kB/s), causing a full rebuild timeout. Resolved by serving collected static files via WhiteNoise (`CompressedStaticFilesStorage`), setting a leading slash on `STATIC_URL = "/static/"`, and isolating incremental Python packages in `backend/requirements-addons.txt`.

## Symptoms
- `GET https://tesc-staging.zchpc.ac.zw/static/admin/tesc_admin.css` returned `404`.
- `GET https://tesc.zchpc.ac.zw/static/admin/tesc_admin.css` returned `404`.
- Django Admin and `/admin/operations/` rendered unstyled HTML (default browser styles only) when accessed through nginx → Gunicorn.
- First rebuild attempt (`0c24a0b`) stalled downloading `django-5.2.8` (8.3 MB) at 12–22 kB/s after modifying `backend/requirements.txt`.

## Environment Details
- **Server/Host:** `tesc-prod` (`10.50.200.35`, `/home/user/Documents/TESC-main`)
- **Services Affected:** `backend-green`, `backend-blue`, `celery-worker-green`, `tesc-main-nginx-1`
- **Related Components:** `backend/core/settings.py`, `backend/Dockerfile`, `backend/requirements.txt`, `backend/requirements-addons.txt`, `backend/users/static/admin/tesc_admin.css`
- **Time First Observed:** 2026-12-26 (during IT Operations Dashboard live staging verification at `625fbfa`)

## Investigation Steps

### 1. Initial Diagnosis
Checked HTTP status codes for `/static/admin/tesc_admin.css` and Django Admin built-in CSS on staging and production after enabling `/admin/` and `/static/` proxy routes on `tesc-staging.zchpc.ac.zw`. Both returned `404` while `/admin/` returned `302`.

### 2. Root Cause Analysis
Inspected `backend/core/settings.py`, `backend/requirements.txt`, `backend/Dockerfile`, and `docker-compose.bluegreen.yml`.

```bash
curl -sS -o /dev/null -w '%{http_code}\n' https://tesc-staging.zchpc.ac.zw/static/admin/tesc_admin.css
# 404
```

### 3. Key Findings
- `backend/core/settings.py` configured `STATIC_URL = "static/"` (missing leading slash) and `STATIC_ROOT = os.path.join(BASE_DIR, 'staticfiles')`.
- `backend/Dockerfile` ran `collectstatic --noinput` into `/app/staticfiles`, **but** neither WhiteNoise middleware nor a shared nginx `/static/` alias volume existed, and Gunicorn does not serve `STATIC_ROOT` when `DEBUG` handling isn't mounted for staticfiles.
- `backend/templates/admin/base_site.html` also carried ~550 lines of legacy inline `<style>` rules (`zest-*` / `cg-*` e-commerce styling) conflicting with `backend/users/static/admin/tesc_admin.css` (1,622 lines of legacy CSS).
- Modifying `backend/requirements.txt` directly invalidated the cached `RUN pip install --no-cache-dir -r requirements.txt` Docker layer for both `backend-green` and `celery-worker-green`, forcing a full re-download over `tesc-prod`'s ~12–22 kB/s PyPI connection.

## Root Cause
1. No static-file serving layer (WhiteNoise or nginx alias volume) was configured in front of or inside Gunicorn to serve `STATIC_ROOT` (`/app/staticfiles`), and `STATIC_URL` lacked a leading slash (`"static/"` instead of `"/static/"`).
2. A single monolithic `requirements.txt` caused small incremental dependency additions to bust the heavy base Docker pip cache on a bandwidth-constrained production host.

## Prevention / Rule
**Guardrail:** Every blue/green staging verification must include an explicit external HTTP round-trip assertion (`200 OK` + `content-type: text/css`) for `/static/admin/tesc_admin.css` and `/static/admin/css/base.css`, and incremental backend packages must be added via `backend/requirements-addons.txt` (layered after `requirements.txt` in `backend/Dockerfile`) rather than mutating the cached base layer during hotfixes.

Checking served static assets through the reverse proxy (not only HTML `200`/`302` responses) immediately catches missing static-file serving middleware/aliases before promotion.

## Solution

### Immediate Fix
1. Configured WhiteNoise in `backend/core/settings.py` (`0c24a0b`):
   - Inserted `"whitenoise.middleware.WhiteNoiseMiddleware"` immediately after `"django.middleware.security.SecurityMiddleware"`.
   - Updated `STATIC_URL = "/static/"`.
   - Added `STORAGES` with `whitenoise.storage.CompressedStaticFilesStorage`.
2. Replaced legacy CSS and removed ~550 lines of inline `<style>` rules across `backend/users/static/admin/tesc_admin.css`, `backend/templates/admin/base_site.html`, and `backend/users/templates/admin/operations_dashboard.html` with the Institutional Editorial design system (`Fraunces` + `Inter`, `#FAF9F6` canvas, `#1B3B6F` TESC Navy, `#0F1D33` sidebar, `#B8862D` ochre accent).
3. Layered `whitenoise>=6.6,<7.0` in `backend/requirements-addons.txt` (`1af0fd1`), reverted `backend/requirements.txt` to match `625fbfa` byte-for-byte, and updated `backend/Dockerfile` to copy/install `requirements-addons.txt` after the cached base `requirements.txt` layer.
4. Deployed `1af0fd1` to idle `green` via `MIGRATION_BASE_SHA=625fbfa bash scripts/bluegreen-deploy.sh` (`1m41s`, base layer `CACHED`, `whitenoise-6.12.0` 20 kB downloaded in 10.9s, `164` static files collected + `154` compressed, `expand/contract gate passed`).

```bash
# Live staging verification (all passed)
curl -sS -D - -o /tmp/tesc_css_check.css https://tesc-staging.zchpc.ac.zw/static/admin/tesc_admin.css | head -n 10
# HTTP/2 200, content-type: text/css; charset="utf-8", content-length: 39980
curl -sS -o /dev/null -w '%{http_code}\n' https://tesc-staging.zchpc.ac.zw/static/admin/css/base.css
# 200
```

### Long-term Fix
- Fold `requirements-addons.txt` into `requirements.txt` during a planned maintenance window or mirror/cache Python wheels on `tesc-prod` using BuildKit cache mounts.
- Cut over `green` (`1af0fd1`) to production `blue` once staging sign-off is approved so `tesc.zchpc.ac.zw/static/admin/...` also serves `200 OK`.

## Prevention
- [x] `WhiteNoiseMiddleware` + `CompressedStaticFilesStorage` + `STATIC_URL = "/static/"` configured.
- [x] `requirements-addons.txt` layer added to `backend/Dockerfile` to preserve base pip cache.
- [ ] Promote `green` (`1af0fd1`) to production when approved (currently `active_color=blue` remains untouched at `fb2ad45`).
- [ ] Fix pre-existing `test_authenticated_admin_has_sidebar_navigation` mismatch (`cg-nav` / `"Administration navigation"` in `users/tests.py` vs `#sc-sidebar` in `base_site.html`).

## Related Issues
- `Project_Memory/TESC/MAIN.md`

## References
- TESC commits: `0c24a0b` (WhiteNoise + Institutional Editorial Django Admin redesign), `1af0fd1` (`requirements-addons.txt` Docker layer cache fix).
- WhiteNoise docs: https://whitenoise.readthedocs.io/en/stable/django.html

---

**Resolved By:** Antigravity (paired with user)
**Time to Resolution:** ~15 minutes (including Docker cache fix and live verification)
