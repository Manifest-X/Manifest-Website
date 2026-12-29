# Color Modes

Apply light, dark, and system color modes.

---

## Overview

Manifest applies color modes by toggling a `dark` class on the `<html>` tag (and a `light` class otherwise). Any CSS variables or styles scoped under `.dark` override their light defaults. Users can switch modes through your UI with the `x-color` directive, or follow their operating system's preference. A chosen mode is saved in `localStorage` under the key `theme`.

---

## Setup

Color modes are included in `manifest.js` with all core modules, or can be selectively loaded.

<div x-code-group copy>

```html "All Modules (default)"
<script src="https://cdn.jsdelivr.net/npm/mnfst@latest/lib/manifest.min.js"></script>
```

```html "Selective"
<script src="https://cdn.jsdelivr.net/npm/mnfst@latest/lib/manifest.min.js"
    data-modules="color"></script>
```

</div>

---

## Modes

### Light/Default

The light mode is the default, picking up all variable and static colors not in a `.dark` declaration.

<div x-code-group>

```css "Variable"
:root {
    --color-page: #efefef;
}

.card {
    background-color: var(--color-page);
}
```

```css "Static"
.card {
    background-color: white;
}
```

</div>

See [theme](/docs/framework/styles/theme) styles for Manifest's suggested color variables.

---

### Dark

Use the `.dark` class to override light/default color values. The module operates by adding or removing the `dark` class in the `<html>` tag.

<div x-code-group>

```css "Variable"
/* Light mode */
:root {
    --color-page: #efefef;
}

/* Dark mode */
.dark {
    --color-page: #000000;
}

/* Card will adjust background for current mode */
.card {
    background-color: var(--color-page);
}
```

```css "Static"
/* Light mode element */
.card {
    background-color: #eee;
}

/* Dark mode element */
.dark .card {
    background-color: #222;
}
```

</div>

Using Tailwind, dark colors can also be set in HTML using the `dark:` variant on color utility classes.

```html
<div class="bg-page dark:bg-surface-1">We're going dark</div>
```

`dark:` follows the active color mode, meaning the `dark` class the color module sets on `<html>`. It doesn't read the operating system setting itself; in system mode, the module sets the class from it. This includes Tailwind's own utilities on pages using [`data-tailwind`](/docs/framework/styles/theme#tailwind-integration). To give Tailwind's utilities a different dark condition, declare your own `@custom-variant dark` in a `<style type="text/tailwindcss">` tag; Manifest's utilities, like `dark:bg-surface-1`, still follow the `dark` class. If the color module isn't loaded, nothing sets the `dark` class, so `dark:` styles don't apply.

[Gradient](/docs/framework/styles/theme#gradients) variables work the same way. A gradient whose stops reference color variables follows the color mode by itself, so most projects only need it in `:root`. Declare it again under `.dark` for a different gradient in dark mode.

```css
:root {
    --background-image-hero: linear-gradient(135deg, var(--color-brand-surface), var(--color-accent-surface));
}

.dark {
    --background-image-hero: linear-gradient(135deg, var(--color-brand-content), var(--color-page));
}
```

---

### System

The system mode follows the user's operating system preference for light or dark mode, updating live if they change it. No additional configuration is required.

---

## UI Toggles

Allow users to toggle color modes with the `x-color` directive, using the following values:
- `'light'` sets to light mode
- `'dark'` sets to dark mode
- `'system'` sets to system mode
- `toggle` (unquoted) switches to the opposite of the mode currently showing

### Buttons

<div x-code-group>

::: frame row-wrap gap-2
<button x-color="'light'"><span x-icon="lucide:sun"></span><span>Light</span></button>
<button x-color="'dark'"><span x-icon="lucide:moon"></span><span>Dark</span></button>
<button x-color="'system'"><span x-icon="lucide:sun-moon"></span><span>System</span></button>
:::

```html copy
<button x-color="'light'"><span x-icon="lucide:sun"></span><span>Light</span></button>
<button x-color="'dark'"><span x-icon="lucide:moon"></span><span>Dark</span></button>
<button x-color="'system'"><span x-icon="lucide:sun-moon"></span><span>System</span></button>
```

</div>

See [buttons](/docs/framework/elements/buttons) for details on the element.

---

### Toggle

<div x-code-group>

::: frame
<button x-color="toggle" x-icon="$color.current && document.documentElement.classList.contains('dark') ? 'lucide:sun' : 'lucide:moon'" aria-label="Toggle Color Mode"></button>
:::

```html copy
<button x-color="toggle" x-icon="$color.current && document.documentElement.classList.contains('dark') ? 'lucide:sun' : 'lucide:moon'" aria-label="Toggle Color Mode"></button>
```

</div>

The icon reads the `dark` class on `<html>`, so it resolves system mode whenever the mode changes. It won't refresh if the operating system preference changes while in system mode.

See [icons](/docs/framework/elements/icons) for details on conditional icons.

---

### Dropdown

<div x-code-group>

::: frame
<button x-dropdown="color-mode-preview" aria-label="Color Mode Menu" x-icon="$color.current === 'light' ? 'lucide:sun' : $color.current === 'dark' ? 'lucide:moon' : 'lucide:sun-moon'"></button>
<menu popover id="color-mode-preview" class="min-w-0">
    <li x-color="'light'" :disabled="$color.current === 'light'" x-icon="lucide:sun" aria-label="Light"></li>
    <li x-color="'dark'" :disabled="$color.current === 'dark'" x-icon="lucide:moon" aria-label="Dark"></li>
    <li x-color="'system'" :disabled="$color.current === 'system'" x-icon="lucide:sun-moon" aria-label="System"></li>
</menu>
:::

```html copy
<button x-dropdown="color-mode" aria-label="Color Mode Menu" x-icon="$color.current === 'light' ? 'lucide:sun' : $color.current === 'dark' ? 'lucide:moon' : 'lucide:sun-moon'"></button>
<menu popover id="color-mode" class="min-w-0">
    <li x-color="'light'" :disabled="$color.current === 'light'" x-icon="lucide:sun" aria-label="Light"></li>
    <li x-color="'dark'" :disabled="$color.current === 'dark'" x-icon="lucide:moon" aria-label="Dark"></li>
    <li x-color="'system'" :disabled="$color.current === 'system'" x-icon="lucide:sun-moon" aria-label="System"></li>
</menu>
```

</div>

See [dropdowns](/docs/framework/elements/dropdowns) for details on the menu element.

---

## Current Mode

Display the current mode's title with `x-text="$color.current"`:

<div x-code-group>

::: frame text-base
<p>Join the <strong x-text="$color.current"></strong> side</p>
:::

```html copy
<p>Join the <strong x-text="$color.current"></strong> side</p>
```

</div>

### Set the Mode

Set the mode from an Alpine expression by assigning `$color.current`, with the same values as `x-color`. Write toggle as the string `'toggle'`. The choice is saved like a click.

```html copy
<button @click="$color.current = 'toggle'">Switch mode</button>
```
