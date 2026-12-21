# Introduction

Connect Manifest to your AI app, then build and publish by chatting.

---

## What Manifest Does

Manifest lets your AI put what it builds online, and keep it running: hosting, staging, domains, analytics, and teams. You describe what you want; your AI does the work. It's free to start.

---

## Connect Your AI App

Do this once, in the app you use. Each app opens the same sign-in, with Google, GitHub, or your email, which creates your free Manifest account. You never share a password or key with your AI.

### Claude

1. In Claude, go to **Plugins**, select **Add**, then **Add marketplace > Add from a repository**.
2. Paste this repository address, then select **Sync**: `https://github.com/Manifest-X/manifest-plugin`{copy}
3. Select **Add** next to **Manifest X**. If Claude asks you to confirm, select **Continue**.
4. Open Manifest X and select **Finish setup**, then connect Manifest and sign in.

Manifest is now available in every new Claude session, including the Code tab.

If you use Claude Code in a terminal, run `/plugin marketplace add Manifest-X/manifest-plugin`{copy}, then `/plugin install mnfst@mnfst`{copy}.

### ChatGPT

1. Go to <a href="https://chatgpt.com/plugins" target="_blank">chatgpt.com/plugins</a>, select **+**, then **Add custom MCP server**.
2. Name it Manifest, and paste the server URL: `https://mcp.manifestx.dev/mcp`{copy}
3. Choose OAuth, select **Create**, and sign in.
4. In a new chat, type **@** and choose Manifest.

OpenAI offers custom servers on ChatGPT Business, Enterprise, and Edu workspaces, where an admin may need to add it for you. This route adds Manifest's tools; the building guides from the Manifest plugin come with the ChatGPT directory listing.

### Codex

1. Run `codex plugin marketplace add Manifest-X/manifest-plugin`{copy}
2. In the ChatGPT desktop app, open the **Plugins Directory**, choose the Manifest marketplace, and install **Manifest**.
3. Sign in when Codex asks.

For the tools alone, without the plugin's building guides, run `codex mcp add manifest --url https://mcp.manifestx.dev/mcp`{copy}, then `codex mcp login manifest`{copy}.

### Grok Build

1. Run `grok plugin install Manifest-X/manifest-plugin --trust`{copy}
2. Open **Customize**, filter by **MCPs**, and select **Authenticate** next to Manifest to sign in.

::: brand icon="lucide:info"
Any app that supports remote MCP servers can connect with the server URL `https://mcp.manifestx.dev/mcp`{copy}. It connects the same account, but without the plugin's skills, so your AI knows less about building and publishing with Manifest. Use the plugin when your app offers it.
:::

---

## Chat or Coding Apps

Manifest works in two kinds of session:

- **Chats** are everyday AI conversations, with nothing to set up. Your AI keeps the project's files in the conversation and sends them to Manifest when it publishes.
- **Coding apps**, like Claude's Code tab, Codex, or Grok Build, work in a folder on your computer, so projects can be any size, and they can show a live preview.

### In Claude

Claude has both kinds of session:

- **Chat sessions** (and Cowork) are everyday Claude conversations.
- **Code sessions** are in the **Code** tab of the Claude desktop app.

| | Code session | Chat session |
|---|---|---|
| Build and publish | ✓ | Projects up to 10 MB and 300 files |
| Preview in the Claude app | ✓ | |
| Pick up where you left off | Open the same folder | Continue in the same session |
| Publish live, connect domains | ✓ | ✓ |
| Invite a team, roll back (Pro) | ✓ | ✓ |
| See visitors | ✓ | ✓ |

### Your Project Folder

A coding app works in a folder you choose:

1. Make an empty folder wherever you keep your documents, named after the project, like `bakery-site`.
2. Open that folder in your coding app. In the Claude desktop app, open the **Code** tab, start a new session, choose **This computer** for the environment, then choose the folder.
3. Ask your AI to build with Manifest. It saves everything in the folder as it works.

In Claude, cloud and SSH environments run the session on another machine, so the folder and the live preview aren't on your computer. Use **This computer** for Manifest projects.

The folder is your working copy. Manifest stores what you publish online, including the last 5 versions, which you can [download](/docs/platform/publish#rollbacks) anytime. For a backup of the folder itself, use [GitHub Sync](/docs/platform/github-sync).

For anything you'll keep growing, start in a coding app.

---

## Start a Session

Name Manifest in your first message, so your AI knows to use it.

> `Build a landing page for our bakery with Manifest`{copy}
> `Publish this project with Manifest`{copy}

To come back to a project in a coding app, open its folder: it includes an instructions file, `CLAUDE.md` in Claude or `AGENTS.md` in Codex and others, that tells your AI it's a Manifest project. In any session, you can also name the project, like `let's work on the bakery site`{.prompt copy}.

---

## What You Can Ask

As with anything in your AI app, you can ask for whatever you have in mind, in your own words. These are a few ideas to get started.

| To | Prompt ideas |
|---|---|
| [Build](/docs/platform/edit) | `Build a client portal where customers sign in`{.prompt copy} `Make a quiz game for our trade show`{.prompt copy} |
| Draw inspiration | `Capture the vibe of this other site`{.prompt copy} `Grab our theme from our old website`{.prompt copy} |
| [Change](/docs/platform/edit) | `Use our brand colors: navy and orange`{.prompt copy} `Add a French version`{.prompt copy} |
| [Publish](/docs/platform/publish) | `Put it online`{.prompt copy} `Take staging live`{.prompt copy} |
| [Use a domain](/docs/platform/publish#custom-domains) | `Connect www.example.com`{.prompt copy} |
| [Undo](/docs/platform/publish#rollbacks) | `Put the previous version back`{.prompt copy} |
| [Invite people](/docs/platform/manage#teams) | `Invite sam@example.com`{.prompt copy} |
| [See visitors](/docs/platform/manage#analytics) | `How many people visited this week?`{.prompt copy} |
| [Upgrade](/docs/platform/manage#plans) | `Upgrade this project to Pro`{.prompt copy} |
| [Get help](/docs/platform/manage#expert-help) | `Ask the Manifest team for expert help`{.prompt copy} |

---

## Good to Know

- **Any framework.** Your AI builds new projects with the open-source [Manifest framework](/docs/framework) unless you ask for another, like React or Svelte. Projects you already have work too. Manifest publishes anything that builds to plain web files.
- **No server code.** Manifest runs what works in the browser. Your AI can add sign-ins and saved data with an Appwrite account.
- **Your work stays yours.** On any plan, you can download a copy of any of the last 5 published versions.

---

## If Something Goes Wrong

| If | Try this |
|---|---|
| Your AI doesn't use Manifest | Name Manifest in your message, and check Manifest is added in your app's plugin settings. |
| Manifest stops responding or asks you to sign in | Sign in again from your app's plugin settings. In Claude, open Manifest X in **Plugins** and select **Connect** next to Manifest. |
| A project is too big for a chat | Continue it in a coding app. |
| The preview won't start | Your AI may need to install Node.js, a free tool. Ask it to. |
| A new domain doesn't load yet | Domain changes take a while to spread. Ask `is my domain ready?`{.prompt copy} |
| Anything else | Tell your AI what you expected and what happened. If it can't fix it, <a href="/support#contact" target="_blank">contact the team</a>. |
