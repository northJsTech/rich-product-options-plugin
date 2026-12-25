---
description: Create a Rich Product Options option set for a product from a short brief
argument-hint: "[product and what buyers choose]"
---

Create product options for: $ARGUMENTS

1. Call `rpo_get_started`. Note the version new sets get and the capabilities.
2. Find the product with `rpo_search_products` (never guess ids) and check `rpo_get_product_option_coverage` for an existing set.
3. Call `rpo_recommend_setup` (goal in English). Present the setups with why, price warnings and your recommendation, ask its questions, and let the merchant choose. Without a match, pick types with `rpo_get_option_types`.
4. Plan one `create_set` with targeting and options (give each option a `ref`). Prices in cents; ask the merchant for prices you don't know.
5. Explain the plan in plain words (its `explanation`), with the example price. Fix errors and plan again.
6. Apply after the merchant agrees, then share `rpo_get_preview_link`. The set stays DRAFT until the merchant asks to publish.
