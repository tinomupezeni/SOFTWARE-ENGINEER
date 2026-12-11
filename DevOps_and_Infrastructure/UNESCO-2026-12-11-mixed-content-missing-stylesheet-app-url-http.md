# Mixed-Content Blocked Stylesheet on HTTPS Domain Due to HTTP APP_URL

**Date:** 2026-12-11
**Project:** UNESCO
**Environment:** Production (temporary on `erp-vm`, `10.50.14.12`, fronted by Nginx at `https://unesco.zchpc.ac.zw`)
**Severity:** High
**Status:** Resolved

## Summary
After deploying the UNESCO Zimbabwe Laravel app to `erp-vm` (`10.50.14.12:8080`) and fronting it with HTTPS Nginx at `https://unesco.zchpc.ac.zw`, the site loaded without any styling because `.env` still had `APP_URL=http://10.50.14.12:8080`, causing Laravel to emit `http://` Vite CSS/JS URLs that browsers blocked as mixed content.

## Symptoms
- Opening `https://unesco.zchpc.ac.zw` rendered raw unstyled HTML ("no stylesheet").
- `GET https://unesco.zchpc.ac.zw/` redirected to `http://unesco.zchpc.ac.zw/en` instead of `https://`.
- HTML `<link>` and `<script>` tags referenced `http://unesco.zchpc.ac.zw/build/assets/app-CMQJJPml.css` and `http://unesco.zchpc.ac.zw/build/assets/app-BvRk9kiK.js`.

## Environment Details
- **Server/Host:** `erp-vm` (`10.50.14.12`), container `unesco-app` (`0.0.0.0:8080->8000/tcp`)
- **Services Affected:** `unesco-app` (Laravel 11 / Vite / Filament)
- **Related Components:** External Nginx TLS reverse proxy (`https://unesco.zchpc.ac.zw`), `AppServiceProvider::boot()`
- **Time First Observed:** 2026-12-11 16:56 CAT

## Investigation Steps

### 1. Initial Diagnosis
Checked HTTP response headers and HTML `<link>`/`<script>` URLs served from `https://unesco.zchpc.ac.zw/`.

### 2. Root Cause Analysis
```bash
curl -sSI https://unesco.zchpc.ac.zw/ | head -n 20
curl -sSL https://unesco.zchpc.ac.zw/en | grep -oE 'https?://[^"]*(build/assets|css|js)[^"]*'
```

### 3. Key Findings
- `https://unesco.zchpc.ac.zw` terminates TLS at Nginx and forwards plain HTTP to `10.50.14.12:8080`.
- `unesco-country/app/Providers/AppServiceProvider.php` only invokes `URL::forceScheme('https')` when `str_contains(config('app.url'), 'https://')`.
- Because `.env` had `APP_URL=http://10.50.14.12:8080` and config was cached, `URL::forceScheme('https')` was bypassed and Laravel emitted `http://` asset and redirect URLs.

## Root Cause
`APP_URL` in `/home/user/unesco-country/unesco-country/.env` was configured as `http://10.50.14.12:8080` instead of the public HTTPS origin `https://unesco.zchpc.ac.zw`, preventing `AppServiceProvider`'s `URL::forceScheme('https')` guard from activating behind the TLS-terminating Nginx reverse proxy.

## Prevention / Rule
**Guardrail:** Deploy-time verification gate: after deploying behind a public HTTPS domain, assert `curl -sSL https://<domain>/en | grep -E 'http://<domain>/build/assets/'` returns zero matches and `APP_URL` in `.env` uses `https://` matching the public domain.

This catches any mismatch between the reverse-proxy public scheme and Laravel's `APP_URL` / cached config before handing the URL to users.

## Solution

### Immediate Fix
Updated `APP_URL` to `https://unesco.zchpc.ac.zw` in `.env` on `erp-vm` and recached Laravel config, routes, and views.

```bash
ssh erp-vm '
cd /home/user/unesco-country/unesco-country
sed -i "s|^APP_URL=.*|APP_URL=https://unesco.zchpc.ac.zw|" .env
docker compose exec -T app php artisan optimize:clear
docker compose exec -T app php artisan config:cache
docker compose exec -T app php artisan route:cache
docker compose exec -T app php artisan view:cache
'
```

Verified:
- `https://unesco.zchpc.ac.zw/` → `HTTP/2 302` → `https://unesco.zchpc.ac.zw/en`
- `https://unesco.zchpc.ac.zw/build/assets/app-CMQJJPml.css` → `HTTP 200`
- `https://unesco.zchpc.ac.zw/build/assets/app-BvRk9kiK.js` → `HTTP 200`

### Long-term Fix
Configure Laravel `TrustProxies` middleware (`$middleware->trustProxies(at: '*')` in `bootstrap/app.php`) so `request()->isSecure()` and `url()->current()` also honor `X-Forwarded-Proto: https` from the reverse proxy.

## Prevention
- [x] Updated `.env` `APP_URL=https://unesco.zchpc.ac.zw` and recached config on `erp-vm`
- [ ] Add `trustProxies` in `unesco-country/bootstrap/app.php` so canonical/request URLs also resolve as `https://`
- [x] Updated `Project_Memory/UNESCO/MAIN.md` with the public HTTPS domain

## Related Issues
- `reports/UNESCO-2026-12-11-temporary-deployment-to-erp-vm.md`

## References
- `/home/shadowe/Projects/UNESCO/unesco-country/app/Providers/AppServiceProvider.php`

---

**Resolved By:** Antigravity
**Time to Resolution:** 3 minutes
