# HTML Version History

**Source:** `parks-functions/html-versiones/`

Comparative examples from HTML 2.0 to HTML5.

## HTML 2.0 (RFC 1866 — 1995)
- Basic structural tags: `<H1>`, `<P>`, `<OL>`, `<UL>`
- Inline: `<EM>`, `<STRONG>`, `<CITE>`, `<CODE>`, `<KBD>`
- Images: `<IMG SRC="..." ALT="...">` (no width/height)
- Links: `<A HREF="...">`
- Comments: `<!-- -->`

```html
<H1>Título</H1>
<P>Párrafo con <EM>énfasis</EM></P>
<OL><LI>Item<LI>Item</OL>
<A HREF="http://w3.org">W3C</A>
```

## HTML 3.2 (1997)
- Added `<TABLE>`, `<APPLET>`, `<SCRIPT>`
- More form elements
- Presentational attributes like `color`, `size` on `<FONT>`

## HTML 4.01 (1999)
- Separation of structure and presentation (CSS)
- `<DIV>`, `<SPAN>` for layout
- Enhanced forms with `<label>`, `<fieldset>`
- Deprecated `<FONT>`, `<CENTER>` in favor of CSS
- `<!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML 4.01 Transitional//EN">`

## HTML5 (2014)
- Semantic elements: `<header>`, `<section>`, `<article>`, `<footer>`
- Native `<video>`, `<audio>`
- New input types: `email`, `date`, `color`, `number`
- `<canvas>` for drawing
- `required` attribute on inputs
- JavaScript APIs: `localStorage`, `Canvas 2D`

```html
<header><h1>HTML5</h1></header>
<section>
  <form>
    <input type="email" name="email" required>
    <input type="date" name="fecha">
    <input type="color" name="color">
  </form>
</section>
<video controls><source src="video.mp4"></video>
<canvas id="c"></canvas>
<script>localStorage.setItem('key', 'value')</script>
```
