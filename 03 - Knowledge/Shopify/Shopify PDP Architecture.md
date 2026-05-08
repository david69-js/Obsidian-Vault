# Shopify PDP Architecture — Multi-Variant System

**Source:** `Parks-Project-Theme` — 33 product template variants

Arquitectura de PDP con múltiples variantes de template para diferentes tipos de producto.

## Template Routing

Shopify permite templates por sufijo: `product.SUFIXO.liquid`.

```
product.liquid                          → default
product.pdp-featured.liquid             → featured products
product.pdp-rebuild1.liquid             → rebuild v1
product.pdp-rebuild3.liquid             → rebuild v3
product.pdp-buttons.liquid              → button-style options
product.pdp-accordion.liquid            → accordion-style options
product.pdp-buttons-swatches-accordions → combo
product.pdp-coming-soon.liquid          → coming soon
product.pdp-featured-bundle.liquid      → bundles
product.pdp-featured-giftcard.liquid    → gift cards
product.pdp-featured-shoes.liquid       → shoes
product.pdp-featured-vintage.liquid     → vintage
product.essential.liquid                → essential
product.quickshop.liquid                → quick shop modal
```

## Section Composition Pattern

Cada PDP template renderiza sections específicas:

```liquid
{% section 'product-essential-rebuild3' %}    <!-- Gallery + options + form -->
{% section 'product-tabs' %}                   <!-- Yotpo reviews -->
{% section 'product-related' %}                <!-- Related products -->
{% section 'product-giveback' %}               <!-- Giveback info -->
```

## Neptune Product Section Pattern

```liquid
<script>
  window.Product = {{product|json}};
  window.lang = Object.assign(window.lang || {}, {
    products: { product: {
      add_to_cart: {{ 'products.product.add_to_cart' | t | json }},
      sold_out: {{ 'products.product.sold_out' | t | json }},
    }}
  })
</script>

<section neptune-product='{% include 'neptune-product-options-json'%}'>
  <!-- Gallery -->
  <div class="w-100 w-55-l">{% render 'pdp-slide' %}</div>

  <!-- Essentials -->
  <div class="w-100 w-45-l">
    <h1>{{ product.title }}</h1>
    {% form 'product', product %}
      <div neptune-liquid="{topic:'ProductOptions'}">
        {% raw %}
          {% for option in product.options_with_values %}
            <select neptune-option onchange="Neptune.product.option(this)">
              {% for value in option.values %}
                <option>{{ value }}</option>
              {% endfor %}
            </select>
          {% endfor %}
        {% endraw %}
      </div>
      <button type="submit">{{ 'products.product.add_to_cart' | t }}</button>
    {% endform %}
  </div>
</section>
```

## Key Pattern: `neptune-liquid` para opciones
Renderiza dinámicamente las opciones del producto. Usa `{% raw %}` para que Liquid del servidor no procese el template Neptune.

## Key Pattern: Product JSON global
```html
<script>window.Product = {{product|json}};</script>
```
Expone el producto completo como objeto JS global para uso por Neptune y otros scripts.
