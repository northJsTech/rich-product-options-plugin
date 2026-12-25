---
name: product-options-design
description: Choose the right Rich Product Options option types and layout for a Shopify product (dropdown vs swatch vs buttons, text inputs, uploads, required vs optional, conditional logic). Use when designing or reviewing an option set.
---

# Designing product options

Always start a session with `rpo_get_started`, then read `rpo_get_option_types` (filter by the set's `version`). Never guess a type id or a setting key.

## Picking a type

| Buyer chooses…                                | Use                                                            | Why                                  |
| --------------------------------------------- | -------------------------------------------------------------- | ------------------------------------ |
| one of 2–5 visual choices (colors, materials) | `swatch` or `button`                                           | choices visible at a glance          |
| one of many (6+)                              | `dropdown` / `dropdown-thumbnail`                              | keeps the page short                 |
| yes/no add-on (gift wrap)                     | `checkbox` or `switch`                                         | one click                            |
| several add-ons                               | `checkbox` (multi)                                             | with `minLimit`/`maxLimit` if needed |
| short text (name, initials)                   | `text-box`                                                     | `per-char` pricing works here        |
| long text (message)                           | `text-area`                                                    | `per-line` pricing works here        |
| a file (logo, photo)                          | `file-upload`                                                  | uploads go to Shopify Files          |
| a number / size                               | `number-field`, `range-slider`, `measure`                      | numeric conditions work on these     |
| a date                                        | `date-time` / `date-range`                                     | cut-off rules available              |
| static info                                   | `heading`, `paragraph`, `divider`, `size-chart`, `popup-modal` | no answer, no price                  |

## Good option sets

Every set you create is V2. Never create or offer a V1 set; `rpo_get_option_types` lists the V2 types.

- Put the most important choice first; group related options with `option-group` (V2: one `groupLayout` per set).
- Mark only truly necessary options `required`. A required option that a condition always hides blocks Add to cart.
- Use conditions (`set_conditions`) to show follow-up fields only when relevant (show "Engraving text" only when "Add engraving" is checked).
- Keep option names short and buyer-facing (`nameProduct`); `nameCart` is what shows in the cart and order.
- Refer to options and values by your own `ref` or their exact names; the server creates every id.
- New sets are always DRAFT. Check `rpo_get_preview_link` before asking the merchant to publish.
- Never add prices to, change, or duplicate the theme's Add to cart button; the widget shows its own price summary.
