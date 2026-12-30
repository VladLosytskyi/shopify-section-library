# Shopify section library

Reusable product page sections, a bundle selector and a custom cart drawer. Copy is placeholder text, so nothing is tied to one brand or store.

## What's here

**Sections** (`sections/`, added from the theme editor, search "Lib")

| File | What it does |
|---|---|
| `lib-cart-drawer` | Cart drawer: free shipping bar, tier switcher, free gifts, add-ons, savings |
| `lib-ticker` | Endless scrolling strip of icons and text |
| `lib-real-results` | Review carousel with before/after or single photos |
| `lib-mechanism` | Root cause, why the usual fix fails, your fix |
| `lib-ingredients` | Swipeable ingredient or feature cards |
| `lib-comparison` | Us vs. them table |
| `lib-guarantee` | Guarantee with a badge and image |
| `lib-text-reviews` | Text-only reviews with Show More on mobile |
| `lib-five-reasons` | "5 Reasons" card carousel |
| `lib-science` | Numbered timeline that lights up on scroll |
| `lib-journey` | Week-by-week results timeline |
| `lib-two-paths` | With vs. without cards |
| `lib-hero` | Homepage hero with a customer quote |

**Inline blocks** (`inline-blocks/`, pasted into "Custom liquid" blocks on the product page, in this order)

1. `headline-block.liquid`: headline, live price, bullets
2. `stock-note.liquid`: small icon and one line
3. `bundle-selector.liquid`: 1, 2 or 3 units with free gifts
4. `sticky-add-to-cart.liquid`: bar that appears after the product section

Each one has an `EDIT HERE` area at the top.

**Snippet**: `snippets/lib-fonts.liquid` loads the fonts and ticker icons.

## Add it to a new store

Work on a copy of the theme (Online Store > Themes > ... > Duplicate).

1. In **Edit code**, create the files you want in `sections/` and `snippets/` with the same names, and paste the contents.
2. In `layout/theme.liquid`, inside `<head>`, add `{% render 'lib-fonts' %}`.
3. In `layout/theme.liquid`, right above `</body>`, add `{% section 'lib-cart-drawer' %}`.
4. In the theme editor, open **Lib Cart Drawer** and pick your main product. Everything else there is optional.
5. On the product page, hide the theme's Buy buttons block and paste in the inline blocks.
6. Add the other sections and replace the placeholder copy.

## Set up the bundle

The bundle selector only displays prices. What the customer pays comes from Shopify, so these must match.

1. **Tier discounts.** In Discounts, create two automatic "Amount off products" discounts on the main product: one with a minimum quantity of 2 and one with a minimum of 3. Shopify applies the better one.
2. **Same percentages in the block.** Set `discount_2` and `discount_3` in `bundle-selector.liquid` to the same numbers.
3. **Free gifts.** For each gift, make a second product priced at $0, with the normal price as its compare-at price. Pick it as "Free gift" in the cart settings. Pick the paid version as the add-on, and put the paid version's handle in `bundle-selector.liquid`.
4. **Hide the $0 products** from collections and search so nobody orders them alone.
5. **Free shipping.** The amount in the cart settings must match your real shipping rates.

Then place a test order at each tier and compare the total with the tile.

## How the pieces connect

- `bundle-selector` calls `window.LibCart.setTier(1 | 2 | 3, { open: true })`.
- `lib-cart-drawer` empties the old tier, adds the new one with its gifts and bonus, then opens.
- `headline-block` follows the selected tile's price.
- `sticky-add-to-cart` scrolls up to the bundle on tier 1 and adds to cart on tiers 2 and 3.
- Buttons in the other sections link to `#bundle` unless you set a link.
- Any element with `data-lib-cart-open` opens the drawer.

## Good to know

- One-time purchases only; there is no subscription support.
- One main product per store in the bundle and cart. Other products can still be added normally.
- The cart count in the header updates by itself on Dawn-based themes. On others it may update only after a page load.
- Use only real reviews, ratings and stock claims.
