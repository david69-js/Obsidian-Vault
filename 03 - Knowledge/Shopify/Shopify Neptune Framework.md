# Neptune Engage Framework

**Source:** `Parks-Project-Theme` — custom frontend framework

Framework frontend event-driven propio, sin Vue/React. Usa atributos HTML para declarar comportamiento reactivo.

## Config
```js
// neptune.config.liquid
window.Neptune = {};
Neptune.config = {
  lang: {
    products: {
      product: {
        add_to_cart: {{ 'products.product.add_to_cart' | t | json }},
        sold_out: {{ 'products.product.sold_out' | t | json }},
        quantity: {{ 'products.product.quantity' | t | json }}
      }
    }
  },
  file_url_base: "{{'NEPTUNE'|file_url|split:'NEPTUNE'|first}}",
  img_url_base: "{{ settings.favicon | img_url | split: '/' | first}}",
  asset_url_base: "{{'NEPTUNE'|asset_url|split:'NEPTUNE'|first}}"
};
```

## Atributos principales

### `neptune-engage` — Eventos
```html
<button neptune-engage="{
  on:click,
  targets: [{
    selector:body,
    attributes:[{ att:data-active-modal, set:modal--quickshop }]
  }]
}">Abrir modal</button>
```
Soporta: `on:click`, `on:keyup`, `which:27` (Escape), múltiples targets.

### `neptune-liquid` — Template loading dinámico
```html
<div neptune-liquid="{topic:'SearchResults', url:'/search/suggest.json?q='+value}"></div>
```
Carga un template Liquid vía AJAX y lo renderiza en el elemento.

### `neptune-brig` — Keyboard trapping
```html
<div neptune-brig="keys:[Tab,9]">
```
Trap focus dentro de modales/drawers.

### `neptune-product` — Product options
```html
<section neptune-product='{% include 'neptune-product-options-json'%}'>
```
Maneja opciones de producto, variantes, y add-to-cart.

## Neptune JS API
```js
Neptune.liquid.load('SearchResults', 'url:/search/suggest.json?...');
Neptune.liquid.load('SearchCollections', 'url:/search/suggest.json?...');
Neptune.product.option(this); // handle option change
```

## Patrón: Cerrar modal con Escape
```html
<div neptune-brig="keys:[Tab,9]"
     neptune-engage="{
       on:keyup, which:27,
       targets:[{
         selector:body,
         attributes:[{ att:data-active-modal, set:_remove }]
       }]
     }">
```
