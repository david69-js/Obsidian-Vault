# Intersection Observer Animations

**Source:** `shopify-theme/scripts/animations.js`

See [[Shopify Intersection Observer]] — extracted as reusable pattern.

```js
const observer = new IntersectionObserver((entries) => {
  entries.forEach(entry => {
    if (!entry.isIntersecting) return
    entry.target.classList.add('visible')
  })
}, { threshold: 0.4 })

document.querySelectorAll('.waypoint').forEach(el => observer.observe(el))
```

## Reusable as utility
```js
function observeElements(selector, options = { threshold: 0.4 }) {
  const els = document.querySelectorAll(selector)
  if (!els.length) return
  const observer = new IntersectionObserver((entries) => {
    entries.forEach(e => { if (e.isIntersecting) e.target.classList.add('visible') })
  }, options)
  els.forEach(el => observer.observe(el))
}
```
