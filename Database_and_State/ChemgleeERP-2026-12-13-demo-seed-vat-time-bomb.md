# Demo seed data was a date-drift time bomb: bills never recorded the supplier tax invoice ADR 0033 requires

**Date:** 2026-12-13
**Project:** ChemgleeERP
**Environment:** Development (full backend pytest suite)
**Severity:** High (silently breaks test suite and demo seeding as real time advances, with no code change)
**Status:** Resolved

## Summary
`demo/flows.py`'s `Story.bill()` helper never set `vendor_reference` /
`vendor_reference_date` (the supplier's tax invoice number) on a billed
purchase order. ADR 0033 requires that reference before a bill's input VAT
can be included in a filed VAT return. Because the demo story's simulated
six-week window is anchored to the real "today" (`dj_timezone.localdate()`)
rather than a fixed date, this bug was dormant until enough real-world days
passed for these specific bills to land inside a filed VAT period — at which
point `test_seed_demo_end_to_end`, `test_seeded_six_weeks_agree_with_the_oracle_to_the_cent`,
and both `verification/test_api_conformance.py` tests started failing with no
code change at all.

## Symptoms
- `pytest -q` (full backend suite) suddenly showed 2 failures + 2 errors that
  hadn't been there before, with no relevant code change in the diff:
  - `demo/tests/test_seed_demo.py::test_seed_demo_end_to_end`
  - `verification/test_seed.py::test_seeded_six_weeks_agree_with_the_oracle_to_the_cent`
  - `verification/test_api_conformance.py::test_every_collection_answers_the_honest_paged_envelope`
  - `verification/test_api_conformance.py::test_no_post_silently_accepts_an_unknown_field`
- Direct error from the seeding API: `POST /accounting/vat-returns` answered
  `400` with `{'error': {'code': 'input_vat_without_tax_invoice', ...
  'details': {'bills': ['BILL-0001: claims input VAT 197.63 from Surfactant
  Distributors Zimbabwe with no supplier tax invoice number', ...]}}}`.

## Environment Details
- **Server/Host:** Development
- **Services Affected:** `backend/demo/flows.py` (`Story.bill`)
- **Related Components:** `apps.accounting.services.vat` (ADR 0033 check, commit `99a163e`, pre-existing on `main`), `demo/clock.py` (`Clock`, real-wall-clock-anchored six-week window)
- **Time First Observed:** Full `pytest -q` run while verifying PR #10 fixes, 2026-12-13

## Investigation Steps

### 1. Initial Diagnosis
`pytest -x` on the failing seed test showed the actual API error quoted
above, pointing directly at missing `vendor_reference`.

### 2. Root Cause Analysis
Traced the missing field to `Story.bill()` in `demo/flows.py`, which calls
the bill command without `vendor_reference`/`vendor_reference_date`. Checked
whether this was a PR #10 regression:
- `git diff main experimental -- demo/flows.py` showed the `bill()` call
  sites and signature were **unchanged** between branches (diff was purely
  catalogue/SKU renaming).
- Checked out `main` in a separate `git worktree` and ran the same failing
  test directly against it — it failed identically on `main`.
- This confirmed the bug predates PR #10 entirely and was not a regression
  to attribute to that PR.

### 3. Key Findings
- `demo/clock.py`'s `Clock.today` defaults to `dj_timezone.localdate()` —
  real wall-clock "today" at seed time, not a fixed date — and lays out a
  six-week simulated story ending strictly before "today".
- This makes the demo seed **date-drift-sensitive**: which simulated bills
  fall inside a given filed VAT period can change purely because real time
  has advanced, with zero code changes, exposing latent bugs that didn't
  trigger in earlier sessions.
- The ADR 0033 check itself (`apps.accounting.services.vat`) is correct and
  predates this bug (commit `99a163e`, identical on `main` and
  `experimental`) — the bug is entirely in the demo seed data generator, not
  in the validation it tripped.

## Root Cause
`Story.bill()` never recorded the supplier's tax invoice reference that ADR
0033 requires before input VAT on a bill can be claimed on a filed VAT
return. This was always a landmine; it only detonated once the demo's
wall-clock-anchored six-week window drifted far enough for the affected
bills to land inside a filed period.

## Prevention / Rule
**Guardrail:** any test-fixture or demo-seed helper that creates a document
subject to a domain validation rule (here, ADR 0033's `input_vat_without_tax_invoice`)
must satisfy that rule unconditionally at creation time, not only when the
specific simulated dates happen to trigger the check. For any seed/clock
component anchored to real wall-clock time rather than a fixed date, add an
explicit test (or document the risk) that re-runs seeding across a range of
simulated "today" values, so date-drift bugs surface in CI instead of
appearing to a developer as a mysterious new failure with no diff to explain it.

Passing `vendor_reference`/`vendor_reference_date` unconditionally on every
`bill()` call closes this specific gap because the ADR 0033 requirement no
longer depends on which VAT period the bill happens to fall into.

## Solution

### Immediate Fix
```python
def bill(self, key: str, prices: dict[str, str] | None = None) -> None:
    lines = [{"line_id": l["id"], "unit_price": prices[l["sku"]]} for l in self.w.purchases[key]["lines"] if prices and l["sku"] in prices]
    # ADR 0033: a bill claiming input VAT needs the supplier's tax invoice number on file before it can be filed.
    self.po_cmd(key, "accountant", "bill",
                {"lines": lines, "vendor_reference": f"INV-{key}", "vendor_reference_date": self.w.clock.now.date().isoformat()})
```

Verified fix: re-ran the 4 previously-failing tests individually (all
passed), then `lint-imports` (29 kept, 0 broken), `makemigrations --check
--dry-run` (no changes detected), and the full `pytest -q` again (exit code
0, clean).

### Long-term Fix
Consider either (a) pinning the demo `Clock`'s anchor date in CI to a fixed
value so seed-dependent tests aren't date-drift-sensitive at all, or (b)
adding a scheduled/parametrized test that re-runs seeding at several
simulated "today" offsets to catch this class of bug proactively instead of
waiting for real time to drift into it.

## Prevention
- [x] Code changes required (done, see above)
- [ ] Configuration changes needed (consider pinning CI clock anchor — deferred)
- [ ] Monitoring/alerts to add
- [ ] Documentation to update

## Related Issues
- Found while verifying PR #10 fixes (`winstonjthinker/ChemgleeERP#10`), merged `2dceb02`. Not a PR #10 regression — pre-existing on `main`.

## References
- Commit `94b2415` on `experimental`.
- `reports/ChemgleeERP-2026-12-13-pr10-code-review-and-merge.md`
- ADR 0033 (`backend/apps/accounting/services/vat.py`, commit `99a163e`).

---

**Resolved By:** Claude Sonnet 5 (Claude Code)
**Time to Resolution:** Same session as found
