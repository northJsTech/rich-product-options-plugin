---
description: Upgrade a V1 option set to the V2 widget (one-way, merchant consent required)
argument-hint: "[set]"
---

Upgrade to V2: $ARGUMENTS

1. `rpo_get_started`: V2 must be enabled for the store, otherwise stop (`V2_DISABLED`).
2. `rpo_get_set` to confirm it is V1, and explain what V2 adds (price formulas, quantity tiers, designs, personalizer) and that **the upgrade can't be undone**.
3. Only after an explicit yes: plan `upgrade_widget_version`, show the plan and share its `approvalUrl`; the merchant applies it by pressing Save there.
4. Share the preview link so the merchant checks the storefront before publishing.
