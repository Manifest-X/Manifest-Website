# Local Data
Load YAML, JSON, or CSV files as reactive data sources.

---

## Overview

Local data consists of CSV, JSON, or YAML files in your project directory. Their content can be used to organize and populate UI content. Files are loaded on-demand and cached in memory until the page reloads.

::: brand icon="lucide:info"
Local files are maintained client-side and should not contain sensitive data. See [cloud data](/docs/framework/appwrite-modules/cloud-data) for a securely hosted equivalent.
:::

---

## Setup

Data support is included in `manifest.js` with all core modules, or can be selectively loaded. `manifest.json` is required to register data sources.

<div x-code-group copy>

```html "All Modules (default)"
<!-- Meta -->
<link rel="manifest" href="/manifest.json">

<!-- Scripts -->
<script src="https://cdn.jsdelivr.net/npm/mnfst@latest/lib/manifest.min.js"></script>
```

```html "Selective"
<!-- Meta -->
<link rel="manifest" href="/manifest.json">

<!-- Scripts -->
<script src="https://cdn.jsdelivr.net/npm/mnfst@latest/lib/manifest.min.js"
    data-modules="data"></script>
```

</div>

---

## Create Local Data

Create CSV, JSON, or YAML files anywhere in your project directory. Each format works identically—choose based on preference.

<div x-code-group copy>

```csv "contact.csv (key-value)"
key,value
headquarters.name,Empire Headquarters
headquarters.location,Death Star
contact.email,forcechoke69@aol.com
contact.phone,+1-555-0100
```

```csv "team.csv (tabular)"
id,name,role,image
1,Darth Vader,Sith Lord,/assets/examples/vader.webp
2,Admiral Piett,Fleet Commander,/assets/examples/piett.webp
```

```json "team.json"
[
    {
        "name": "Darth Vader",
        "role": "Sith Lord",
        "image": "/assets/examples/vader.webp"
    },
    {
        "name": "Admiral Piett", 
        "role": "Fleet Commander",
        "image": "/assets/examples/piett.webp"
    }
]
```

```yaml "team.yaml"
-   name: Darth Vader
    role: Sith Lord
    image: /assets/examples/vader.webp
-   name: Admiral Piett
    role: Fleet Commander
    image: /assets/examples/piett.webp
```

</div>

Local files can use any structure - arrays, objects, or nested combinations. See [localization](/docs/framework/core-modules/localization) for details on language-specific data sources.

::: brand icon="lucide:info"
Syntax errors will prevent usability. Use validators like <a href="https://jsonlint.com/" target="_blank">JSON Lint</a> or <a href="https://yamlchecker.com/" target="_blank">YAML Checker</a> to check your files.
:::

### CSV Formatting

CSV files support two parsing modes, automatically detected based on structure.

**Key-Value Mode** (nested object):
- First column is `key`, second column is `value`
- Supports dot notation for nesting (`contact.name` → `{ contact: { name: "..." } }`)
- Returns a nested object structure
- Use for structured configuration or hierarchical data
- List-like (array of objects) use numeric path segments, e.g. `features.0.name`, `features.0.description`, `features.1.name`, `features.1.description`, interpreted as a real array and supporting `x-for="item in $x.sourceName.features"` in Alpine

**Tabular Mode** (array of objects):
- First column header is `id` (case-insensitive)
- Returns an array of objects, one per row
- Use for lists of similar items (team members, products, etc.)

CSV files can also include locale columns for multilingual content. See [localization](/docs/framework/core-modules/localization) for details.

---

## Register Local Data

Register local data in the project's `manifest.json`. Under the `data` property, declare each file with its custom filepath from the project root:

```json "manifest.json" copy
{
    "data": {
        "team": "/data/team.json",
        "contact": "/data/contact.csv"
    }
}
```

---

## API Sources

Register an HTTP endpoint as a data source the same way as a file. Currently read-only, only `GET` requests are fully supported. For full CRUD with realtime sync, use [Appwrite databases](/docs/framework/appwrite-modules/databases).

For an endpoint with no auth or transformation, register the URL string directly:

```json "manifest.json" copy
{
    "data": {
        "weather": "https://api.example.com/weather"
    }
}
```

For a method, headers, query params, or response shaping, use an object:

```json "manifest.json" copy
{
    "data": {
        "products": {
            "url": "https://api.example.com/products",
            "headers": {
                "Accept": "application/json"
            },
            "params": {
                "limit": 50,
                "status": "active"
            },
            "transform": "data.products",
            "defaultValue": []
        }
    }
}
```

::: negative icon="lucide:shield-alert"
API sources are fetched from the visitor's browser, so everything in the URL, headers and params is public. Never put a secret token in a data source; call the API from a server you control instead.
:::

| Property | Required | Default | Description |
|----------|----------|---------|-------------|
| `url` | Yes | – | Endpoint URL; a relative path like `/api/products` resolves against the page |
| `method` | No | `GET` | HTTP method |
| `headers` | No | `{}` | Request headers |
| `params` | No | `{}` | Query parameters appended to the URL |
| `transform` | No | – | Dot-notation path to extract nested data (e.g. `"data.products"` unwraps `{ data: { products: [...] } }`) |
| `defaultValue` | No | `[]` | Fallback if the request fails |
| `retry` | No | `{ "attempts": 3, "delay": 500 }` | Retries for a failed request (see [state properties](#state-properties)); `false` turns them off |

API sources behave the same as local sources, accessed via `$x.sourceName` with the same loading/error/ready state and `$search` / `$query` / `$route` helpers (see [Display Content](#display-content) below).

---

## Persisted Data

Any data source can keep its last rows on the visitor's device, so the next visit shows them before the network answers. Persistence is off unless a source asks for it, and it works for local, API and Appwrite sources alike.

```json "manifest.json" copy
{
    "data": {
        "chats": { "url": "https://api.example.com/chats", "persist": true },
        "contacts": {
            "url": "https://api.example.com/contacts",
            "persist": { "tier": "lazy", "maxRows": 2000, "recent": "updatedAt", "ttl": "7d", "strip": ["email", "phone"] }
        }
    }
}
```

| Option | Default | Effect |
|---|---|---|
| `tier` | `boot` | `boot` restores rows before the first paint; `lazy` restores on the first read of the source |
| `maxRows` | `1000` | How many rows to keep, most recent first |
| `recent` | `$updatedAt` | The field that decides which rows are most recent |
| `ttl` | `7d` | Saved rows older than this are ignored |
| `strip` | `[]` | Fields removed from every row before it is saved. Names, or patterns like `credentials*`. Fields matching `*secret*`, `*token*`, `*password*` and `credentials*` are always removed |

Restored rows are marked stale: `$x.chats.$stale`{copy} is `true` until the first network response replaces them. Rows missing from that response are removed, so a deleted record never lingers. If the network fails, the restored rows stay and `$error` is set.

**Scope.** Sites where one visitor can see different data, such as a workspace switcher, set a scope so rows from one workspace never appear in another:

```json "manifest.json" copy
{
    "persistence": { "scope": "$auth.currentTeam?.$id" }
}
```

The expression is re-evaluated whenever authentication changes. While sign-in is still resolving, nothing is saved or cleared. When the scope changes, the previous scope's rows are removed from the device and from memory before anything renders. Signing out always clears saved rows.

**Identity.** Saved rows of Appwrite tables and buckets, and of any source with a scope or `$auth.` queries, carry the ID of the user who read them, and are only restored for that same user, never for a different user or a guest, even without a scope. Before the session is confirmed (while the page loads, or offline), they are restored for the user last signed in on this device, and cleared at once if the session turns out to be someone else or no one. Offline, they stay shown until the session is verified again, for every kind of source, including a table with a [scope](/docs/framework/appwrite-modules/databases#scope) or a source whose queries reference `$auth.` values, unless the persistence `scope` depends on the signed-in user or team, which can't be evaluated until the session is verified (the saved rows stay on the device until then; see [session recovery](/docs/framework/appwrite-modules/users#session-recovery)). A `boot`-tier source restores at startup and a `lazy`-tier source on its first read; if the device has no record of the last user, both wait until sign-in resolves.

**Clearing.** `$x.$wipe()`{copy} removes every saved row for the current scope, `$x.$wipe('chats')`{copy} one source, and `$x.$wipe({ all: true })`{copy} everything. `ManifestData.persistence()`{copy} reports what is enabled and saved. Saving happens after data arrives, never during your own edits, and if the browser refuses storage the site simply runs without it.

---


## Display Content

Data sources are accessed in HTML using our `$x` magic method with dot notation. The structure follows this pattern:

`$x.sourceName.property.subProperty`

**Structure breakdown:**
- `$x` - Magic method prefix
- `sourceName` - Data source name from `manifest.json` (e.g., `team`, `features`, `pricing`)
- `property` - Object property or array name
- `subProperty` - Nested property (optional at any level)

**Examples:**
- `$x.team` - Access the `team` data source
- `$x.team[0].name` - Display the first team member's name
- `$x.contact.headquarters.location` - Read a nested property
- `$x.team.filter(p => p.role === 'Fleet Commander')` - Filter team members by role

---

### Text

Use Alpine's <a href="https://alpinejs.dev/directives/text" target="_blank">x-text</a> to display text from data sources:

<div x-code-group copy>

```html "HTML"
<h4 x-text="$x.team[0].name"></h4>
<p x-text="$x.team[0].role"></p>
```

```json "team.json"
[
    {
        "name": "Darth Vader",
        "role": "Sith Lord",
        "image": "/assets/examples/vader.webp"
    },
    ...
]
```

::: frame
<h4 x-text="$x.example.team[0].name"></h4>
<p x-text="$x.example.team[0].role"></p>
:::

</div>

---

### HTML

Use Alpine's <a href="https://alpinejs.dev/directives/html" target="_blank">x-html</a> for content that includes HTML tags:

<div x-code-group copy>

```html "HTML"
<div x-html="$x.team[0].content"></div>
```

```json "team.json"
[
    {
        "name": "Darth Vader",
        "role": "Sith Lord",
        "image": "/assets/examples/vader.webp",
        "content": "<p>Dark Lord of the Sith with <strong>unlimited power</strong>.</p>"
    },
    ...
]
```

::: frame
<div x-html="'<p>Dark Lord of the Sith with <strong>unlimited power</strong>.</p>'"></div>
:::

</div>

---

### Attributes

Use Alpine's <a href="https://alpinejs.dev/directives/bind" target="_blank">x-bind</a> to bind data to HTML attributes:

<div x-code-group copy>

```html "HTML"
<img :src="$x.team[0].image" :alt="$x.team[0].name">
<a :href="'mailto:' + $x.contact.contact.email">Contact</a>
```

::: frame col gap-1 items-start
<img :src="$x.example.team[0].image" :alt="$x.example.team[0].name" class="w-20 h-20 object-cover rounded">
<a :href="'mailto:' + $x.example.team[0].contact" x-text="$x.example.team[0].contact"></a>
:::

</div>

---

### Lists

Use Alpine's <a href="https://alpinejs.dev/directives/for" target="_blank">x-for</a> in a template to iterate through data arrays:

<div x-code-group>

```html copy
<template x-for="person in $x.team" :key="person.name">
    <div class="card">
        <img :src="person.image" :alt="person.name">
        <div>
            <p x-text="person.name"></p>
            <small x-text="person.role"></small>
        </div>
    </div>
</template>
```

::: frame row-wrap gap-6
<template x-for="person in $x.example.team" :key="person.name">
    <div class="grow w-[160px] min-w-[160px] bg-page shadow">
        <img :src="person.image" :alt="person.name" class="aspect-square object-cover mt-0 mb-xs">
        <div class="p-4">
            <p x-text="person.name"></p>
            <small x-text="person.role"></small>
        </div>
    </div>
</template>
:::

</div>

The `<template>` tag (which can only have one child element) creates a loop through the data source array. Use `x-for="item in $x.sourceName"` where `item` is an arbitrary name for the current loop item.

**Prerender (SEO):** Static lists are kept in prerendered HTML for crawlers. The prerender script collapses lists it infers are dynamic (search/query, URL params, auth, or getter names like `filteredTeam`), or you can force collapse with `data-prerender="dynamic"` on the `<template>`.

`<template x-for>` iterating data-source values (e.g. `group in $x.docs`) defaults to client-side rendering — the baked clones are stripped and Alpine re-renders the list at runtime — so locale switches and other reactive updates work without producing duplicates. To freeze that list into the static HTML for SEO instead, add `data-static` to the `<template>` or any ancestor. Manifest will keep the baked clones, remove the template so Alpine has nothing left to iterate, and strip per-item loop bindings (the resolved values are already in the DOM). Element-level bindings that reference global state (e.g. `:class` using `$x.foo.$route('path')`) remain live; only the iteration is frozen.

`data-static` extends to other prerender-time templates too — anything that emits its rendered output as DOM siblings, such as `<template x-anchors>` for table-of-contents links. Without `data-static`, the runtime module re-runs and produces a duplicate render alongside the baked one. Wrapping the template in `[data-static]` removes the source `<template>` after prerender, so the runtime module sees nothing to render and the baked output stands alone.

Use `data-hydrate` on any wrapper to preserve a subtree as-is during prerender transforms — bindings stay attached and Alpine hydrates them at runtime.

---

### Search & Query

Use `$search` for real-time text filtering and `$query` for advanced filtering, sorting, and pagination. Both methods work client-side on data already loaded in the browser.

<div x-code-group lines copy collapse="10">

```html copy
<div x-data="{ 
    searchTerm: '', 
    sortBy: 'all',
    get filteredTeam() {
        const results = $x.team.$search(this.searchTerm, 'name', 'role');
        return this.sortBy !== 'all'
            ? results.$query([['orderAsc', this.sortBy]])
            : results;
    }
}">
    <!-- Search Input -->
    <input 
        type="text" 
        placeholder="Search team members..." 
        x-model="searchTerm"
    />
    
    <!-- Sort Buttons -->
    <button @click="sortBy = 'name'"> Sort by Name </button>
    <button @click="sortBy = 'role'"> Sort by Role </button>
    <button @click="sortBy = 'all'; searchTerm = ''"> Reset </button>
    
    <!-- Results List -->
    <template x-for="person in filteredTeam" :key="person.name">
        <div>
            <p x-text="person.name"></p>
            <small x-text="person.role"></small>
        </div>
    </template>
    <small x-show="searchTerm && filteredTeam.length === 0">No team members found</small>
</div>
```

::: frame col
<div x-data="{ 
    searchTerm: '', 
    sortBy: 'all',
    get filteredTeam() {
        const results = $x.example.team.$search(this.searchTerm, 'name', 'role');
        return this.sortBy !== 'all'
            ? results.$query([['orderAsc', this.sortBy]])
            : results;
    }
}" class="col gap-4">

    <div class="row-wrap gap-2">
        <!-- Search Input -->
        <input 
            type="text" 
            placeholder="Search team members..." 
            x-model="searchTerm"
            class="grow w-fit"
        />
        
        <!-- Sort Buttons -->
        <button @click="sortBy = 'name'">
            Sort by Name
        </button>
        <button @click="sortBy = 'role'">
            Sort by Role
        </button>
        <button @click="sortBy = 'all'; searchTerm = ''">
            Reset
        </button>
    </div>
    
    <!-- Results List -->
    <div class="col gap-2">
        <template x-for="person in filteredTeam" :key="person.name">
            <div class="p-2 border-t border-line">
                <p x-text="person.name" class="font-semibold"></p>
                <small x-text="person.role" class="text-content-subtle"></small>
            </div>
        </template>
        <small x-show="searchTerm && filteredTeam.length === 0" class="text-content-subtle">No team members found</small>
    </div>
</div>
:::

</div>

Both `$search` and `$query` operate **client-side** (in the browser) for local data sources:

- **`$search(term, ...attributes)`**: Real-time text filtering across specified attributes. Returns filtered array immediately. With no attributes it searches every field of the row, which is slower on large sources, so list the ones you need. Fields holding an object are not searched; text, numbers, dates and lists of those are. A row's search text is kept until the source changes, so a field assigned directly on the row (not through the data methods) is searched by its old value until the next change when you list attributes.
- **YAML dates**: an unquoted date such as `date: 2026-01-05` loads as a JavaScript `Date`. It displays and searches in its long form in the visitor's time zone (`Sun Jan 04 2026 ...` west of UTC), not as written; quote it (`date: "2026-01-05"`) to keep the text.
- **`$query(queries)`**: Advanced filtering, sorting, and pagination using query arrays. Processes data in browser.

For cloud-hosted data with backend filtering, see [Appwrite databases](/docs/framework/appwrite-modules/databases).

#### Weighted Search

Pass an object of field weights instead of field names and `$search` returns **ranked** results. Each whitespace-separated term must match at least one field; items score by the best-matching field's weight per term, with prefix matches boosted. Higher scores rank first.

```javascript copy
// Title matches outrank body matches
$x.articles.$search('toast', { title: 3, headings: 2, body: 1 })

// Multiple terms all must match somewhere
$x.articles.$search('cursor pagination', { title: 3, body: 1 })
```

#### Runtime Sources

`$x.$register(name, data)` installs (or replaces) a data source at runtime — an array or object built in the browser, such as fetched content or a derived index. It behaves like any `manifest.json` source: reactive, with the same `$search` / `$query` / `$route` helpers.

```javascript copy
$x.$register('searchIndex', records)
$x.searchIndex.$search(term, { title: 3, body: 1 })
```

#### Query Syntax

Each query is an array with the format `['method', 'attribute', 'value']`. Use these patterns:

<div x-code-group copy>

```javascript "Patterns" copy
// Comparison operators
['equal', 'role', 'Sith Lord']               // role equals 'Sith Lord'
['notEqual', 'role', 'Commander']            // role does not equal 'Commander'
['greaterThan', 'priority', 5]              // priority greater than 5
['greaterThanOrEqual', 'priority', 5]       // priority greater than or equal to 5
['lessThan', 'priority', 10]                // priority less than 10
['lessThanOrEqual', 'priority', 10]        // priority less than or equal to 10
['between', 'priority', 5, 10]              // priority between 5 and 10 (inclusive)

// Null checks
['isNull', 'deletedAt']                     // deletedAt is null
['isNotNull', 'email']                       // email is not null

// String operations
['contains', 'name', 'Vader']               // name contains 'Vader' (case-insensitive)
['startsWith', 'name', 'Darth']             // name starts with 'Darth' (case-insensitive)
['endsWith', 'name', 'Vader']               // name ends with 'Vader' (case-insensitive)

// Sorting
['orderAsc', 'name']                        // Sort ascending by name
['orderDesc', 'name']                       // Sort descending by name
['orderRandom']                             // Random order

// Pagination
['offset', 20]                              // Skip first 20 results
['limit', 10]                               // Return maximum 10 results

// Combine multiple queries (applied in order)
[
    ['equal', 'role', 'Sith Lord'],
    ['orderAsc', 'name'],
    ['limit', 5]
]
```

```html "Example"
<!-- Filter, sort, limit: processes data in browser (client-side) -->
<button @click="$x.team.$query([
    ['equal', 'role', 'Sith Lord'],
    ['orderAsc', 'name']
])">Show Sith Lords Only</button>

<!-- Multiple filters -->
<button @click="$x.team.$query([
    ['contains', 'name', 'Vader'],
    ['orderDesc', 'name'],
    ['limit', 5]
])">Top 5 Vader Matches</button>
```

</div>

Client-side queries run in the order given, so put `offset` before `limit` to page: `[['offset', 20], ['limit', 10]]`. `equal` is a strict match (`5` and `"5"` differ), and `isNull` also matches empty strings.

---

### Route-Specific

Use the `$route()` function to find content based on the current URL path like **/team/darth-vader**:

<div x-code-group copy>

```html "HTML"
<h1 x-text="$x.team.$route('path').name"></h1>
<p x-text="$x.team.$route('path').role"></p>
```

```json "team.json"
[
    {
        "path": "darth-vader",
        "name": "Darth Vader",
        "role": "Sith Lord",
        "image": "/assets/examples/vader.webp"
    },
    {
        "path": "admiral-piett",
        "name": "Admiral Piett",
        "role": "Fleet Commander",
        "image": "/assets/examples/piett.webp"
    }
]
```

::: frame
<h1 x-text="$x.framework.$route('path').name"></h1>
<p x-text="$x.framework.$route('path').doc"></p>
:::

</div>

The frame runs `$route('path')` on this site's docs navigation, so it finds the entry for this article.

The `$route('path')` function searches the collection for an item where the specified property (e.g., `path`) matches any segment of the current URL path. When found, it returns a reactive proxy to that item, allowing access to its properties.

**How it works:**
- Compares the property value against URL path segments (e.g., `/team/darth-vader` or `/team/mgmt/darth-vader/bio` → matches `"darth-vader"`)
- Automatically filters out language codes from the path (e.g., `/fr/team/darth-vader` → matches `"darth-vader"`)
- Searches recursively through nested arrays and objects
- Returns a reactive proxy that updates when the URL changes
- Returns empty values if no match is found (prevents errors)

---

### Array Methods

Data sources support all standard JavaScript array methods for filtering, mapping, and transforming data:

#### Filter

<div x-code-group copy>

::: frame col items-start
<template x-for="person in $x.example.team.filter(p => p.role === 'Sith Lord')" :key="person.name">
    <div x-text="person.name"></div>
</template>
:::

```html "HTML"
<!-- Show only team members with the "Sith Lord" role -->
<template x-for="person in $x.team.filter(p => p.role === 'Sith Lord')" :key="person.name">
    <div x-text="person.name"></div>
</template>
```

</div>

---

#### Map

<div x-code-group copy>

```html "HTML"
<!-- Transform team data to display names only -->
<template x-for="name in $x.team.map(p => p.name)" :key="name">
    <div x-text="name"></div>
</template>
```

::: frame col items-start
<template x-for="name in $x.example.team.map(p => p.name)" :key="name">
    <div x-text="name"></div>
</template>
:::

</div>

---

#### Find

<div x-code-group copy>

```html "HTML"
<!-- Find specific team member -->
<div x-text="$x.team.find(p => p.role === 'Sith Lord')?.name || 'Not found'"></div>
```

::: frame
<div x-text="$x.example.team.find(p => p.role === 'Sith Lord')?.name || 'Not found'"></div>
:::

</div>

---

#### Other Methods

Data sources support standard JavaScript array methods:

**Transformation (return new array / value):**
- `map()` — transform each item
- `filter()` — filter items by condition
- `reduce()` / `reduceRight()` — reduce to a single value
- `slice()` — extract a portion of the array
- `concat()` — combine with another array
- `flat()` / `flatMap()` — flatten nested arrays
- `toSorted()` / `toReversed()` — return ordered copies
- `join()` — convert to string

**Search:**
- `find()` / `findIndex()` — locate the first matching item / its index
- `includes()` — check whether the array includes a value
- `indexOf()` / `lastIndexOf()` — find the index of a value

**Iteration:**
- `forEach()` — execute a function for each item

**Testing:**
- `some()` / `every()` — check whether any / all items match

**Modification (in-memory only):**
- `push()` / `pop()` / `shift()` / `unshift()` / `splice()`
- `sort()` / `reverse()` — reorder the source itself; use `toSorted()`, `toReversed()` or `$query([['orderAsc', …]])` for an ordered copy

::: brand icon="lucide:info"
Mutation methods on local data sources update the in-memory store and trigger reactivity, but **do not persist** — values reset to the file's contents on page reload. For persistence, use [Appwrite databases](/docs/framework/appwrite-modules/databases).
:::

---

## State Properties

Data sources expose state properties for UI reactivity:

- `$x.sourceName.$loading` - Boolean indicating if data is loading
- `$x.sourceName.$error` - Error message string (null if no error)
- `$x.sourceName.$ready` - Boolean indicating if data has loaded successfully
- `$x.sourceName.$stale` - Boolean indicating cached rows are showing while fresh data loads (see [how data updates](#how-data-updates))
- `$x.sourceName.$reload()` - Fetches the source again; rows stay on screen and merge in place, and it resolves when the fresh data has landed

```html copy
<!-- Loading state -->
<div x-show="$x.team.$loading">Loading team data...</div>

<!-- Error state -->
<div x-show="$x.team.$error" x-text="$x.team.$error" class="text-negative-content"></div>

<!-- Ready state -->
<div x-show="$x.team.$ready && !$x.team.$loading">
    Team loaded: <b x-text="$x.team.length"></b> members
</div>
```

These properties are reactive and update automatically as data loads or errors occur.

An API source's request that fails for a passing reason (no network response, a server error, a rate limit) is tried again before `$error` shows: three more times by default, waiting about 0.5s, then 1s, then 2s. Local files aren't retried. Requests the server refuses outright, such as a 403 or 404, fail at once, and nothing is retried while the browser is offline (the source fetches again when the connection comes back). Set `retry` on a source to change this:

```json "manifest.json" copy
{
    "data": {
        "prices": { "url": "https://api.example.com/prices", "retry": { "attempts": 5, "delay": 1000 } },
        "status": { "url": "https://api.example.com/status", "retry": false }
    }
}
```

```html copy
<button x-show="$x.team.$error" @click="$x.team.$reload()">Try again</button>
```

---

## How Data Updates

The parts of the page that read `$x.team` follow only the `team` source. When one source updates, only the parts of the page that read it are refreshed — everything else is left alone.

Rows keep their identity. When new data arrives for rows you already have, the existing rows are updated in place, so lists don't flicker and edits you are making are not disturbed. Fields you add to a row yourself (a `_pending` flag on a placeholder, say) survive too — the network never sends them, so nothing clears them for you; clear them explicitly once the real data has landed.

Your own changes show immediately. Direct assignments and array mutations (and `$create`, `$update` and `$delete` on [cloud sources](/docs/framework/appwrite-modules/cloud-data)) appear on the page at once, even while data is still arriving from the network.

Network updates are batched. Many arriving at once are applied together, once per frame.

`$x.team` is the same array every time you read it until the source changes, then a new one. You can keep results computed from it keyed on the array itself and they stay valid until the next update (except on a [granular](#field-level-updates) source). Changes made through the data methods count as updates; assigning to a row directly in a template (`$x.team[0].name = 'x'`) changes the row in place without one.

If a source was loaded before, you see its cached rows immediately while fresh data loads. `$x.team.$stale` is `true` until the fresh data has landed, and `$x.team.$fresh` is a promise that resolves at that moment, for a single reveal. A reload keeps the rows on screen and merges the fresh data in place; a failed reload keeps the old rows and sets `$error`. Identical concurrent loads make one request.

```html copy
<small x-show="$x.team.$stale">Refreshing…</small>
```

### Field-Level Updates

By default, any change to a source re-runs everything that reads it. Add `"granular": true`{copy} to a source to narrow that: when only the fields of existing rows change (a realtime update, or your own `$update`), only the parts of the page that read those fields re-run, along with `$search`, `$query` and `$route` results on the source. Parts that read the list itself re-run when rows are added, removed, reordered or reloaded.

```json "manifest.json" copy
{
    "data": {
        "contacts": { "url": "https://api.example.com/contacts", "granular": true }
    }
}
```

It is off by default and set per source. It can help a large list whose rows change one field at a time, but it is not a guaranteed speed-up: measure your page before and after.

On a granular source, `$x.contacts` stays the same array when only row fields change. Don't keep values worked out from row fields against the array itself, because they won't update; use [x-computed](/docs/framework/core-modules/computed) instead.

---

## Safe Async

The `$try` magic wraps an async callback in try/catch and optionally routes the error message to a named property on the current `x-data` scope. Useful when calling cloud-data mutations or any other async operation that can fail. The example below creates a row in an [Appwrite table](/docs/framework/appwrite-modules/databases).

```html copy
<div x-data="{ saveError: null }">
    <button @click="$try(() => $x.products.$create({ name: 'New' }), 'saveError')">
        Save
    </button>
    <small x-show="saveError" x-text="saveError" class="text-negative-content"></small>
</div>
```

| Argument | Description |
|---|---|
| `fn` | Async callback to await. The callback's result is returned on success |
| `errorVar` *(optional)* | Name of a property on the current `x-data` scope. It must already be declared there (e.g. `saveError: null`). On error, the error message is written there; on success it's cleared to `null` |

On error, `$try` returns `undefined` instead of throwing.