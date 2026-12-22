# Publish

Put a project online, check changes first, and use your own domain.

---

## Put It Online

> `Put it online`{copy}

Your AI publishes the project and replies with its address, like `acme-launch.manifestx.ai`. Projects made with other tools, like React, are published as they are.

In a chat, your AI sends the files from the conversation, so a project can be up to 10 MB and 300 files, with each file up to 2 MB. A code session publishes from the folder on your computer, with no size limit. See [Chats or code sessions](/docs/platform/introduction#chats-or-code-sessions).

---

## Staging, Then Live

Every project has two addresses: **staging** for checking changes, and **live** for everyone else. Search engines skip staging, but anyone with its address can open it.

1. Ask your AI to `publish to staging`{.prompt copy}, then open the staging address.
2. When it looks right, ask your AI to `take it live`{.prompt copy}. The exact version you checked goes live.

If you don't say which, your AI publishes live.

### Check a Version First

> `Give me a preview link for this version, without changing staging`{copy}

Your AI saves the version and replies with a preview address for just that version, while staging stays as it is. When it looks right, ask your AI to `take that version live`{.prompt copy}. To name a version, ask, like `call it v2.4`{.prompt copy}.

Preview addresses show the pages only. Forms, payments and AI chat work on staging and live.

---

## Search-Ready Pages

> `Make my site ready for search engines`{copy}

Search engines and AI assistants can miss what appears on a page after it loads, so a site can look nearly empty to them. With search-ready pages on, Manifest saves each live release as finished pages they can read in full, with titles, descriptions, a sitemap and link previews. It's free on every plan.

Your AI turns it on for sites meant to be found, like a business site, blog or portfolio. Each live release takes a few minutes to finish.

---

## Rollbacks

> `Put the previous version back`{copy}

Manifest keeps the last 5 versions of staging and live. On Pro, your AI can put any of them back. On any plan, you can ask for a downloaded copy of one.

---

## Custom Domains

> `Connect example.com to my project`{copy}

Your AI tells you exactly what to add where you bought the domain. The domain stays where it is, and Manifest sets up its security certificate and renews it for you.

- **A domain on its own, like `example.com`:** two settings, one that points the domain to Manifest and one that proves it's yours.
- **A subdomain, like `shop.example.com`:** one setting.
- **Visitors typing `www`?** Add the extra setting your AI gives you, and they're sent to `example.com`.
- **Moving a live domain?** Tell your AI first, and nothing goes offline during the move.
- **Not connected yet?** Manifest checks again every day, and the domain goes live on its own once its settings are right. If it's still not connected after 30 days, it's removed; ask your AI to connect it again.
- **To change the `.manifestx.ai` address**, ask your AI to `change my address to acme-launch`{.prompt copy}. The old address stops working, and once it has been live for a day, it's kept for your projects for 90 days so nobody else can take it.

---

## Shortcuts

Some apps, like Claude's Code tab, let you type these shortcuts instead of asking.

| Shortcut | Same as asking |
|---|---|
| `/mnfst:preview` | `Preview my project`{.prompt copy} |
| `/mnfst:staging` | `Publish to staging`{.prompt copy} |
| `/mnfst:publish` | `Take it live`{.prompt copy} |
| `/mnfst:status` | `What's the status of my project?`{.prompt copy} |

---

## Phone Apps

Projects built with the Manifest framework can also become iPhone and Android apps.

> `Turn this project into an iPhone and Android app`{copy}

Your AI sets up the app and can add features like Face ID and notifications. You submit it to the app stores yourself, with your own developer accounts. See [Native Apps](/docs/framework/publishing/native-apps).

---

## Badge and Showcase

Free projects show a small "Made with Manifest" badge and may be featured in Manifest's <a href="/#showcase" target="_blank">showcase</a>. Pro removes the badge, and you can ask your AI to `keep my project out of the showcase`{.prompt copy}.
