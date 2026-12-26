# Nuclei time budget covers only a small part of each profile

**Date:** 2026-12-26
**Project:** FRUGAL
**Environment:** Development
**Severity:** Medium
**Status:** Investigating

## Summary
Nuclei now runs, but rate and time limits stop each pass after roughly 100 requests or fewer, out of 1,488 to 12,273 planned.

## Symptoms
- Both profiles end in `TIMEOUT` against a local server at the 45s wrapper cap; the profiles allow only 25s and 35s.

## Environment Details
- **Server/Host:** Local dev checkout
- **Services Affected:** Scout nuclei profiles and hunts
- **Related Components:** `tools/nuclei/scan.py`, `arsenal/default/profiles/`
- **Time First Observed:** 2026-12-26

## Investigation Steps

### 1. Initial Diagnosis
Read nuclei `-stats` output under sandbox limits.

### 2. Root Cause Analysis
See key findings.

### 3. Key Findings
- About 10s of each pass is startup.
- At 2 requests per second, 84 of 1,488 and 92 of 12,273 requests were sent.
- Whether repeated passes cover different templates was not checked.

## Root Cause
Profiles select thousands of templates, but limits were set for a much smaller sweep.

## Prevention / Rule
**Guardrail:** A test that estimates requests per profile and fails when they exceed rate multiplied by duration, since that mismatch is what makes a sweep silently partial.

## Solution

### Immediate Fix
None applied.

### Long-term Fix
Operator decision: longer or faster scans, narrower profiles, or splitting templates across passes.

## Prevention
- [ ] Code changes required

## Related Issues
- `Backend_and_API/FRUGAL-2026-12-26-nuclei-readonly-config-dir.md`
- `Backend_and_API/FRUGAL-2026-12-26-code-scanners-miss-named-venvs.md`

## References
- Files: `tools/nuclei/scan.py`, `arsenal/default/profiles/`

---

**Resolved By:** Unresolved (found by Claude Code)
**Time to Resolution:** N/A
