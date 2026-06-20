# Noon-Inspired Ecommerce Home Design

## Goal

Create a single-page ecommerce homepage prototype inspired by Middle Eastern marketplace homepages such as noon. The page should feel like a dense, deal-driven shopping portal with a yellow top bar, prominent search, category navigation, promotional modules, product cards, and mobile-friendly navigation.

The implementation must use original placeholder branding, product names, colors, and copy. It should not copy noon's logo, exact text, product imagery, or proprietary assets.

## Scope

Build one standalone HTML page named `noon-inspired-home.html` in the workspace root. It should work by opening the file directly in a browser and should not require a build step, server, backend, or external package install.

## Visual Direction

- Bright yellow primary header with compact ecommerce navigation.
- Dense marketplace layout optimized for scanning deals.
- Region-aware cues such as Dubai delivery, AED pricing, fast delivery, and pay-later messaging.
- Original brand placeholder, for example `souqly`, to avoid impersonating noon.
- Clean cards, square-ish corners, sharp retail spacing, and high contrast.

## Layout

Desktop layout:

- Top utility strip for delivery region, language, support, and app prompt.
- Main header with brand, location, search bar, account, wishlist, and cart.
- Horizontal category navigation.
- Hero commerce band with left category menu, central rotating promotional banner, and right deal/service tiles.
- Category shortcuts with icon-like badges.
- Product sections for best deals, recommended picks, and fast delivery.
- Footer with marketplace service links and payment notes.

Mobile layout:

- Condensed header with brand and cart.
- Full-width search bar below the brand row.
- Horizontal scroll categories.
- Single-column hero stack.
- Two-column product grid.
- Fixed bottom navigation for Home, Categories, Deals, and Cart.

## Interactions

- Search input filters visible product cards by title/category.
- Category pills switch the featured product set.
- Add-to-cart buttons increment the cart counter.
- Hero banner rotates between multiple promotion slides and supports manual dot navigation.
- Countdown strip shows a simple live countdown for the daily deal.

## Data Model

Use in-page JavaScript arrays for products and hero slides. Product objects should include title, category, price, old price, rating, badge, delivery label, and a simple visual swatch/emoji-like icon made with CSS/text rather than external images.

## Accessibility And Responsiveness

- Buttons and interactive controls must have clear labels.
- Text must fit inside cards and buttons at mobile and desktop widths.
- Layout must avoid overlapping content.
- Color contrast should remain readable against yellow and dark text.
- The page should remain usable without external assets.

## Acceptance Criteria

- `noon-inspired-home.html` opens directly in a browser.
- Header, search, categories, hero, product grids, cart counter, and footer are visible.
- Search filtering, category switching, banner dots, countdown, and cart increment work.
- Desktop and mobile layouts are coherent.
- No real noon logo, copied product images, or proprietary visual assets are used.

