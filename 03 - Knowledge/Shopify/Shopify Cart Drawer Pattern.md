# Shopify Cart Drawer — JS Architecture

**Source:** `shopify-theme/scripts/cart-drawer.js`

Full-featured cart drawer with upsells, gift messages, and funnel synchronization.

## Key Patterns

### Cart Data Layer
- `GET /cart.js` — get cart data
- `POST /cart/add.js` — add items
- `POST /cart/change.js` — change quantities
- `POST /cart/update.js` — update cart note (gift message)

### Upsell Integration
- Fetches suggested products from `/collections/suggested-products/products.json`
- Filters out items already in cart, unavailable items, and gift cards
- Adds `selling_plan` to subscription variants
- Sets `_drawer_upsell: 'true'` property for analytics

### Funnel Sync (Black Friday Promo)
```js
// Auto-syncs free funnel items based on multivitamin quantity
if (funnel.length == 0 && multivitamin.length > 0)
  addItemToCart(funnelVariantId, multivitaminQuantity, { _free_funnel: 'true' })
```

### Gift Messages
- Cart note stored via `POST /cart/update.js` with `{ note: message }`
- Toggle UI show/hide based on note presence

### Accessibility
- `trapFocus()` — locks tab navigation within drawer
- `Escape` key closes drawer
- `aria-expanded` toggled on trigger
- Page body `overflow: hidden` while drawer open

### Debounce
Custom `debounce()` utility for qty input keyup events (1s delay).

## Architecture
```
openDrawer()
  ├── getCartData()          → GET /cart.js
  ├── updateSuggestedProducts() → filter & render upsells
  ├── updateGiftMessage()    → restore note if exists
  ├── updateSubtotal()       → format & display
  ├── populateCartData()     → render items, attach events
  └── syncFunnelWithMultivitamin() → promo logic

closeDrawer()
  ├── remove visible class
  ├── restore body scroll
  └── toggle aria-expanded
```
