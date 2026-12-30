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

The preview's bar has a pencil. Turn it on, then click anything on the page to select it.

- **Words:** click selected text to rewrite it. <kbd>Return</kbd> starts a new line, and your words are saved when you click away or press <kbd>Esc</kbd>. Words that come from a markdown, data or translations file have no separate lines, so <kbd>Return</kbd> saves them. The buttons above the text turn bold, italic and links on or off, and the **T** menu has the rest of the formatting. A link can open in a new tab.
- **Code:** click a selected code block to change its code. <kbd>Tab</kbd> indents, and the code is highlighted again when you click away.
- **Move:** drag an element to a new spot. A selected one can also be dragged by its name in the label above it, even while you're typing in it. The element it would land in is lightly shaded, and a line shows where it goes.
- **Several at once:** <kbd>⇧</kbd>-click elements to select them together, and <kbd>⇧</kbd>-click one again to leave it out. Or hold <kbd>⇧</kbd> and drag a box across the page to select everything it touches. A box drawn inside a card picks what's in the card. Drag any of them to move them all, and right-click or use the **⋯** menu to duplicate, copy, cut, paste after, lock, or delete them together. Their **Styles** tab adds a style to all of them at once.
- **More:** right-click, or use the **⋯** button, to duplicate, delete or lock an element, change its styles, or set its attributes, like a tooltip or a link that looks like a button. The settings also replace an image, video or audio file, set an embedded page's address, and list a dropdown's options, one per line. Changes apply as you make them. The styles list starts with the common ones for that kind of element. Click a style to see the ones like it, such as every padding size. The menu opens on whichever tab you used last.
- **Components:** words, links, images and styles you change in one copy of a component change that copy only. The menu's **Apply content to component** gives every copy this copy's content, and **Reset to component content** undoes this copy's own. **Delete component** (also the **×** on a component in the **+** tab) keeps every copy on its page as ordinary elements.
- **Dialogs and menus:** select the button that opens one, then choose **Open dialog to edit** (or menu, or sidebar) to change what's inside. Click outside it to close it. To edit another tab or an accordion's answer, <kbd>⌥</kbd>-click it open first.
- **Add or replace:** the menu's **+** tab adds [Manifest elements](/docs/framework/elements), common HTML elements and your project's own components. The buttons in its search field choose where: before, after or inside the selected element, or in its place. Replacing keeps its words and styles, so a paragraph can become a heading. Images, figures, SVGs, videos and audio ask for a file from your computer, and new text opens ready to type.
- **Add between:** point near the end of an element (its right edge in a row, its bottom edge otherwise), or into the gap after it, and a **+** appears. An empty box shows one in its middle. Click it to choose what goes there.
- **The page:** click the page's background, or press <kbd>Esc</kbd> on an element at the top, to select the page itself. Its label stays in the top left corner as you scroll. From there you can change the page's styles and attributes, add elements at its end, or open the theme. Drop an element on the page's background to move it into the page itself. Click the background again, or press <kbd>Esc</kbd>, to unselect it.
- **Layers:** <kbd>⌥ L</kbd> (or **Layers** in the bar's menu) lists every element on the page as a tree, beside the page. Click a row to select its element, point at one to find it on the page, and drag rows to move elements before, after or inside others. Each row can lock its element, or hide it for now so you can reach what's behind it. Hiding only lasts until the page reloads and changes no files. On a narrow window the list opens in the middle instead.

Every change is saved to your project's files straight away. Undo with <kbd>⌘ Z</kbd> (<kbd>Ctrl Z</kbd> on Windows). Tap <kbd>⌥</kbd> to switch between using the page and editing it, and press <kbd>Esc</kbd> to select the element around the one you picked, up to the page.

The bar's menu shows your project's name and plan, its staging and live addresses, and the rest: the shortcuts, a folder shortcut, where the bar sits (top, bottom or either side) and layers (<kbd>⌥ L</kbd>), a theme editor (<kbd>⌥ T</kbd>) for colours, gradients, fonts and sizes. Each colour has a light and a dark mode swatch that opens Manifest's colour picker, with the Tailwind and iOS palettes. Gradients work the same way. **Add gradient** names a new one, its swatches open the picker's gradient editor, and the page follows along as you drag. Its **⋯** menu removes it once no page uses it. In an element's styles, each gradient can be its background or fill its text. A font can be any Google Font: choosing one adds its files to your project, so your pages don't load it from Google. Undoing the choice removes them again. Arrow keys step sizes up or down. On the Free plan the preview shows the Made with Manifest badge, as your published pages will.

Anything you can't do on the page, ask your AI. Edits stay in your preview until you publish them.

**Send feedback** in the bar's menu writes to the Manifest team with an idea or a problem. Add your email if you'd like a reply. The editor also asks once whether to share anonymous usage statistics, which are counts of the editor tools used, sent once a day and never your pages or words. Change your answer any time with **Share anonymous usage stats** in the menu. The [privacy policy](/legal/privacy) has the details.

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
