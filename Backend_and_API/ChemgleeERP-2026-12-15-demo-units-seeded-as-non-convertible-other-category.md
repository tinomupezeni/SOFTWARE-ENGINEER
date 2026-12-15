# Demo's pc/kg/L units could end up non-convertible ("other" category), breaking packaging

**Date:** 2026-12-15
**Project:** ChemgleeERP
**Environment:** Development (backend, demo seed)
**Severity:** Medium
**Status:** Resolved

## Summary
`apps/inventory/services/units.py::unit_for_code()` silently registers any unit code nobody has defined yet as a
bare, non-convertible `category="other"` row the first time something uses it. The demo seed (`demo/master.py`)
never called `inventory.install_standard_units()` (the idempotent call that gives `pc`/`kg`/`L`/etc. their real,
convertible categories), so whether a product's stock unit ended up properly categorised depended entirely on
migration `0004_seed_units_and_stock_sequence.py` having already inserted the row before the first product used
it — true on a brand-new test database, but not guaranteed in a shared test session where an earlier test had
already created/altered the units table. Defining a packaging (ADR 0022) on a demo product then failed with
`uom_not_convertible`: *"FG-DWL750's stock unit pc has no size, so packages of it cannot be converted."*

## Symptoms
- `demo/tests/test_seed_demo.py::test_seed_demo_end_to_end`, run alone, passed.
- The same seed, run as part of the full `verification/` suite, failed every test that calls `seed_demo`:
  `CommandError: ... POST /inventory/products/16/packagings answered 400 ... uom_not_convertible ... stock unit pc
  has no size`.

## Investigation Steps

### 1. Initial Diagnosis
Added the first demo flow ever to call `inventory.define_packaging` (for the new WP-A packaging/packing scenario).
It worked in isolation but failed the moment the whole `verification/` suite ran together.

### 2. Root Cause Analysis
Traced `uom_not_convertible` to `apps/inventory/services/packaging.py`'s `stock.category == "other"` guard, then to
`unit_for_code()`, which creates an unrecognized code as `category="other"` the first time it's looked up. The
demo never called `install_standard_units()`, which seeds `pc`/`kg`/`L`/etc. as their real categories
(count/mass/volume). Whether a fresh demo run already had those rows with the right category depended on
migration 0004 having run first in that test database — a side effect of migration timing, not something the
demo controlled.

### 3. Key Findings
- Every existing finished good in the demo also uses `uom="pc"`, but none of them had ever defined a packaging, so
  this gap was invisible until the first packaging call.

## Root Cause
The demo seed relied on an unenforced ordering assumption (a migration happens to seed unit categories before the
first product needs them) instead of calling the idempotent, public `install_standard_units()` itself.

## Prevention / Rule
**Guardrail:** any seed or onboarding script that creates products before using `inventory.define_packaging` (or
anything else that cares about a unit's category) should call `install_standard_units()` explicitly first, the
same way real onboarding would, rather than relying on migration timing.

## Solution

### Immediate Fix
`demo/master.py::create_catalogue()`: call `install_standard_units()` (already public, already idempotent) before
creating any product.

```bash
cd backend && pytest demo/tests/test_seed_demo.py verification/ -q
```

### Long-term Fix
None further needed.

## Prevention
- [ ] Configuration changes needed — none
- [ ] Monitoring/alerts to add — none
- [ ] Documentation to update — none
- [x] Code changes required — done (see Immediate Fix)

## Related Issues
Found while implementing the WP-A ADR 0022 (packaging/packing) demo scenario — see
`reports/ChemgleeERP-2026-12-15-demo-packaging-and-packing-wp-a-adr-0022.md`.

## References
- `backend/demo/master.py`
- `backend/apps/inventory/services/units.py`, `backend/apps/inventory/services/packaging.py`
- ADR 0022 (packaging, bottle → case → pallet)

---

**Resolved By:** Claude (session with user)
**Time to Resolution:** ~20 minutes once isolated vs. full-suite behaviour diverged
