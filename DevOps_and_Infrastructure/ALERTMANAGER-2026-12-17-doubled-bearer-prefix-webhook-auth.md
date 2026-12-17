# Webhook auth header doubled "Bearer Bearer <token>" from documented quickstart

**Date:** 2026-12-17
**Project:** alertmanager
**Environment:** Development (found by codebase review; this is a standalone observability-stack template, not yet deployed to a specific client)
**Severity:** High
**Status:** Resolved

## Summary
Every documented quickstart path in this repo (README.md, docker-compose.yml's inline comment, and
secrets/README.md) instructed users to write `Bearer <token>` into the `secrets/webhook_token` file that
Alertmanager reads via `credentials_file`. Alertmanager already prepends the `Authorization` header's scheme
(`Bearer ` by default) itself, so following the documented instructions exactly produces a webhook
`Authorization: Bearer Bearer <token>` header — which breaks authentication against any receiver that
validates the header strictly, for every single user who follows this repo's own quickstart.

## Symptoms
None reported yet (caught during a codebase review before anyone had deployed off this quickstart) — but any
receiver written to Alertmanager's documented contract (`Authorization: Bearer <token>`) would see every
webhook call fail auth, since the value received is `Bearer Bearer <token>`.

## Environment Details
- **Server/Host:** N/A — found via static review + a local Docker-based empirical reproduction, not a live deployment
- **Services Affected:** Alertmanager's webhook receiver authentication (`alertmanager/alertmanager.yml`'s
  `http_config.authorization.credentials_file`)
- **Related Components:** README.md, docker-compose.yml, secrets/README.md (all three repeated the same wrong instruction)
- **Time First Observed:** 2026-12-17, during a requested codebase review

## Investigation Steps

### 1. Initial Diagnosis
Read through the whole repo (it's small — 16 files). `alertmanager/alertmanager.yml`'s receiver config uses
`http_config.authorization.credentials_file: /run/secrets/webhook_token`, and every place that explains how
to populate that file (`README.md`'s quickstart, `docker-compose.yml`'s header comment, `secrets/README.md`)
told the user to write the string `Bearer your-token` into it, with `secrets/README.md` explicitly claiming
"The `credentials_file` content is sent verbatim as the `Authorization` header, so include the scheme."

### 2. Root Cause Analysis
That claim is false for Alertmanager's `http_config.authorization` block (the same `commoncfg.HTTPClientConfig`
shared with Prometheus): it has a `type` field defaulting to `"Bearer"`, and builds the header itself as
`"<type> <credentials>"` — it does not send the file's contents verbatim. Confirmed empirically rather than
relying on documentation/memory of the source:

```bash
# Spun up a real alertmanager:v0.34.0 container with credentials_file containing "Bearer my-real-token"
# (exactly as this repo's own quickstart instructs) pointed at a toy Python HTTP server that logs
# the Authorization header it receives:
echo -n 'Bearer my-real-token' > webhook_token
# ... alertmanager.yml with credentials_file: /etc/am/webhook_token, webhook pointed at the toy receiver ...
docker run -d ... prom/alertmanager:v0.34.0
curl -XPOST http://localhost:9093/api/v2/alerts -d '[{"labels":{"alertname":"Test"}}]'
# Receiver logged:
#   AUTH-HEADER: Bearer Bearer my-real-token
```

Then re-tested with the corrected instruction (file containing only `my-real-token`, no prefix):

```bash
echo -n 'my-real-token' > webhook_token
# same setup, same POST
# Receiver logged:
#   AUTH-HEADER: Bearer my-real-token      <- correct
```

### 3. Key Findings
- The bug was in the repo's *documentation and inline comments*, not in any code logic — the
  `docker-compose.yml`/`alertmanager.yml` wiring itself is correct; it was the human-facing instructions
  for what to put in the secret file that were wrong, in three separate places, consistently.
- The Django/DRF example receiver (`examples/django-drf-receiver/views.py`) doesn't actually validate this
  header at all (it authenticates purely via a token embedded in the URL path) — so the shipped example
  wouldn't have surfaced this bug itself. It would only bite someone who writes their own receiver that
  validates the `Authorization` header per the documented contract, which is the second (header-based)
  auth option this repo explicitly offers alongside the URL-token option.

## Root Cause
`secrets/README.md` asserted, incorrectly, that Alertmanager sends the `credentials_file`'s contents
verbatim as the `Authorization` header. In reality `http_config.authorization.type` (default `Bearer`) is
prepended automatically; the three places in this repo that told users what to put in that file all
included the `Bearer ` prefix redundantly, producing a doubled scheme.

## Prevention / Rule
**Guardrail:** Any doc/example instructing a user to populate a secret file that is consumed by a library's
own `Authorization`-header-building logic (any `credentials_file`/`token_file`-style config field across
Prometheus, Alertmanager, or similar tools) must state explicitly, right next to the instruction, whether
the scheme prefix is added automatically or must be included — and ideally be verified once against a real
instance of the tool (as done here) rather than assumed from the field's name or general web-auth
convention, since "credentials" sounds like it could mean either "just the secret" or "the whole header
value" and tools differ.

## Solution

### Immediate Fix
Fixed directly — no live deployment was affected, so there was nothing to roll back.

```bash
# README.md, docker-compose.yml, secrets/README.md: drop the "Bearer " prefix from the
# webhook_token file content instructions; secrets/README.md also corrected to explain
# that Alertmanager builds the header itself and where to change the scheme if needed
# (http_config.authorization.type) rather than prefixing the file.
```

### Long-term Fix
None needed beyond the doc fix — the underlying compose/Alertmanager config was already correct.

## Prevention
- [x] Documentation to update (done, same commit)
- [ ] Configuration changes needed
- [ ] Monitoring/alerts to add
- [ ] Code changes required

## Related Issues
None — first session touching this repo.

## References
- Commit `ada402f` on `main`, `github.com/tinomupezeni/alertmanager`
- Alertmanager's `http_config.authorization` shares `commoncfg.HTTPClientConfig` with Prometheus
  (prometheus/common `config/http_config.go`), which defaults `Authorization.Type` to `"Bearer"` and
  constructs the header as `"<type> <credentials>"`.

---

**Resolved By:** Claude Sonnet 5
**Time to Resolution:** Same session as discovery (~20 minutes including empirical verification)
