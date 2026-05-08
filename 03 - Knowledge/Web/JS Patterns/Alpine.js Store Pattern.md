# Alpine.js Store Pattern

**Source:** `shopify-theme/scripts/alpine-stores.js`

See [[Shopify Alpine.js Localization]] — Alpine store for async data.

## Pattern
```js
window.addEventListener('alpine:init', () => {
  Alpine.store('myStore', {
    data: null,
    async init() {
      try {
        this.data = await fetch('/api/data.json').then(r => r.json())
      } catch { this.data = 'FALLBACK' }
    },
  })
  Alpine.store('myStore').init()
})
```

## Template usage
```html
<div x-data>
  <span x-text="$store.myStore.data"></span>
</div>
```
