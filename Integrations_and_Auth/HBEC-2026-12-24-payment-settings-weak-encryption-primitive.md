# Payment-settings "encryption" is a keyed XOR stream cipher, not encryption

**Date:** 2026-12-24
**Project:** HBEC
**Environment:** Production (Admin service, `system_settings`)
**Severity:** High
**Status:** Workaround Applied (posted as a PR review comment, not fixed directly — see note below)

## Note on disposition
On closer reading, `apps/model_settings/crypto.py`'s own docstring already distinguishes this scope from the real-provider-key Fernet encryption ("Distinct from apps.system_settings's own ad-hoc XOR cipher... isn't Fernet/AES-GCM") — so this is a known, deliberate scoping decision by whoever wrote it, not an unnoticed bug. Per this session's instruction (fix mechanical bugs directly, leave architectural/owner decisions as PR review rather than silently rewriting), this was posted as a review comment on PR #187 recommending migration to the same Fernet pattern already in `model_settings/crypto.py`, rather than fixed in this session. Left open here as a tracked risk pending the owner's decision on timing.

## Summary
PR #187 ("Release: payment settings, marking, scanned papers, missing answers and private leaderboards") hardens the save path for payment secrets ("never store a payment secret unencrypted") but the underlying primitive it relies on, in `ADMIN/adminBackend/apps/system_settings/views.py`, is not actual encryption: it derives a keystream as `SHA256(key‖block_idx)` and XORs it against the plaintext, base64-wrapping the result, with no IV/nonce. This predates PR #187; the PR adds enforcement around it without fixing it, which is notable because the PR explicitly markets itself as closing payment-secret-storage gaps.

## Symptoms
None observed in production yet — found via static review of the diff, not an incident.

## Environment Details
- **Server/Host:** hbca-vps, Admin service (both colours)
- **Services Affected:** `ADMIN/adminBackend` (`apps/system_settings`), any consumer of stored payment secrets (Paynow/ZB gateway keys)
- **Related Components:** `system_settings/views.py` `encrypt_value`/`decrypt_value`
- **Time First Observed:** 2026-12-24, during guide-based review of HBEC PR #187

## Investigation Steps

### 1. Initial Diagnosis
Reviewed PR #187 against the Code Review engineering guide's Data & Persistence / Security sections, which require cryptographic hygiene for secret storage. The PR's own commit message (`fix(settings): never store a payment secret unencrypted`) claims a fix for plaintext storage.

### 2. Root Cause Analysis
Read `encrypt_value`/`decrypt_value` in `system_settings/views.py`: keystream is `SHA256(key‖block_idx)`, XORed against plaintext blocks, base64-encoded, prefixed `enc::`. No random IV/nonce per value — the same key+block index always produces the same keystream.

### 3. Key Findings
- A single known plaintext/ciphertext pair for a given key+block fully recovers the keystream for that block, which is then reused deterministically for every other secret encrypted under the same `SETTINGS_ENCRYPTION_KEY`/`SECRET_KEY`.
- `decrypt_value` returns the still-`enc::`-prefixed ciphertext on decrypt failure instead of raising, which could let garbage flow into a gateway call if a caller doesn't explicitly check the prefix.
- This stores Paynow/ZB gateway API keys and secret keys in production.

## Root Cause
The "encryption" function is a deterministic XOR stream cipher without an IV/nonce — it provides obfuscation, not confidentiality, under any threat model where an attacker can obtain or guess one plaintext for a given secret.

## Prevention / Rule
**Guardrail:** Add a code-review/CI checklist item (and ideally a Semgrep/AST rule) that flags any custom cipher implementation touching secrets storage, requiring use of a vetted primitive (`cryptography.fernet.Fernet`, or AES-GCM with a per-value random nonce) instead of hand-rolled XOR/stream ciphers.

Hand-rolled cryptography is exactly the kind of defect static secret-scanners don't catch (it isn't a hardcoded secret or a known-CVE dependency) and that only a security-focused manual review step surfaces — a stock "no secrets logged" CI check would have passed this.

## Solution

### Immediate Fix
Not yet applied — flagged as a blocker on PR #187, pending owner decision (fix before merge, or file a dated remediation commitment per the engineering-guide's deviation process and accept short-term risk).

### Long-term Fix
Replace `encrypt_value`/`decrypt_value` with `cryptography.fernet.Fernet` (authenticated encryption, random nonce per value) or AES-GCM with a per-value random nonce; rotate all currently-stored payment secrets afterward since they were encrypted under the weak scheme.

## Prevention
- [ ] Replace the XOR cipher with Fernet/AES-GCM
- [ ] Rotate stored payment-gateway secrets after the fix ships
- [ ] Add a review-checklist/Semgrep rule against custom crypto primitives touching secrets
- [ ] `decrypt_value` should raise on failure instead of returning prefixed garbage

## Related Issues
- Found during review of HBEC PR #187 (payment settings hardening release)

## References
- `ADMIN/adminBackend/apps/system_settings/views.py`
- SOFTWARE-ENGINEER Code Review guide (`Principal_Engineer/engineering-guides/24. Code Review.md`), Data & Persistence / Security and Boundaries sections

---

**Resolved By:** Not yet resolved — reported to PR owner
**Time to Resolution:** N/A