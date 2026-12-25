---
name: v2-design
description: Style Rich Product Options V2 option sets - per-type designs, global colors/type/shape presets, group layouts and the price summary design - using catalog ids only. Use for "make the options look like my brand" requests on V2 sets.
---

# V2 design

Read `rpo_get_design_schema` (version 2): the design ids per type with the settings each design uses, summary designs, the 28 group layouts (`<layout>-<variant>`, default `stack-cards`), global colors/type/shape and color presets.

## Choosing

- **Type designs** (`set_designs` → `typeDesigns`): one design per option type for the whole set; `optionDesigns` overrides one option (by ref/name).
- **Globals** (`set_globals`): a color preset, or the brand's four seeds (background, text, primary, accent). Text pairs must reach 4.5:1 contrast; the plan warns below that.
- **Group layout**: one per set, only when the set has `option-group` options. The product column is ~400–460px wide: prefer stack or accordion; tabs/steps for 3–6 groups.
- **Price summary** (`summaryDesign`): collapse (default), receipt, equation, sticky or recap. The summary is always the widget's own block; never touch the theme's Add to cart button.

Use only ids from the schema; anything else returns `UNKNOWN_DESIGN` or `UNKNOWN_SETTING_KEY`. Preview with `rpo_get_preview_link` before publishing.
