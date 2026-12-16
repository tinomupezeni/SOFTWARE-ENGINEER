# `signTest()` Overflows to `NaN` for `n >= 1024` Counted Lines

**Date:** 2026-12-16
**Project:** ZIMPHOS
**Environment:** Development (PR #18 / `experimental`)
**Severity:** Medium
**Status:** Resolved

## Summary
In PR #18 (UI/UX & analytics phases 1–5), `frontend/src/utils/countSpread.ts::signTest(lower, higher)` computed the exact two-sided sign test via `(2 * tail) / 2 ** n`. At `n = lower + higher >= 1024`, `2 ** n` overflows IEEE 754 float64 to `Infinity` and `binomial(n, i)` overflows to `Infinity`, yielding `Infinity / Infinity = NaN`. `spreadFinding()` then evaluated `pValue < 0.05` as `false`, silently downgrading statistically overwhelming stock-loss patterns to "not enough to rule out chance yet."

## Symptoms
- Calling `signTest(900, 300)` returns `NaN` instead of a tiny positive p-value (`< 0.001`).
- `spreadFinding()` on datasets with 1,024+ non-matching counted lines reports "Leans lower (...), but not enough to rule out chance yet" regardless of how lopsided the split is.

## Environment Details
- **Server/Host:** Local dev / PR #18 (`winstonjthinker/Zimphos#18`)
- **Services Affected:** `frontend` (office analytics — count spread panel)
- **Related Components:** `frontend/src/utils/countSpread.ts`, `frontend/src/utils/countSpread.test.ts`
- **Time First Observed:** 2026-12-16 during PR #18 code review

## Investigation Steps

### 1. Initial Diagnosis
Audited all new statistical utilities in PR #18 (`shrinkage.ts`, `countSpread.ts`, `deliveryQuality.ts`, `valueBreakdown.ts`) for numerical stability at 100× scale per `SOFTWARE-ENGINEER` Guide 24.

### 2. Root Cause Analysis
`countSpread.ts:36-49` computed raw binomial coefficients and divided by `2 ** n`:
```ts
for (let i = 0; i <= k; i += 1) tail += binomial(n, i)
return Math.min(1, (2 * tail) / 2 ** n)
```
In IEEE 754 double precision, `2 ** 1024 === Infinity`.

### 3. Key Findings
- `n = 1024` is realistic across ~20 distributors × ~50–60 SKUs.
- Computing in log-space (`logTerm = -n * Math.LN2`, recurrence `logTerm += Math.log(n - i + 1) - Math.log(i)`) keeps intermediate values bounded for any `n` and never produces `Infinity` or `NaN`.

## Root Cause
Direct floating-point exponentiation (`2 ** n`) and unscaled binomial accumulation overflow float64 at `n >= 1024`.

## Prevention / Rule
**Guardrail:** Combinatorial / probability computations in JS/TS (`binomial`, `2 ** n`, factorials) must be computed in log-space (`Math.log` / `Math.exp`) and unit-tested with a large-`n` boundary case (`n >= 1024`) asserting `Number.isFinite(result)`.

This guarantees float64 overflow cannot silently turn significant statistical findings into `NaN` as distributor and SKU counts scale.

## Solution

### Immediate Fix
Replaced raw `binomial(n, i) / 2 ** n` in `frontend/src/utils/countSpread.ts` with a log-space recurrence and added a large-`n` (`n = 1200`) regression test in `frontend/src/utils/countSpread.test.ts`.

### Long-term Fix
Keep all combinatorial tail calculations in log-space.

## Prevention
- [x] Code changes required (`frontend/src/utils/countSpread.ts`)
- [x] Regression test added (`frontend/src/utils/countSpread.test.ts`)

## Related Issues
- PR #18 review report: `reports/ZIMPHOS-2026-12-16-code-review-pr18.md`

## References
- `winstonjthinker/Zimphos` PR #18

---

**Resolved By:** Antigravity (PR #18 code review)
**Time to Resolution:** 10 minutes
