---
name: personalizer
description: Set up the Rich Product Options V2 personalizer studio - print areas, paid sides, tools, text rules, surfaces, studio layout and launch button - through set_personalizer. Use for "let buyers design their own…" requests on V2 sets.
---

# Personalizer (V2 only)

Read `rpo_get_personalizer_schema` first: config keys, the tool ids and their settings, studio layouts (classic, studio, focus, filmstrip, steps, fillin), launch designs and defaults.

## Plan it

1. **Print areas**: one per printable side (front, back, sleeve). Width/height, bleed and safe margins; `surface` flat, cylinder (mugs) or arc.
2. **Areas per choice** (`areaSource` + `areasByValue`): e.g. a "Side" option whose values switch areas.
3. **Paid sides** (`links`, kind `sides`): a choice value that adds an area also carries its price on that value.
4. **Tools**: text, clipart, upload, shapes, draw… Rail (per print area) or top bar. Text rules: allowed characters, letter case, min/max characters, number ranges, curve, slots.
5. **Look and launch**: studio layout and colors (text contrast ≥ 4.5:1), launch button design, opens as fullscreen / dialog / sidebar.

## Rules

- `mockupUrl` images must be on `cdn.shopify.com` or the app's own assets.
- `{{ }}` in default text may use only known variables.
- Buyer uploads, design files, proofs and personalization text are private: the connector never returns them.
- The plan's normalized config is what is saved; unknown keys are rejected.
