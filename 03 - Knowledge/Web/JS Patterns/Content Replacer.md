# Content Replacer

**Source:** `shopify-theme/scripts/content-replacer.js`

DOM content replacement pattern.

```js
document.addEventListener('DOMContentLoaded', function () {
  const replacements = [
    { selector: '.old-class', newHTML: '<span>New content</span>' },
    { selector: '[data-replace]', newHTML: '<div>Replaced</div>' },
  ]
  replacements.forEach(({ selector, newHTML }) => {
    document.querySelectorAll(selector).forEach(el => {
      el.innerHTML = newHTML
    })
  })
})
```

## Use cases
- A/B testing content variants
- Replacing placeholder text after data loads
- Dynamic translations
