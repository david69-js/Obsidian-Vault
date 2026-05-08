# Parks Project Theme

**Store:** parksproject.myshopify.com  
**Repo:** `../GIT-PROJECTS/Parks-Project-Theme/`  
**Dev:** david@studio31.io

---

## ¿Qué es?

Tema Shopify 2.0 masivo y muy customizado para **Parks Project**, una tienda de ropa/estilo de vida con temática de parques nacionales. Es uno de los temas más complejos del vault por su cantidad de variantes de producto, integraciones y frameworks propios.

## Stats
| Dimensión | Cantidad |
|-----------|----------|
| Sections | 161 |
| Snippets | 731 |
| Templates | 97 (+8 customer) |
| Layouts | 8 |
| Assets | 232 |
| Locales | 52 (25 idiomas) |

---

## Arquitectura General

### Layouts
- **`theme.liquid`** (873 lines) — layout principal. Carga ~50+ scripts de tracking/analytics
- **`theme.hoox.landing.liquid`** — layout para la submarca **Hoox**
- **`theme.shogun.landing.liquid`** — layout para páginas builder con Shogun
- **`checkout.liquid`** + variante con Clarity tracking
- **`gift_card.liquid`**, **`password.liquid`**, **`now-live.liquid`**

### Template System
33 variantes de producto, 18 de colección, 23 de página. Usa **template suffixes** para PDPs especializados:
```
product.pdp-featured.liquid
product.pdp-rebuild1.liquid
product.pdp-buttons-accordion.liquid
product.pdp-coming-soon.liquid
...
```

### Frameworks
- **Neptune Engage** — framework frontend event-driven propio. Usa atributos `neptune-engage`, `neptune-liquid`, `neptune-brig`, `neptune-product` para UI reactiva sin Vue/React.
- **ATB (Ajax Theme Builder)** — sistema de builders dinámicos para secciones
- **Shogun** — page builder visual

---

## Sistema de PDP (33 variantes)

El tema tiene **3 generaciones de PDP** conviviendo:

| Generación | Template suffix | Section |
|-----------|----------------|---------|
| Original | `.pdp-featured` | `featured-product-detail.liquid` |
| Rebuild v1 | `.pdp-rebuild1` | `product-essential-rebuild.liquid` |
| Rebuild v3 | `.pdp-rebuild3` | `product-essential-rebuild3.liquid` |
| Baseline | (default) | `product-essential-baseline.liquid` |
| Bundles | `.pdp-featured-bundle` | `featured-product-detail-bundle.liquid` |
| Gift cards | `.pdp-featured-giftcard` | `feature-product-detail-giftcard.liquid` |
| Coming Soon | `.pdp-coming-soon` | `product-essential-coming-soon.liquid` |
| Shoes | `.pdp-featured-shoes` | `featured-product-detail-shoes.liquid` |
| Vintage | `.pdp-featured-vintage` | `featured-product-detail-vintage.liquid` |

Cada PDP renderiza: gallery (`featured-product-gallery`), essential details (`product-essential-*`), tabs/reviews (`product-tabs`), related (`product-related`), giveback (`product-giveback`).

---

## Neptune Engage Framework

Framework frontend propio basado en atributos HTML. No usa Vue/React.

### Patrones
```html
<!-- Modal trigger -->
<button neptune-engage="{
  on:click,
  targets: [{
    selector:body,
    attributes:[{ att:data-active-modal, set:modal--quickshop }]
  }]
}">Open</button>

<!-- Liquid template loading -->
<div neptune-liquid="{topic:'SearchResults', url:'/search/suggest.json?q='+value}"></div>

<!-- Keyboard trap -->
<div neptune-brig="keys:[Tab,9]">
```

### Config
```js
window.Neptune = {};
Neptune.config = {
  lang: { products: { product: { add_to_cart: "Add to Cart" } } },
  file_url_base: "...",
  asset_url_base: "..."
};
```

---

## Integraciones (20+)

| Tipo | Servicios |
|------|-----------|
| Analytics | TriplePixel/TripleWhale, Google Analytics, Google Ads, Microsoft Clarity, Hotjar, SpeedCurve RUM, Bing UET, LinkedIn Insight |
| Personalización | Nosto, Visely AI (6 widgets: recommendations, trending, FBT, recently viewed, most popular, new arrivals) |
| Reviews | Yotpo (widgets, modal reviews, write review form, featured reviews, bottom line stars) |
| Email/SMS | Klaviyo, SMSBump |
| Page Builder | Shogun (sections, optimizer, custom HTML) |
| Cross-border | Global-e (country switcher, checkout, tracking) |
| Apps | Quantity Breaks Now, Revy Bundles, ELSPW (lead times), Pledge.to round-up, Zendesk, Pandectes GDPR, TrueVault Polaris, SchemaAPP, CHEQ click fraud, WKND.ai, Visually.io |
| Checkout | Shopify Plus checkout, Clarity tracking variant |

---

## Submarca Hoox

Hoox es una submarca/variante con su propio set completo de secciones (20+ sections, 9 JS, 18 CSS):

`hoox-header`, `hoox-footer`, `hoox-hero`, `hoox-shop`, `hoox-collections`, `hoox-promo-bar`, `hoox-sticky-bar`, `hoox-usp`, `hoox-why`, `hoox-mission`, `hoox-cta-banner`, `hoox-comparison-table`, `hoox-faq`, `hoox-reviews`, `hoox-newsletter`, `hoox-ugc`, `hoox-press-bar`, `hoox-value-props`

Layout propio: `theme.hoox.landing.liquid` (1242 lines).

---

## Gift Finder

Sistema de búsqueda de regalos por filtros:
- **Sets de filtros** con opciones (checkboxes o radio buttons)
- Exclusión/inclusión por colección
- Bloques de slideshow promocionales
- Grid de tarjetas de regalo

---

## Snippets Clave

| Snippet | Rol |
|---------|-----|
| `product-card-grid.liquid` | Card de producto con lazyload, responsive images |
| `search-bar.liquid` (329 lines) | Search bar con sugerencias de productos y colecciones vía Neptune |
| `drawer-cart.liquid` (177 lines) | Items del carrito deslizable con AJAX |
| `cart-popup.liquid` (44 lines) | Popup "Added to cart" |
| `quantity-breaks-now.liquid` (580 lines) | Quantity breaks app |
| `neptune.config.liquid` | Config del framework Neptune |
| `nosto-tagging.liquid` (175 lines) | Tagging de personalización Nosto |
| `klaviyo-traking.liquid` | Tracking Klaviyo (Viewed Product, Added to Cart) |
| `facets.liquid` | Filtros de colección |
| `fonts.liquid` | Carga de tipografía (6 familias custom) |
| `shogun-*.liquid` | Integración Shogun page builder |

---

## Tipografía Custom
- **BrandonGrotesque** (Black, Bold)
- **CourierPrime** (Regular, Italic, Bold, BoldItalic)
- **SouvenirITCbyBT** (Light, LightItalic, Demi, DemiItalic)
- **Splendid66**, **SignalNo1D**
- **HelveticaNeue** (5 variantes), **NeuHelveticaLight**
- **OratorStd**, **SpoghettiWestern**

---

## Shopify CLI Commands
```bash
shopify login --store parksproject.myshopify.com
shopify theme serve --theme-editor-sync
shopify theme push --theme THEME_ID
shopify theme pull --live --only templates/*.json --only config/*.json --only snippets
```

## Extracted Knowledge
- [[03 - Knowledge/DevOps/Git Flow Workflow]]
- [[03 - Knowledge/Shopify/Shopify Liquid]]
- [[03 - Knowledge/Shopify/Shopify Cart Drawer Pattern]]

[[01 - Projects/_Index|← All Projects]]
