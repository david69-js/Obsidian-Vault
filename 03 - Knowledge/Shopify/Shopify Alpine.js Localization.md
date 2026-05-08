# Alpine.js Store — Geo-localization

**Source:** `shopify-theme/scripts/alpine-stores.js`

Detects user's country/region via Shopify's browsing context API and stores it in an Alpine.js store.

```js
window.addEventListener('alpine:init', () => {
  Alpine.store('localization', {
    region: null,
    async init() {
      try {
        const response = await fetch(
          window.Shopify.routes.root +
          'browsing_context_suggestions.json' +
          `?country[enabled]=true&country[exclude]=${window.Shopify.country}` +
          `&language[enabled]=true&language[exclude]=${window.Shopify.language}`
        ).then((r) => r.json())
        this.region = response.detected_values.country.handle
      } catch (error) {
        this.region = 'US'
      }
    },
  })
  Alpine.store('localization').init()
})
```

## Usage in templates
```html
<div x-data>
  <span x-text="$store.localization.region"></span>
</div>
```

## Fallback
Defaults to `'US'` if the API call fails.
