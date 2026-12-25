---
description: Change add-on prices on a Rich Product Options option set and verify them
argument-hint: "[set and price change]"
---

Change add-on prices: $ARGUMENTS

1. `rpo_list_sets` to find the set, `rpo_get_set` (view `draft`) for current prices.
2. Plan `set_values` (mode `patch`) with prices in cents (percent in basis points). Use the addon-pricing skill for modes.
3. Show the before → after diff and the plan's price simulation (cheapest, most expensive, edge case).
4. Draft set: apply after a yes. Live set or bulk prices: share the plan's `approvalUrl`; the merchant applies it by pressing Save there.
