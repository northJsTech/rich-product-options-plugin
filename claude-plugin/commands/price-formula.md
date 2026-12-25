---
description: Add a V2 price formula (Calculate) to an option set, with saved tests
argument-hint: "[set and formula in words]"
---

Add a price formula: $ARGUMENTS

1. `rpo_get_started` (V2 enabled? calc checkout on?) and `rpo_get_set` (the set must be V2).
2. `rpo_get_calc_reference` and `rpo_get_calc_library`. Try a calc template first.
3. Write the formula as text with option names; check it with `rpo_validate_formula`.
4. Plan `set_calc` (or `rpo_add_price_formula`) plus `set_calc_tests` with at least two named tests.
5. Show the printed formula, the tests and example prices. If calc checkout is off, say checkout won't charge it yet.
6. Share the plan's `approvalUrl`: price formulas are applied only by the merchant, pressing Save there. Then check `rpo_get_changeset`.
