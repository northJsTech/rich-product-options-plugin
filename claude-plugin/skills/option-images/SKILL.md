---
name: option-images
description: Link a Shopify product's images to option choices in Rich Product Options, so picking a color or material shows its photos. Use for "show the right photo when a buyer picks…" requests.
---

# Option images

1. Read the choices from `rpo_get_set` (or from the set you are about to create).
2. `rpo_get_product_images` with the product id and those `choices`. `matches` are certain (linked variant or alt text).
3. For `unmatchedChoices`, open the image URLs and look. Match only what you can clearly see, and list the matches you made by eye so the merchant can check them. Never guess between similar shades.
4. Plan `set_option_images` with the media ids. In a plan that creates the set, use `new:1` and put this operation after `create_set`.

`PLAN_CAPABILITY` means the store has not allowed the app to write products: the merchant approves it in the set's Option images step.
