---
description: Build an option set from one of the 102 Rich Product Options V2 templates
argument-hint: "[product or category]"
---

Use a template for: $ARGUMENTS

1. `rpo_get_started`, then `rpo_search_templates` with the product's title/type/tags. Present the top 3 with why each fits and what needs adjusting.
2. After the merchant picks one, `rpo_get_template` to read its options.
3. `rpo_create_set_from_template` (or `rpo_plan_changes` with `create_set` + `fromTemplateId`) with the product's targeting and any extra options.
4. Review the plan with the merchant, apply, and share the preview link. New sets are DRAFT.
