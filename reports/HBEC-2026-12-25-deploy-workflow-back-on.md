# Deploy workflow switched back on, release deployed to the idle colour

**Date:** 2026-12-25
**Project:** HBEC
**Type:** Deployment
**Status:** Completed (green deployed; cutover not done)

## Summary
A push to `master` deploys the idle colour again. Green runs `1904280`; blue is live and was not touched.

## Context / Trigger
The Deploy workflow had been off since October and releases were deployed by hand. The user asked for it to deploy to the idle colour again.

## Scope
Production check, the Deploy workflow, and a release to green. Not in scope: cutover, the LiteLLM upgrade.

## Method
Compared the server with the repo read-only, fixed what would have caused harm, then deployed and compared the live side with a snapshot from before.

## Decisions & Findings
- Release a pinned commit through its own branch when `experimental` keeps moving: only what was approved and tested goes out.
- Do not add the missing GitHub secret; make `.env` the only source instead.
- PR #179's pre-deploy checklist was checked against production. Nothing blocked green.
- Three bugs, each with its own entry: gateway routes only on the server, the nightly prune, GitHub secrets over `.env`.

## Changes Made
- #207 (`d30d3f6`) and #212 (`1904280`) on `master`; Deploy workflow on.
- Blue's Payments image tag restored on the server.

## Verification
- Run 51790061787, started by the push: all 10 services on `1904280`, service links, retrieval data and secret checks passed.
- Live containers, `.env` and gateway config identical before and after; no pending migrations.
- Not tested: a signed-in lesson, a payment.

## Follow-ups / Deferred
- [ ] User tests staging, then decides on cutover
- [ ] Promo codes in live Admin
- [ ] LiteLLM upgrade
- [ ] Off-site backup copy fails
- [ ] Harness pool metric

## References
- https://github.com/restk-solutions/HBEC/pull/207
- https://github.com/restk-solutions/HBEC/pull/211
- https://github.com/restk-solutions/HBEC/pull/212

---

**Completed By:** Claude Code
