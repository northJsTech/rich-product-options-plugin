---
name: calculate-logic
description: Write V2 Calculate logic for Rich Product Options - price formulas, steps, rules, quantity tiers, lookup tables, shop rates, rounding, minimums, SKU templates and saved tests - with formula text the server parses. Use for made-to-measure pricing, area/perimeter prices, tiers and any "price = …" request on a V2 set.
---

# Calculate logic (V2 only)

Calculate lives in the set's `settings.calc`. Only V2 sets have it; a V1 set returns `VERSION_MISMATCH` (suggest `upgrade_widget_version` only with the merchant's explicit consent, it is one-way).

## Before writing

- `rpo_get_calc_reference`: functions (ROUND, CEILING, MIN, MAX, IF, TABLE, TIER, CONVERT, DAYS …), operators, refs, rule groups, templates and semantics.
- `rpo_get_calc_library`: shop-wide rates (`rate:<id>`) and global tables.
- Try a calc template first (area, letters, rolls, boxes, feet, grid, waste, rush, minimum, stickers, perimeter, volume).

## Writing formulas

- Write formula **text**, e.g. `Width * Height * rate:sqft`, using option names; never raw AST or uids.
- Check every formula with `rpo_validate_formula` before planning.
- Semantics follow Calculator AI: `-2^2 = 4`, `%` is modulo, empty answers count as 0 in comparisons, a final price that is not finite is an error (price hidden, Add to cart blocked), never $0.
- Price `mode`: `add` (on top of the variant price) or `replace`; `scope`: `unit`, `line` or `order`.
- Minimum/maximum apply to the line total; rounding can be `.99`, `.95`, `.00` or whole units.

## Always add saved tests

Every price formula gets at least two named tests (`set_calc_tests`): a normal case and an edge (minimum, tier boundary, table edge). The plan runs them (`calcTests`) and `rpo_run_calc_tests` re-runs them.

## Checkout

If `calcCheckoutEnabled` is false in `rpo_get_started`, the widget shows the formula price but checkout won't charge it (`PLAN_CAPABILITY`). Tell the merchant before applying. Shop library changes affect every set that uses them and need explicit confirmation.
