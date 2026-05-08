# Intersection Observer — Shopify Animations

**Source:** `shopify-theme/scripts/animations.js`

Simple scroll-triggered reveal using Intersection Observer.

```js
window.addEventListener('load', function () {
  const observerOptions = { threshold: 0.4 }
  const waypoints = document.querySelectorAll('.waypoint')

  if (!waypoints.length) return

  const observer = new IntersectionObserver(function (entries) {
    entries.forEach((entry) => {
      if (!entry.isIntersecting) return
      entry.target.classList.add('visible')
    })
  }, observerOptions)

  waypoints.forEach((waypoint) => observer.observe(waypoint))
})
```

## How it works
1. Waits for `window.load` (all assets loaded)
2. Finds all `.waypoint` elements
3. When a waypoint is 40% visible (`threshold: 0.4`), adds `.visible` class
4. CSS transition/animation on `.waypoint.visible` handles the visual effect

## Reuse
Add class `.waypoint` to any element you want to animate on scroll. Define the animation in CSS:
```css
.waypoint { opacity: 0; transform: translateY(20px); transition: all 0.6s ease; }
.waypoint.visible { opacity: 1; transform: translateY(0); }
```
