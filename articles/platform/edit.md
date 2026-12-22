# Edit

Build and change a project by chatting.

---

## Ask for Changes

Describe what you want as you would to a person. If something isn't right, say so.

> `Make the headline bigger and center it`{copy}
> `Show our product list from this spreadsheet`{copy}
> `Add a French version`{copy}
> `Make it look like this screenshot`{copy}

---

## Preview

In a code session, ask your AI to `preview my project`{.prompt copy}. It opens next to the conversation, or in your browser, and updates as your AI works. Only you can see it; to share a version, publish it to [staging](/docs/platform/publish#staging-then-live).

If the preview stops, ask your AI to `restart the preview`{.prompt copy}. Your work is saved in the project's folder either way.

In a chat, your AI publishes to staging for you to check there, unless your app shows a preview, like Grok's Build mode.

### Edit on the Page

The bar at the bottom of the preview has a pencil. Turn it on, then click anything on the page to select it.

- **Words:** click selected text to rewrite it. The buttons above it turn bold, italic and links on or off, and the **T** menu has the rest of the formatting.
- **Move:** drag a selected element to a new spot.
- **More:** right-click, or use the **⋯** button, to duplicate, delete or lock an element, change its styles, or give it a tooltip in its attributes. The menu opens on whichever tab you used last.
- **Add or replace:** the menu's **+** tab adds [Manifest elements](/docs/framework/elements), common HTML elements and your project's own components. The buttons in its search field choose where: before, after or inside the selected element, or in its place. Replacing keeps its words and styles, so a paragraph can become a heading.

Every change is saved to your project's files straight away. Undo with <kbd>⌘ Z</kbd> (<kbd>Ctrl Z</kbd> on Windows). Tap <kbd>⌥</kbd> to switch between using the page and editing it, and press <kbd>Esc</kbd> to select the element around the one you picked. The bar's menu has the rest, including the shortcuts and a theme editor for colors and fonts, with a light and a dark mode swatch for each color.

Anything you can't do on the page, ask your AI. Edits stay in your preview until you publish them.

---

## What Your AI Knows

The Manifest plugin teaches your AI how to build with the [Manifest framework](/docs/framework). It uses this on its own, so there's nothing to name.

| Area | Prompt ideas |
|---|---|
| Pages and layout | `Add an About page`{.prompt copy} `Put these three cards in a row`{.prompt copy} |
| Look and feel | `Use our brand colors`{.prompt copy} `Make the buttons rounder`{.prompt copy} |
| Forms and data | `Add a contact form`{.prompt copy} `Load our team from this file`{.prompt copy} |
| Accounts | `Let people sign in`{.prompt copy} |
| Languages | `Add a French version`{.prompt copy} |
| Search and sharing | `Improve how pages look when shared`{.prompt copy} |
| Checking | `Check everything works before I publish`{.prompt copy} |

Projects made with other tools, like React, keep working the way they were made.

---

## Working as a Team

When several people edit a project, start each session with everyone's latest changes: ask your AI to `download the latest published version`{.prompt copy}, or, if the project is on [GitHub](/docs/platform/github-sync), to `get the latest changes`{.prompt copy}.

If someone published since your copy was made, Manifest stops you from publishing over their work, and your AI helps you catch up first.
