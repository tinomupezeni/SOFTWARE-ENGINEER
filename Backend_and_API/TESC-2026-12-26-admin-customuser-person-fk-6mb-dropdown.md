# Django Admin `CustomUser` change page rendered 6.3 MB HTML (~31s) and loaded theme CSS before Django stylesheets

**Date:** 2026-12-26
**Project:** TESC (ScalarEye)
**Environment:** Production & Staging (`tesc-prod`, Django Admin)
**Severity:** High
**Status:** Resolved (on staging `green` at `c6cd517`; pending cutover to `blue`)

## Summary
Opening `/admin/users/customuser/<id>/change/` rendered **6,338,260 bytes (6.3 MB)** of HTML and took ~31 seconds because `CustomUserAdmin` rendered the `person` foreign key (`users.Person`, ~118,000 rows) as a standard `<select>` dropdown containing every row in the database. In parallel, `base_site.html` loaded `tesc_admin.css` in `{% block extrastyle %}` **before** Django's `changelists.css`, `forms.css`, and `responsive.css`, letting Django defaults override the Institutional Editorial theme across all changelists and add/change forms.

## Symptoms
- `/admin/users/customuser/5/change/` returned `6,338,260` bytes of HTML (browser freeze / slow load).
- `/admin/users/customuser/` and `/admin/users/customuser/add/` rendered plain default Django HTML/CSS styling despite `tesc_admin.css` returning `200 OK`.
- Role/status badges (`.sc-badge-green`, `.sc-badge-blue`, `.sc-badge-muted`) in `users/admin.py` were unstyled.

## Environment Details
- **Server/Host:** `tesc-prod` (`10.50.200.35`, `backend-green`)
- **Services Affected:** `backend-green`, `backend-blue`
- **Related Components:** `backend/users/admin.py`, `backend/templates/admin/base_site.html`, `backend/templates/admin/change_list.html`, `backend/templates/admin/change_form.html`, `backend/users/static/admin/tesc_admin.css`
- **Time First Observed:** 2026-12-26 (during Django Admin changelist/form audit at `38a3dca`)

## Investigation Steps

### 1. Initial Diagnosis
Rendered `/admin/users/customuser/`, `/admin/users/customuser/add/`, and `/admin/users/customuser/5/change/` inside `backend-green` using Django's test `Client` and inspected HTML lengths and stylesheet `<link>` order.

### 2. Root Cause Analysis
```bash
# Before fix (at 38a3dca):
# /admin/users/customuser/5/change/ -> 200 LEN= 6338260
# CSS order: base.css -> tesc_admin.css -> forms.css -> responsive.css
```

### 3. Key Findings
- `CustomUserAdmin` exposed `"person"` in `fieldsets` without `raw_id_fields` or `autocomplete_fields`, causing Django to serialize all `~118,000` `Person` rows as `<option>` tags on every user edit page.
- `base_site.html` placed `tesc_admin.css` in `{% block extrastyle %}`, which Django's `admin/base.html` renders **before** `change_list.html`/`change_form.html` append `changelists.css`, `forms.css`, and `responsive.css`.
- `templates/admin/change_list.html` and `templates/admin/change_form.html` were not overridden, leaving plain Django chrome and missing `.sc-badge-*` CSS definitions.

## Root Cause
1. Missing `raw_id_fields = ("person",)` on `CustomUserAdmin` for a high-cardinality FK (`~118k` rows).
2. Incorrect stylesheet block placement in `base_site.html` (`extrastyle` instead of `responsive`).

## Prevention / Rule
**Guardrail:** Never place a high-cardinality FK (`Person`, `Student`, `Staff`, `IseopStudent`) in a Django `ModelAdmin` form without `raw_id_fields` or `autocomplete_fields`, and keep custom admin theme CSS in `{% block responsive %}` (after `{{ block.super }}`) with a staging assertion verifying `css_links[-1]` ends with `tesc_admin.css` and user edit HTML stays `< 100 KB`.

This permanently prevents multi-megabyte FK dropdown regressions and silent CSS cascade overrides on Django admin views.

## Solution

### Immediate Fix (`c6cd517`)
1. Added `raw_id_fields = ("person",)` and organized `fieldsets`/`add_fieldsets` in `backend/users/admin.py`.
2. Moved `tesc_admin.css` into `{% block responsive %}` after `{{ block.super }}` in `backend/templates/admin/base_site.html`.
3. Created custom Institutional Editorial `backend/templates/admin/change_list.html` and `backend/templates/admin/change_form.html`, updated the 4 `users/*/change_list.html` templates to use `{% block sc_list_header %}`, and added full badge/changelist/form/filter/widget styles in `backend/users/static/admin/tesc_admin.css`.

```text
# After fix (live on backend-green at c6cd517):
CL=200 (60218B) last_css=/static/admin/tesc_admin.css
ADD=200 (40585B) last_css=/static/admin/tesc_admin.css
CHG=200 (87320B) dt=0.44s   # down from 6,338,260B (-98.6%)
```

### Long-term Fix
- Audit other `ModelAdmin` classes referencing `Person`, `Student`, `Staff`, or `IseopStudent` to enforce `raw_id_fields` / `autocomplete_fields`.
- Promote `green` (`c6cd517`) to production `blue` once staging visual inspection is approved.

## Prevention
- [x] `raw_id_fields = ("person",)` on `CustomUserAdmin`.
- [x] `tesc_admin.css` loads last via `{% block responsive %}`.
- [x] Verified live payload `< 100 KB` (`87,320 B`, `0.44s`).
- [ ] Audit remaining `ModelAdmin` classes for high-cardinality FK dropdowns.

## Related Issues
- `Backend_and_API/TESC-2026-12-26-django-admin-static-404-whitenoise.md`
- `Project_Memory/TESC/MAIN.md`

## References
- TESC commit: `c6cd517`

---

**Resolved By:** Antigravity (paired with user)
**Time to Resolution:** ~6 minutes (including deploy and live verification)
