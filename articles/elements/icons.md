# Icons

Inline SVG icons from Iconify via the `x-icon` directive.

---

## Setup

Icons are included in `manifest.js` with all core modules, or can be selectively loaded.

<div x-code-group copy>

```html "All Modules (default)"
<script src="https://cdn.jsdelivr.net/npm/mnfst@latest/lib/manifest.min.js"></script>
```

```html "Selective"
<script src="https://cdn.jsdelivr.net/npm/mnfst@latest/lib/manifest.min.js"
    data-modules="icons"></script>
```

</div>

Manifest makes icons easy, providing access to over 200,000 open source icons from every major library, courtesy of <a href="https://iconify.design/" target="_blank" rel="noopener">Iconify</a>. Iconify's lightweight script is bundled into the above Manifest scripts. Icon data is fetched on first use from Iconify's API and cached in the browser, so allow Iconify's API hosts (`api.iconify.design`, `api.simplesvg.com`, `api.unisvg.com`) in a Content Security Policy and expect icons to need a connection the first time they load.

---

## Usage


Icons are inserted into any HTML element with the `x-icon` attribute.

<div x-code-group>

```html copy
<i x-icon="lucide:house"></i>
```

::: frame
<i class="h1" x-data x-icon="lucide:house"></i>
:::

</div>


Browse the <a href="https://icon-sets.iconify.design/" target="_blank" rel="noopener">Iconify library</a> for available icon values like the `lucide:house` example above. The letters before the colon are the icon library code (e.g. `lucide`), and the string after is the individual icon name (e.g. `house`). If an icon doesn't render, double check the value.

---

### Inline Icons

When an icon renders, a child SVG is generated at runtime within the parent element. This overwrites any other children of the parent element. To preserve children, place the `x-icon` attribute in its own child element like a `<span>` or `<i>` tag.

<div x-code-group>

```html copy
<h3><i x-icon="lucide:house"></i> Home</h3>
<button><span x-icon="lucide:house"></span> Home</button>
```

::: frame col !gap-6 text-base
<div class="h3"><span x-icon="lucide:house"></span> Home</div>
<button><span x-icon="lucide:house"></span> Home</button>
:::

</div>

---

### Dynamic Icons

Icons can be switched dynamically with Alpine expressions. Click the example button to swap icons. To change an icon after it has rendered, change the expression's value rather than editing attributes on the rendered element with script.

Iconify's own placeholders (`<span class="iconify" data-icon="lucide:house"></span>`) also render, including ones added to the page later. Editing `data-icon` or `data-rotate` on one after it has rendered does not redraw it; use `x-icon` for icons that change.

<div x-code-group>

```html copy
<div x-data="{ icon: 'lucide:house' }">
    <button @click="icon = icon === 'lucide:house' ? 'lucide:building' : 'lucide:house'" aria-label="Toggle" x-icon="icon"></button>
</div>
```

::: frame
<div x-data="{ icon: 'lucide:house' }">
    <button @click="icon = icon === 'lucide:house' ? 'lucide:building' : 'lucide:house'" aria-label="Toggle" x-icon="icon"></button>
</div>
:::

</div>

---

### Data Sources

`x-icon` can get its value from a [data source](/docs/framework/core-modules/local-data).

<div x-code-group copy>

```html "HTML"
<span x-icon="$x.example.icon"></span>
```

```json "example.json"
{
    "icon": "lucide:aperture"
}
```

::: frame
<span class="h1" x-icon="$x.example.icon"></span>
:::

</div>

---

## Styles

Icons are treated like text and inherit parent text properties like `font-size` and `color`.

Certain elements like [buttons](/docs/framework/elements/buttons) have unique styles to ensure icons always appear nicely inline, on their own, or alongside text.