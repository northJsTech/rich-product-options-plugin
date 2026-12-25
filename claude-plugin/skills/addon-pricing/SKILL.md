---
name: addon-pricing
description: Price Rich Product Options add-ons correctly - price modes (unit, once, percent, per-char, per-line), selection pricing, per-value discounts and linked add-on products - and verify with a price simulation. Use for any price change on option values.
---

# Add-on pricing

Prices are **integer cents** in the shop currency. Percent mode uses **basis points** (1000 = 10%). The storefront never sends prices: checkout charges from the published price map, so a price exists only after the plan is applied and published.

## Price modes (`priceMode` on a value)

- `unit`: added per product unit (quantity 3 → charged 3×).
- `once`: flat, once per cart line.
- `percent`: a share of the variant price (basis points).
- `per-char`: per character typed (text-box, text-area only).
- `per-line`: per line typed (text-area only).

`rpo_get_option_types` lists the allowed modes per type; a wrong one returns `PRICE_MODE_NOT_ALLOWED`.

## Other tools

- **Selection pricing** (`set_selection_pricing`): "pick N or more → +price". Rules don't stack; the highest threshold met wins.
- **Value discounts** (`set_value_discounts`): `fixed` (cents) or `percentage` (bps, max 10000), only on `unit`/`once` prices.
- **Linked add-on products** (`link_addon_variants`): a value adds a real variant as its own cart line. Variant ids come from `rpo_search_products`, never invented.
- **Bulk changes** (`update_prices`): always show the merchant the table first; bulk price changes need explicit confirmation.

## Workflow

1. `rpo_get_set` (view `draft`) to see current prices.
2. `rpo_plan_changes` with `set_values` (mode `patch`, values by label/ref).
3. Read `priceSimulation` in the plan: cheapest, most expensive and edge cases. Display and checkout must match.
4. Show the merchant the diff and one example total, then `rpo_apply_changeset`.
5. Charging line updates needs Shopify Plus (`lineUpdateEligible` in `rpo_get_started`); explain `PLAN_CAPABILITY` if it is false.
