# Websites
Publish Manifest projects live to the web.

---

## Overview

Once your project is ready, you have two choices for how it runs in users' browsers:

- **Single-page app (SPA)** is the default. Your `index.html` loads once, and JavaScript swaps content as users navigate. Fast, lightweight, and great for app-like experiences. The catch is that search engines and AI crawlers see only the empty shell on first load, since they don't always run the JavaScript that fills it in.
- **Multi-page app (MPA)** is the prerendered version. A build step generates one `index.html` per route in advance, so every page is a complete, crawlable HTML document. Best for marketing sites, blogs, and documentation that need to rank in search.

Both deploy as static files to any web host.

---

## SPA (default)

Manifest projects work as a single-page app by default. No build step required. To deploy:

- Deploy the project root directory
- Set the root to `./` if applicable
- Set the fallback file to `./index.html` if applicable

The [starter project](/docs/framework/getting-started/starter-project) includes a `_redirects` file to assist the host with SPA routing.

---

## MPA (prerendered)

Search engines and AI crawlers run little to no JavaScript when indexing websites, leaving SPAs largely invisible to them. The render solves this by visiting every route in your project with a real browser and saving the resulting HTML to disk, so each page exists as a complete static file that crawlers can read directly.

To render an MPA, from the project root run:

```bash copy
npx mnfst-render
```

If `manifest.json` has a `prerender` block, or the project already has a `website` folder, publishing with Manifest runs the render for you. It uses the `mnfst-render` installed in your project if there is one, and otherwise downloads a version fixed by the publisher. Install your own with `npm i -D mnfst-render` to choose the version.

Routes with sub-pages driven by data (e.g. a page template component for blog articles) need a wildcard `*` to be discovered by the rendering process. Use comma-separated conditions to match both the route and its dynamic paths:

```html "index.html" copy
<x-blog x-route="/blog, /blog/*"></x-blog>
```

The wildcard's paths come from the data source whose key matches the route's base. The render reads each entry's `path` (or `slug`) from local YAML, JSON, or CSV sources and places it under the base. Grouped lists prefix each item's `path` with the group name, lowercased and hyphenated (grouped items need `path`, not `slug`).

<div x-code-group>

```json "manifest.json" copy
{
  "data": {
    "blog": "/data/blog.yaml"
  }
}
```

```yaml "data/blog.yaml" copy
- group: "Releases"
  items:
    - name: "Version 1"
      path: "version-1"
```

</div>

With the `/blog/*` route above, this renders `/blog/releases/version-1`. For locales defined in your data sources, the locale stays in front (e.g. `fr/releases/version-1` becomes `/fr/blog/releases/version-1`). When the project has wildcard routes, data paths that don't fall under one aren't rendered.

The base can also be nested: a key matches a wildcard route ending in that key, so a `framework` source fills `x-route="docs/framework/*"`, and the render prints a notice naming the mount. A route named exactly after the key takes precedence over nested ones. If several nested routes end in the same key (e.g. `a/docs/*` and `b/docs/*`), the source mounts under neither and the render prints a warning. Rename the key or one of the routes to resolve it.

A plain route can be a base too, since it also shows the paths below it: a `docs` or `/docs` route mounts the data source named `docs`, so its entries render under `/docs`. An exact route like `=docs` doesn't mount anything. Without wildcard routes, a data path renders only when some route shows it, including routes inside components loaded by name from `components/`. If any `x-route` is bound (e.g. `:x-route`), every data path renders. To render a path that discovery misses, add it to `render.paths`.

By default, output is generated in a `/website` folder which includes:

- Copies of all folders and assets from the project, preserving path references. In a Capacitor project (a `capacitor.config.*` file at the root), the native `ios/` and `android/` projects and the Capacitor config are left out. Top-level dot-files and dot-folders are skipped, except `.well-known/` (for `apple-app-site-association`, `assetlinks.json` and the like).
- Folders for each route containing its compiled `index.html` page.
- Folders for each locale (e.g. `/fr`, `/zh`), and page sub-folder as applicable.
- Translated text content on locale pages (from CSV or YAML/JSON data sources).
- Locale-prefixed navigation links on locale pages (e.g. `/fr/pricing`).
- Canonical and hreflang links added to each page.
- `og:locale`/`og:locale:alternate` for localized builds when Open Graph tags exist.
- Compiled Tailwind CSS (when `data-tailwind` is used).
- `sitemap.xml`, `robots.txt`, `llms.txt`, and `llms-full.txt` files for crawler discovery.
- Per-route `og:image` PNG snapshots under `/og/`, plus injected OpenGraph and Twitter Card meta tags for rich social previews. JSON-LD structured data is added when `render.structuredData` is set.
- `.prettierignore`, `.gitattributes`, `.editorconfig`, and `.vscode/settings.json` to help preserve whitespace in code blocks.

---

### SEO & AEO

The render automatically generates page titles, descriptions, social-share images, `sitemap.xml`, `robots.txt`, and the `llms.txt` family for AI crawlers. No configuration is needed for most sites. Structured data (JSON-LD) is opt-in. See [SEO & AEO](/docs/framework/publishing/seo-aeo) for what's generated, when to customize it, and how.

---

### Configuration

Render settings can be configured in `manifest.json`. Most projects don't need to set anything here, with defaults supporting the majority of sites. Customize the MPA build by adding a `render` block to `manifest.json`. Additionally, the top-level `live_url` property sets the domain used in `sitemap.xml`, `robots.txt`, and canonical link tags.

```json "manifest.json" copy
{
  "live_url": "https://example.com",
  "render": {
    "output": "website",
    "routerBase": "",
    "locales": ["en", "fr", "zh"],
    "paths": ["legal/privacy", "legal/terms"],
    "localeRouteExclude": ["legal"],
    "redirects": [
      { "from": "/old", "to": "/new", "status": 301 }
    ],
    "wait": 15000,
    "concurrency": 2,
    "retries": 2,
    "browserRecycleEvery": 40,
    "tailwindInput": "styles/tailwind.css"
  }
}
```

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `output`{copy} | `string` | `"website"` | Output folder name relative to the project root. |
| `routerBase`{copy} | `string` | `""` | Base path baked into asset references in prerendered HTML. Leave empty when the output is deployed as the site root. |
| `locales`{copy} | `string[]` | auto-discovered | Locale codes to build (e.g. `["en", "fr", "zh"]`). When omitted, locales are inferred from your data source keys or CSV column headers. |
| `paths`{copy} | `string[]` | `[]` | Additional paths to render beyond those auto-discovered from `x-route` attributes (e.g. `["legal/privacy"]`). Each entry is expanded to all locale variants. |
| `localeRouteExclude`{copy} | `string[]` | `[]` | Route prefixes that should not receive locale variants (e.g. `["legal"]` keeps `/legal/terms` as-is without generating `/fr/legal/terms`). |
| `redirects`{copy} | `object[]` | `[]` | Redirect rules written to the output. Each entry is `{ "from": "/old", "to": "/new", "status": 301 }` |
| `wait`{copy} | `number` | auto | Milliseconds to wait for a page to finish rendering before snapshot. When omitted the renderer waits for a `manifest:render-ready` signal from the data module. |
| `waitAfterIdle`{copy} | `number` | `0` | Extra milliseconds to wait after a page has settled, before its snapshot and image are taken. Use it when a widget fills in seconds after load without any network or page activity first (a timer-driven embed, for example) and comes out empty in the rendered page. The command-line equivalent is `--wait-after-idle <ms>`. |
| `settle`{copy} | `string` | `"fixed"` | How `mnfst-render` decides a page is finished. `fixed` waits for the network to go idle and then for the page to stop changing, which takes about 2 seconds per page. `auto` is faster. It takes the snapshot as soon as the page is provably quiet, with no request in flight, no timer, interval, or scheduled task due soon, and no animation frame, running animation or transition, idle callback, open stream, socket, or worker, installing service worker, cross-origin frame, recent message-channel work, loading data source, or framework hold. Otherwise it uses the same waits as `fixed`. Pages whose scripts schedule work in other ways should stay on `fixed`, and content a script adds after a longer timer needs `waitAfterIdle`. The command-line equivalent is `--settle <mode>`. |
| `concurrency`{copy} | `number` | `2` | Number of pages rendered in parallel. Increase for faster builds on high-core machines; decrease if memory is constrained. |
| `retries`{copy} | `number` | `2` | Number of retry attempts for pages that fail to render. |
| `browserRecycleEvery`{copy} | `number` | `40` | Recycle the browser after this many pages to prevent memory buildup on large sites. |
| `incremental`{copy} | `boolean` | `true` | Skip re-rendering pages whose inputs are provably unchanged since the last successful run. `false` turns it off entirely. See [Incremental renders](#incremental-renders). |
| `blockRequests`{copy} | `string[]` | `[]` | URL patterns (substring match, `*` glob supported) whose requests are aborted during prerender — e.g. a custom analytics tracker the built-in list doesn't cover. A short pattern can block more than intended. |
| `blockTelemetry`{copy} | `boolean` | `true` | Block well-known analytics and error-reporting collection endpoints during prerender so renders never register as visitors or file crash reports. Set `false` to allow. |
| `runCache`{copy} | `boolean` | `true` | Fetch each cross-origin URL at most once per render run and reuse the first successful response on every page — a prerender is a point-in-time snapshot, so run-level consistency is intended. Failures are never cached and retry on the next page. |
| `tailwindInput`{copy} | `string` | — | Path to a custom Tailwind CSS entry file relative to the project root. Tailwind compilation is otherwise auto-detected via the `data-tailwind` attribute on the manifest script tag. |

---

### Tailwind

When the manifest script tag has `data-tailwind` and Tailwind v4 is installed, the render compiles a static `prerender.tailwind.css` for the output. Install it once for every project (`npm i -g tailwindcss @tailwindcss/cli`) or per project (`npm i -D tailwindcss @tailwindcss/cli`). Without `@tailwindcss/cli`, the render runs it with `npx @tailwindcss/cli@4`. Without Tailwind, pages keep using Tailwind in the browser, and an interactive render asks first. If the project's `package.json` declares `tailwindcss` or `@tailwindcss/cli` but the CLI can't be found or fails, a non-interactive render stops with an error that names the cause instead of falling back. If the CLI is missing or can't be fetched, run `npm ci` (or `npm install`) first, or install `tailwindcss` and `@tailwindcss/cli` globally. If Tailwind rejects the CSS, fix `tailwindInput` or the `text/tailwindcss` blocks in `index.html`.

The render reads your `<style type="text/tailwindcss">` blocks in `index.html` in document order, the same as the browser does, so `@theme`, `@utility`, `@custom-variant` and `@source` rules carry over to the prerendered pages.

```html "index.html" copy
<style type="text/tailwindcss">
    @theme {
        --color-brand: #e11d48;
    }
    @utility tracking-label {
        letter-spacing: 0.2em;
    }
    @custom-variant hocus (&:hover, &:focus-visible);
</style>

<a class="bg-brand tracking-label hocus:underline" href="/">Home</a>
```

The compiled stylesheet then includes:

```css "prerender.tailwind.css"
:root, :host { --color-brand: #e11d48; }
.bg-brand { background-color: var(--color-brand); }
.tracking-label { letter-spacing: 0.2em; }
.hocus\:underline:hover, .hocus\:underline:focus-visible { text-decoration-line: underline; }
```

Blocks inside HTML comments or `<template>` elements are skipped. When `tailwindInput` is set, that file is the entry and `@import` rules in the blocks are ignored. Without it, an `@import` in a block replaces the default `@import "tailwindcss"`, as in the browser, so Tailwind's own utilities are left out. Load fonts and other stylesheets with a `<link>` or a plain `<style>` instead.

Manifest's device and app-state [variants](/docs/framework/styles/utilities#visibility) are always added, and their names are reserved: a block that declares one of them is overridden by Manifest's version. The reserved names are `touch`, `cursor`, `pointer`, `mac`, `windows`, `linux`, `ios`, `android`, `apple`, `online`, `offline`, `standalone`, `native` and `web`.

`dark` is different. By default `dark:` follows the `.dark` class, as in the browser, but a `dark` variant declared in your blocks or in the `tailwindInput` file replaces it.

---

### Incremental Renders

Re-rendering a large site when little has changed is mostly wasted work, so renders are incremental by default: the first render records what every page loads, and later renders skip the pages whose inputs are provably unchanged. `--no-incremental` renders every page for one run while still refreshing the record; `"incremental": false` in the config turns the feature fully off.

While rendering, Manifest records every file and URL each page actually loads. On the next run a page is skipped, with its files copied from the previous output, only when everything it depends on is provably unchanged. That covers the files it fetched, the render configuration, the renderer and browser versions, and every external resource. External resources are verified by validators when origins behave and by byte comparison when they don't, so a changing Last-Modified over identical content still skips, and an origin that stops sending validators moves to byte comparison. Anything that can't be verified re-renders. A page is never skipped on a guess, so an incremental run's output is always identical to a full render's. One caveat is inherent to any cache: values a page computes from the clock or from randomness stay frozen on skipped pages until something triggers a re-render, so every page also re-renders at least once a week.

The record lives in `.mnfst-cache/` in your project. Keep it out of version control (new projects already ignore it). `mnfst-publish` never uploads it. It is only written after a fully successful run. Without it, as on a fresh clone or a CI machine that doesn't keep the folder, a render is simply a full render that records for next time. To get skipping in CI, persist both `.mnfst-cache/` and the output folder between runs: a page is only skipped when its previous output is present and unchanged. To force a full render, pass `--no-incremental` or delete `.mnfst-cache/`.

---

### Analytics During Prerender

Prerendering runs your pages in a real browser, so embedded third parties fire real events — analytics tags register page views, and error reporters file crash reports for exceptions that only happen in a headless browser. The renderer therefore blocks the well-known analytics and error/RUM collection endpoints by default (`blockTelemetry` — Google Analytics, Plausible, Segment, Mixpanel, Meta, Sentry, Bugsnag, Rollbar, Cloudflare RUM, New Relic, Datadog; collection endpoints only, never script loads), and each run reports how many requests it blocked. Add custom trackers to `blockRequests`. Belt and braces: gate your tag behind `navigator.webdriver` so no automated browser ever reports as a visitor.

If routes come out non-cacheable, the end of the run lists every distinct cause with counts and the host involved (`prerender: non-cacheable causes —`), so a single render shows everything worth adding to `blockRequests`.

Each external asset is fetched once per run and reused across pages (`runCache`), so large sites don't hammer CDNs and a third-party hiccup can't fail a long render. Pages that genuinely depend on partial (Range) responses, such as embedded media players, should set `runCache: false`.

---

### Hydration

"Hydration" means restoring dynamic behavior to a page that started out as static HTML. The prerender bakes Alpine's rendered output into HTML, which is great for crawlers but loses the JavaScript-driven interactivity. To keep specific elements interactive after prerender, apply the `data-hydrate` attribute. The prerender will preserve that element's source code at runtime so Alpine can re-initialize it normally.

<div x-code-group>

```html "Hydrated (source preserved)"
<!-- data-hydrate keeps the source as-is so Alpine binds it at runtime -->
<div x-data="{ counter: 0 }" data-hydrate>
  <button @click="counter++" x-text="counter"></button>
</div>
```

```html "Default (prerendered snapshot)"
<!-- Without data-hydrate, the prerender bakes the rendered DOM into HTML.
     The x-text value is inlined and Alpine doesn't re-bind at runtime. -->
<div x-data="{ counter: 0 }">
  <button @click="counter++">0</button>
</div>
```

</div>

Interactive directives like `x-color`, `x-model`, `@click`, and `:class` are automatically handled by the hydration system and generally do not need `data-hydrate`.

---

### Publishing

To deploy an MPA on a host environment, set the root directory to the prerendered output directory (i.e. `./website`).

To publish from your AI app with Manifest hosting instead, see [Platform](/docs/platform/introduction).

#### Framework Version on Manifest Hosting

When you publish to Manifest hosting, pages that load the framework by a moving name, like `mnfst@latest`, a tag such as `next`, or a version range, are locked to the exact release that name points to at that moment. Each published version keeps the framework it shipped with, so a new framework release never changes a live site until you publish again, and visitors' browsers can keep the framework files cached. The next full publish picks up the newest release; updating just a few files keeps the version the site already has.

Only the framework's own `<script>` and `<link>` tags are changed, when they load from cdn.manifestx.dev, jsDelivr or unpkg, and a loader tag without `data-version` gets one. Some pages are left exactly as written:

- tags with an `integrity` check;
- pages over 1 MB;
- every page, if the release can't be looked up while publishing, or the pages name more than a few different versions.

#### Publishing From Scripts

Release scripts and CI can publish with `mnfst-publish`, the same way your AI does:

1. `npx mnfst-publish --no-live --label "v2.4"`{copy} stores a version with a preview address, without changing staging or live.
2. `npx mnfst-publish --promote --deployment dep_…`{copy} takes that exact version live.

To make sure nobody else changed the live site in between, read the live version with `npx mnfst-publish --list --json`{copy} and pass it as `--expect-live dep_…`{copy}. The promote is then refused, with the code `live_moved`, if a different version has gone live.

- `--json`{copy} prints one result your script can read, including a code when something is refused.
- An option the command doesn't recognise is refused, so nothing is published by mistake.
- With search-ready pages on, the version you promoted still counts as live after its finished pages replace it.
- Preview addresses show pages only. Forms, payments and AI chat work on staging and live.

---

## Page Transitions

Manifest enables <a href="https://developer.mozilla.org/en-US/docs/Web/API/View_Transition_API" target="_blank">view transitions</a> for both SPA route changes and prerendered MPA navigations. Pages crossfade automatically in supporting browsers; browsers without support fall back to instant navigation.

- For **MPA** (prerendered) navigations, transitions are always on and the browser handles them natively in parallel with page load.
- For **SPA** route changes, the framework picks a default based on page size, with explicit override:

| Mode | When |
|---|---|
| `<html data-view-transitions>` | Force on, regardless of page size |
| `<html data-no-view-transitions>` | Force off |
| (neither) | Auto: on under ~3,000 DOM elements, off above |

The auto threshold exists because the View Transitions API rasterizes the full viewport for both the "before" and "after" snapshots; on heavy pages this can add 500ms+ of perceived navigation latency. Use force-on if the visual transition is worth the cost on a busy page; use force-off to keep things instant on a light one.

Tune the default duration and easing via CSS custom properties:

```css copy
:root {
    --view-transition-duration: 200ms;
    --view-transition-easing: cubic-bezier(0.4, 0, 0.2, 1);
}
```

Opt specific elements out of the transition by adding `data-no-view-transition` (singular) or setting `view-transition-name: none` in CSS. Live/embedded content like `<iframe>`, `<video>`, and `<canvas>` are excluded by default to prevent flicker mid-transition.

```html copy
<div data-no-view-transition>
    <!-- Excluded from page transition snapshot -->
</div>
```

Authors who want elements to morph between pages (e.g. a hero image shared between list and detail views) can give matching elements the same `view-transition-name`:

```css copy
.hero-image {
    view-transition-name: hero;
}
```

::: brand icon="lucide:info"
Respects `prefers-reduced-motion` automatically through Manifest's existing reduced-motion reset.
:::