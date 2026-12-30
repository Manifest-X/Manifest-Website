# Edit

Build and change a project by chatting.

---

## Ask for Changes

Describe what you want as you would to a person. If something isn't right, say so.

> `Make the headline bigger and centre it`{copy}
> `Show our product list from this spreadsheet`{copy}
> `Add a French version`{copy}
> `Make it look like this screenshot`{copy}

---

## Preview

In a code session, ask your AI to `preview my project`{.prompt copy}. It opens next to the conversation, or in your browser, and updates as your AI works. Only you can see it; to share a version, publish it to [staging](/docs/platform/publish#staging-then-live).

If the preview stops, ask your AI to `restart the preview`{.prompt copy}. Your work is saved in the project's folder either way.

In a chat, your AI publishes to staging for you to check there, unless your app shows a preview, like Grok's Build mode.

---

## Edit on the Page

You can also make changes yourself, right on the page. The bar appears on previews of projects built with the Manifest framework.

1. In the preview's bar, turn on the pencil.
2. Click some text and type.
3. Click anything else to select it, then use the **⋯** button above it, or right-click, to see what you can change.

Every change is saved to your project's files straight away, and nothing goes online until you publish. Undo with <kbd>⌘ Z</kbd>, and ask your AI for anything you can't do on the page.

The bar has an eye for using the page, a pencil for editing it, and **⋯** for a panel with four tabs, named **Options**, **Pages**, **Layers**, and **Theme**. Tap <kbd>⌥</kbd> to switch between using the page and editing it. On Windows, <kbd>⌥</kbd> is <kbd>Alt</kbd> and <kbd>⌘</kbd> is <kbd>Ctrl</kbd> throughout this page.

### Text and Lists

- **Words:** click text once to type in it. Buttons and links are selected first, so click them again to change their words. <kbd>Return</kbd> starts a new line, and your words are saved when you click away or press <kbd>Esc</kbd>. Words that come from a markdown, data, or translations file, or that belong to a component, have no separate lines, so <kbd>Return</kbd> saves them.
- **Formatting:** the buttons above the text add bold, italic, and links, and the **T** menu has the rest, such as underline and highlight. A link can open in a new tab.
- **Emoji and icons:** the smiley button searches emoji and over 200,000 icons, and adds the one you pick where you're typing. Icons work in text written on the page itself.
- **Lists:** type `-` or `1.` and a space at the start of a line to begin a list. <kbd>Return</kbd> adds an item, <kbd>Tab</kbd> tucks it under the one above, and <kbd>⇧ Tab</kbd> moves it back out. Press <kbd>Return</kbd> on an empty item to finish the list.
- **Code:** click a selected code block to change its code. <kbd>Tab</kbd> indents, and the code is coloured again when you click away.

### Move, Copy, and Style

- **Move:** drag an element to a new spot. A selected one can also be dragged by its name in the label above it, even while you're typing in it. The element it would land in is lightly shaded, and a line shows where it goes.
- **Select what's around it:** press <kbd>Esc</kbd> to go from an element to the one that holds it, up to the page itself.
- **Several at once:** <kbd>⇧</kbd>-click elements to select them together, and <kbd>⇧</kbd>-click one again to leave it out. Or drag from an empty part of the page to draw a box that selects everything it touches. To start the box on top of an element, hold <kbd>⇧</kbd> while you drag. A box drawn inside a card picks what's in the card. Drag any of them to move them all, use the **⋯** menu to duplicate, copy, cut, lock, or delete them together, or add a style to all of them in the **Styles** tab.
- **The ⋯ menu:** its first tab duplicates, copies, moves, locks, or deletes the element. A locked element can't be changed until you unlock it. The other tabs are **Styles**, **Settings**, and **Add**, and the menu opens on whichever you used last.
- **Styles:** the list starts with the common ones for that kind of element, such as colours, spacing, and text sizes. Click a style that's already on to see the ones like it, such as every padding size. <kbd>⌘</kbd>-click any element to go straight to its styles.

### Settings

The **Settings** tab has the settings for the kind of element you selected, and changes apply as you make them. Most elements can have a tooltip, which is a short note that shows when the pointer rests on them.

| Element | What you can set |
|---|---|
| Button | What a click does, from **Action**. It can go to a page, show a message, or open a dialog, menu, or sidebar on the page. In a form, it can also send or clear the form. |
| Link | Where it goes, whether it opens in a new tab, and whether it looks like a button |
| Image, video, or audio | The file, from your computer or a web address, and a description for images |
| Form | Where it sends to, and what happens **After sending**. Visitors can stay on the page or go to another one, such as a thank-you page. |
| Form field | Its label, where the label sits, whether it's required, and more, such as a dropdown's options, one per line |
| Chart | The kind of chart, its numbers and labels, its colours, and what it shows, such as a legend |
| Avatar | A picture, initials, and an icon. Initials show when there's no picture, and the icon shows when there are no initials. |
| Embedded page | The address of the page shown inside yours |

- **Labels and fields:** a form field and its label are selected together. Click again to go inside and change the label's words or select the field alone.
- **Receiving forms:** a form set to **Manifest Forms** needs to be set up once, so ask your AI to `set up my contact form`{.prompt copy}.
- **Content from data:** a chart filled in from data or code can't be changed here, so ask your AI. A tooltip that comes from your data is saved back to it.

### Add and Replace

- **Add or replace:** the menu's **Add** tab has your project's own components, [Manifest elements](/docs/framework/elements), and common HTML elements. The buttons in its search field choose where the new one goes, which is before, after, or inside the selected element, or in its place. Replacing keeps its words and styles, so a paragraph can become a heading. Images, figures, videos, and audio ask for a file or a web address, and new text opens ready to type.
- **Add between:** point near the end of an element (its right edge in a row, its bottom edge otherwise), or into the gap after it, and a **+** appears. An empty box shows one in its middle. Click it to choose what goes there.
- **Dialogs and menus:** select the button that opens one, then choose **Open dialog to edit** (or menu, or sidebar) to change what's inside. Click outside it to close it. To edit another tab or an accordion's answer, <kbd>⌥</kbd>-click it open first.

### Components

A component is a piece your project uses in several places, such as a header or a card. Each place it appears is a copy, and what you change decides which copies change.

| What you change | What it affects |
|---|---|
| Words, links, and images inside a copy | That copy only |
| Styles and attributes of the whole copy | Every copy, unless you choose **This copy** first |
| Styles of a part inside it, or adding, moving, and deleting parts | Every copy |

The **This copy** and **Every copy** switch is at the top of the **Styles** and **Settings** tabs when a whole copy is selected. It starts on **Every copy**, and stays where you leave it until you close the preview. Every copy means everywhere the component is used, including your other pages.

The **⋯** menu has the rest.

- **Make component** turns an element into a component, so you can add copies of it elsewhere.
- **Detach this copy** turns one copy into ordinary elements, so later changes to the component don't reach it.
- **Use this copy's content everywhere** gives every copy this copy's words, links, and images. **Restore the original content** undoes this copy's own.
- **Delete component** (also the **×** on a component in the **Add** tab) removes the component. Its copies stay on their pages as ordinary elements.

### Pages and Layers

- **Pages:** <kbd>⌥ P</kbd> lists your project's pages. Click one to open it, or use its **⋯** menu to change its address, duplicate it, delete it, or make it the home page, which moves the current home page to an address you choose. Links to a page are updated when its address changes, unless you untick **Update links to this page**, and a mark shows any page that no link reaches. To add a new page, ask your AI.
- **Layers:** <kbd>⌥ L</kbd> lists every element on the page as a tree. Click a row to select its element, point at one to find it on the page, and drag rows to move elements before, after, or inside others. Each row can lock its element, or hide it for now so you can reach what's behind it. Hiding only lasts until the page reloads and changes no files.
- **The page itself:** click the page's background to select it. From there you can change its styles and attributes, add elements at its end, or open the theme. Drop an element on the background to move it into the page itself. Click the background again, or press <kbd>Esc</kbd>, to unselect it.

### Theme

<kbd>⌥ T</kbd> opens the colours, gradients, fonts, and sizes used across your whole project.

- **Colours:** each one has a light and a dark mode swatch that opens a colour picker, with the Tailwind and iOS palettes.
- **Gradients:** **Add gradient** names a new one, its swatches open the picker, and the page follows along as you drag. Its **⋯** menu removes it once no page uses it. In an element's styles, each gradient can be its background or fill its text.
- **Fonts:** choose any Google Font, and its files are added to your project so your pages don't load it from Google. Undoing the choice removes them again. A font's **⋯** menu renames it or chooses which text uses it, such as headings.
- **Sizes:** type a new size, or use the arrow keys to step it up or down.

### Options

<kbd>⌥ O</kbd> shows your project's name and plan, its staging and live addresses, and links to its dashboard and folder. It also has the editor's own settings.

- **Start in edit mode** turns the pencil on whenever a preview opens.
- **Show class names in styles** adds each style's code name beside it.
- **Bar and panel position** puts the bar at the top, bottom, or either side.
- **Editor language** has about 30 languages. It changes the editor's own words, not your project's.
- **Editor colour mode** can be light, dark, or matched to the page.
- **Hide this bar** puts the bar away. Press <kbd>⌥ H</kbd> to bring it back.
- **Send feedback** writes to the Manifest team. Add your email if you'd like a reply.

The editor also sends anonymous usage stats, which are counts of the editor tools used, in one summary for each day you use it, and never your pages or words. Turn them off with **Share anonymous usage stats**. The [privacy policy](/legal/privacy) has the details.

On the Free plan the preview shows the Made with Manifest badge, as your published pages will.

### Keyboard Shortcuts

With the pencil on, press <kbd>?</kbd> to see these in the editor.

| To | Mac | Windows |
|---|---|---|
| Switch between using and editing the page | Tap <kbd>⌥</kbd> | Tap <kbd>Alt</kbd> |
| Use the page for one click while editing | <kbd>⌥</kbd>-click | <kbd>Alt</kbd>-click |
| Select an element and open its styles | <kbd>⌘</kbd>-click | <kbd>Ctrl</kbd>-click |
| Add an element to the selection, or take it out | <kbd>⇧</kbd>-click | <kbd>Shift</kbd>-click |
| Select everything a box touches | Drag from empty space, or <kbd>⇧</kbd>-drag | Drag from empty space, or <kbd>Shift</kbd>-drag |
| Edit the text, or select what's inside | <kbd>Return</kbd> | <kbd>Enter</kbd> |
| Select the element around it | <kbd>Esc</kbd> | <kbd>Esc</kbd> |
| Copy, cut, or paste after | <kbd>⌘ C</kbd> <kbd>⌘ X</kbd> <kbd>⌘ V</kbd> | <kbd>Ctrl C</kbd> <kbd>Ctrl X</kbd> <kbd>Ctrl V</kbd> |
| Duplicate | <kbd>⌘ D</kbd> | <kbd>Ctrl D</kbd> |
| Lock or unlock | <kbd>⇧ ⌘ L</kbd> | <kbd>Ctrl Shift L</kbd> |
| Delete | <kbd>⌫</kbd> | <kbd>Delete</kbd> |
| Delete while typing | <kbd>⌘ ⇧ ⌫</kbd> | <kbd>Ctrl Shift Delete</kbd> |
| Bold, italic, underline, or link | <kbd>⌘ B</kbd> <kbd>⌘ I</kbd> <kbd>⌘ U</kbd> <kbd>⌘ K</kbd> | <kbd>Ctrl B</kbd> <kbd>Ctrl I</kbd> <kbd>Ctrl U</kbd> <kbd>Ctrl K</kbd> |
| Undo or redo | <kbd>⌘ Z</kbd> <kbd>⌘ ⇧ Z</kbd> | <kbd>Ctrl Z</kbd> <kbd>Ctrl Shift Z</kbd> |
| Options, Pages, Layers, or Theme | <kbd>⌥ O</kbd> <kbd>⌥ P</kbd> <kbd>⌥ L</kbd> <kbd>⌥ T</kbd> | <kbd>Alt O</kbd> <kbd>Alt P</kbd> <kbd>Alt L</kbd> <kbd>Alt T</kbd> |
| Hide or show the bar | <kbd>⌥ H</kbd> | <kbd>Alt H</kbd> |

---

## What Your AI Knows

The Manifest plugin teaches your AI how to build with the [Manifest framework](/docs/framework). It uses this on its own, so there's nothing to name.

| Area | Prompt ideas |
|---|---|
| Pages and layout | `Add an About page`{.prompt copy} `Put these three cards in a row`{.prompt copy} |
| Look and feel | `Use our brand colours`{.prompt copy} `Make the buttons rounder`{.prompt copy} |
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
