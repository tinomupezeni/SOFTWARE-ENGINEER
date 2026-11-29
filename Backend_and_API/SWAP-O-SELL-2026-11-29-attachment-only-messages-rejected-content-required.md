# Attachment-only chat messages always rejected: content "required"

**Date:** 2026-11-29
**Project:** SWAP-O-SELL
**Environment:** Development (confirmed via API-level test; affects production)
**Severity:** High
**Status:** Resolved

## Summary
`MessageCreateSerializer` (`backend/modules/messaging/serializers.py`)
already implements the correct business rule in `validate()` — a message
needs *content OR attachment OR shared_product* — but `Message.content` is
a plain `TextField()` with no `blank=True`, so Django REST Framework's
`ModelSerializer` auto-generates `content` as `required=True`. Per-field
required checks run before `validate()`, so any request sending an
attachment (or a shared product) without text content was rejected with
`400 {"content": ["This field is required."]}` before the business rule
ever had a chance to allow it. Sending a photo with no caption in chat —
an entirely normal thing to do — has never worked through the API.

## Symptoms
- A new API-level test posting a real image file as `attachment` with no
  `content` to `POST /api/messaging/conversations/<id>/messages/` returned
  `400 {"content": ["This field is required."]}` instead of `201`.

## Environment Details
- **Server/Host:** local dev (confirmed via test; same serializer runs in
  production)
- **Services Affected:** chat attachment upload (image or file) sent
  without accompanying text
- **Related Components:** `modules/messaging/serializers.py:MessageCreateSerializer`,
  `modules.messaging.Message.content`

## Investigation Steps

### 1. Initial Diagnosis
API-level test for the chat-attachment path (companion to the product-image
test — see [[SWAP-O-SELL-2026-11-29-product-image-file-upload-rejected-as-invalid-string]])
posted a real uploaded JPEG as the sole payload and got a 400 before the
attachment was ever processed.

### 2. Root Cause Analysis
```bash
grep -n "content = models.TextField" backend/modules/messaging/models.py
grep -n "def validate" -A5 backend/modules/messaging/serializers.py
```
`Message.content` has no `blank=True`. DRF's `ModelSerializer` builds
field-level validators from the model field, so `content` became
`required=True` on the serializer even though `validate()` two lines below
explicitly treats it as optional given an attachment or shared product.

## Root Cause
The serializer never overrode the auto-generated `content` field to match
the `validate()` method's actual business rule — the model-field default
(required, since not `blank=True`) silently won.

## Prevention / Rule
**Guardrail:** when a `ModelSerializer`'s `validate()` method encodes an
"at least one of several optional fields" rule, each of those fields must
be explicitly declared with `required=False` (and `allow_blank=True` for
text fields) on the serializer — never left to the model field's
auto-generated required-ness, which reflects DB constraints, not API
input rules. A review checklist item for any serializer with a
multi-field OR validation rule in `validate()`.

## Solution

### Immediate Fix
```python
class MessageCreateSerializer(serializers.ModelSerializer):
    content = serializers.CharField(required=False, allow_blank=True)
    ...
```
`Message.objects.create(**validated_data)` still works with `content`
absent from `validated_data` — `TextField` defaults to `''` when no value
and no explicit `default` is given.

### Long-term Fix
Covered by the guardrail above — `modules/messaging/test_attachment_api.py`
now asserts an attachment-only message (image, and separately an animated
GIF) returns 201.

## Prevention
- [x] Code changes required (content field made optional on the serializer)
- [x] Regression test added (`modules/messaging/test_attachment_api.py`)

## Related Issues
- Companion bug, same investigation session:
  [[SWAP-O-SELL-2026-11-29-product-image-file-upload-rejected-as-invalid-string]]
- Found while completing API-level verification requested as a follow-up
  to `reports/SWAP-O-SELL-2026-11-29-image-processing-hardening.md`.

## References
- `backend/modules/messaging/serializers.py`
- `backend/modules/messaging/models.py`
- `backend/modules/messaging/test_attachment_api.py`

---

**Resolved By:** tinomupezeni (with Claude Sonnet 5)
**Time to Resolution:** ~15 minutes
