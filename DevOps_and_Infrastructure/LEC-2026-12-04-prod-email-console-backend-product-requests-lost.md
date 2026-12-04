# Production EMAIL_BACKEND Left on Console Backend & Unpersisted Product Requests

**Date:** 2026-12-04
**Project:** LEC Biotec (`lec-biotech-ascend`)
**Environment:** Production (`chemglee-vps`)
**Severity:** High
**Status:** Workaround Applied

## Summary
During QA testing of `/p/products-we-source` (`QA #13`), Mutsa submitted a product request and reported that no email arrived at `sales@lecbiotec.com` and there was nowhere to view requests in the Admin portal. Investigation showed production `lec_api` is running with `EMAIL_BACKEND=django.core.mail.backends.console.EmailBackend` (no SMTP host/credentials configured) and `POST /api/v1/site/product-requests` only called `send_mail()` without persisting requests to Postgres.

## Symptoms
- Submitting the **Request Products** form on `https://lecbiotec.com/p/products-we-source` returned `201 Created` on the storefront.
- No email was received at `sales@lecbiotec.com`.
- No submitted product requests were visible anywhere in `https://lecbiotec.com/admin`.

## Environment Details
- **Server/Host:** `chemglee-vps` (`administrator@93.127.143.153`)
- **Services Affected:** `lec_api`
- **Related Components:** `apps/api/apps/content/services.py` (`submit_product_request`), `config/settings/production.py`
- **Time First Observed:** 2026-12-04 08:21 UTC

## Investigation Steps

### 1. Initial Diagnosis
Inspected live Django email settings and `sales-email` `SiteSetting` inside `lec_api` over SSH.

### 2. Root Cause Analysis

```bash
ssh chemglee-vps 'docker exec lec_api python manage.py shell -c "
from django.conf import settings
from apps.content.models import SiteSetting
print(\"EMAIL_BACKEND:\", settings.EMAIL_BACKEND)
print(\"EMAIL_HOST:\", getattr(settings, \"EMAIL_HOST\", None))
print(\"EMAIL_HOST_USER set:\", bool(getattr(settings, \"EMAIL_HOST_USER\", \"\")))
print(\"DEFAULT_FROM_EMAIL:\", settings.DEFAULT_FROM_EMAIL)
s = SiteSetting.objects.filter(key=\"sales-email\").first()
print(\"sales-email setting:\", s.value if s else None)
"'
```

### 3. Key Findings
- `EMAIL_BACKEND` in production is `django.core.mail.backends.console.EmailBackend`.
- `EMAIL_HOST`, `EMAIL_HOST_USER`, and `DEFAULT_FROM_EMAIL` are all empty strings.
- `sales-email` `SiteSetting` is correctly set to `sales@lecbiotec.com`.
- `submit_product_request` only called `send_mail()` and did not persist a `ProductRequest` database row, so requests were silently dropped to container stdout.

## Root Cause
1. **Misconfiguration:** Production `.env` on `chemglee-vps` does not configure SMTP (`EMAIL_BACKEND`, `EMAIL_HOST`, `EMAIL_HOST_USER`, `EMAIL_HOST_PASSWORD`, `DEFAULT_FROM_EMAIL`), falling back to `console.EmailBackend`.
2. **Design gap:** `submit_product_request` treated email as the sole store of record rather than persisting a `ProductRequest` record in Postgres before attempting email delivery.

## Prevention / Rule
**Guardrail:** Every customer-facing submission endpoint (product requests, enquiries, orders) MUST persist its domain record in Postgres inside a transaction first and surface it in the Admin UI, treating outbound email as a best-effort notification rather than the sole record; additionally, production startup config checks should warn loudly when `EMAIL_BACKEND` is `console.EmailBackend`.

Persisting the record first guarantees zero silent data loss even when SMTP credentials are absent or an email provider has an outage, and gives staff an auditable inbox in `/admin`.

## Solution

### Immediate Fix
- Add `ProductRequest` model + migration (`content.0005`), persist every `POST /api/v1/site/product-requests` submission before sending notification email (catching/logging mail errors so persistence never fails), and add **Admin → Product requests** (`GET/PATCH /api/v1/admin/product-requests/`) so staff can view and manage all requests in `/admin` (branch `winston/LEC-125-qa-feedback-fixes`).

### Long-term Fix
- Configure real SMTP credentials (`EMAIL_BACKEND=django.core.mail.backends.smtp.EmailBackend`, `EMAIL_HOST`, `EMAIL_PORT`, `EMAIL_HOST_USER`, `EMAIL_HOST_PASSWORD`, `DEFAULT_FROM_EMAIL`) in `/opt/webapps/lec-biotech/.env` on `chemglee-vps` and restart `lec_api`.

## Prevention
- [ ] Configure real SMTP credentials in production `.env` on `chemglee-vps`
- [x] Persist `ProductRequest` rows in Postgres and expose them in Admin UI (`LEC-125`)
- [ ] Add startup warning in `config/settings/production.py` if `EMAIL_BACKEND` contains `console`

## Related Issues
- ProjectFlow QA task `3bfb9f18-8966-4524-b464-4ac0e30a8855` (`QA #13`)

## References
- `reports/LEC-2026-12-04-storefront-overhaul-plan-15.md`

---

**Resolved By:** Antigravity
**Time to Resolution:** 15 minutes (diagnosis + DB persistence fix)
