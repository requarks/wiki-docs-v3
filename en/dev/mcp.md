---
title: MCP
description: Manage the Model Context Protocol server
published: true
date: '2027-01-01T19:48:02.196Z'
tags: []
editor: markdown
dateCreated: '2026-08-29T02:01:45.818Z'
---

# Overview

Wiki.js has an **optional** *(off by default)* built-in **Model Context Protocol (MCP) server**. With it, AI assistants such as Claude Code, Claude Desktop, VS Code, Cursor, and the claude.ai and ChatGPT connectors can **search and read** (and optionally **write and contribute to**) your wiki.

These assistants act **on behalf of a user**, through a [Personal Access Token (PAT)](/guide/profile#personal-access-tokens) or by [signing in with OAuth](#signing-in-with-oauth). They can only perform actions the user is allowed to perform. The user can further limit access by selecting specific access scopes. An administrator can also allow read-only [anonymous access](#access).

## Capabilities

### Answering from the wiki

The main use is letting an assistant answer questions from your documentation instead of from its own memory or from the web. For example:

- "What does our runbook say about rotating the database credentials?"
- "Which of our services still use the old auth library?"
- "Summarize the onboarding guide for a contractor."

To answer, an assistant can:

- **Search** with the wiki's own full-text search. It can filter by path, tags and locale, and each result comes with a snippet showing why it matched. If you don't name a locale, the search covers every locale of the site.
- **Browse the tree** to see what a section contains without reading every page in it.
- **List tags and recent changes** to learn how the wiki is organized and what was updated lately.
- **Read a page** by its URL, by its path, or by its ID. A long page is read in parts: the outline first, then only the section that matters.
- **Follow links** in both directions: what a page links to and what links to it.
- **Read the history**: list a page's versions, read an old version, and compare two versions, including the reason given for each change.
- **Look up glossary terms**, where the wiki defines its own vocabulary.
- **Read comments** on a page, or the latest comments across the site *(built-in comments only)*.
- **Query [bases](/guide/editors/bases)**: list them, read their tables, fields and views, then filter, sort and summarize their records.
- **Read the navigation** a page shows in its sidebar.
- **List the pages you are watching**.
- **List and view files and images**. Images of up to 1 MB and text files come back in a form the model can read. This is optional and off by default.
- **Read files in the [data rooms](/guide/editors/data-room)** you are in. This is optional and off by default, and each room must also allow AI assistants.

Every answer can be cited. Each page found by a search carries its URL, title, locale and last-updated date, so the assistant can link you to its source. Because the last updated date is included, the assistant can tell you when the information it relies on is old.

### Contributing to the wiki

An assistant can write new / updated knowledge back:

- **Create a page** for something that isn't documented yet.
- **Update a page** that is wrong or out of date. Small, targeted edits are preferred over rewriting the whole page.
- **Suggest an edit** for the page's reviewers to approve, when the person doesn't have edit rights on that page.
- **Post a comment** to flag a problem, or reply to one. The comment can highlight the exact passages it refers to.
- **Define or update glossary terms** so they can be referred to in pages.
- **Create and edit bases**: add, change and delete records, tables, fields and views.
- **Update navigation menus** that the user is allowed to manage.
- **Watch or stop watching a page** for the user.
- **Upload an image or file** of up to 3 MB, such as a screenshot for a page *(optional, off by default)*.
- **Upload, edit, rename and delete files in data rooms** *(optional, off by default)*.
- **Move or delete pages**, and delete empty folders. This is optional and off by default. A deleted page goes to the recycle bin.

A page written by an assistant is **an ordinary page edit**. It lives in the same tree, under the same page rules and in the same history as any other edit. It shows up in search and recent changes, it notifies the page's watchers, and it is mirrored to storage targets. Nothing an assistant writes to a page is hidden, and it can all be reviewed and reverted.

> [!NOTE]
> - **Creating or updating a page needs a reason.** This applies even on sites where a reason for change is normally optional. The reason appears in the page history, and it becomes the commit message on a Git storage target.
> - **Every page edit is marked as made through MCP.** The version shows an **AI** badge next to the author's name in the page history, and on the page itself while the latest version is the assistant's version. The author is still the person who owns the token, because they are accountable for it. The badge tells readers which edits that person typed and which an assistant made for them. This badge can be hidden in the Administration Area.
> - **Page updates are checked against the version the assistant read.** If someone saved the page in the meantime, the edit is refused and the assistant is shown the current version, so it never overwrites a change it didn't see.
> - **An edit is refused while someone has the page open in the editor** to prevent an assistant overwriting an active editing session. The assistant is told to suggest the edit or try again later.
> - **Bases are edited live.** There is no draft: a change is seen at once by everybody who has the base open. Deleted records go to the trash of the base.
> - **Not everything can be undone.** Navigation menus keep no history, and a file deleted from a data room is gone for good.
> - **Broken links are reported.** After a write, the assistant is told about any links in the new content that don't lead to a page, so it can fix them in the same task.

### What it does not do

- **No administration.** There are no tools for users, groups, settings, storage or sites. A token can't reach the admin area, even if its owner is an administrator. This is by design and these actions are better served by the standard REST API.
- **No AI inside the wiki.** The wiki itself doesn't run a model, and it doesn't summarise, embed or rewrite anything. It simply doesn't make sense to add such features at the moment, which are better served by dedicated AI tools that can instead read and write to the wiki as needed.

# Getting Connected

## Requirements

- An administrator has enabled the necessary [prerequisites](#prerequisites) on your wiki.
- You belong in a group that holds the **`use:mcp`** permission. Otherwise, the **Connect an AI Assistant** tab under the **Profile** :la:arrow-right: **Personal Access Tokens** page will tell you that you may not connect an assistant. The tab is not shown at all while MCP is turned off or personal access tokens are not allowed for your account.

## Create a token

::block-steps
1. Go to the **Profile** :la:arrow-right: **Personal Access Tokens** page.
2. Open the **Connect an AI Assistant** tab.
3. Click the **Create a Token for an Assistant** button. This opens a dialog with **Read** access to **Pages** and **Glossary** preselected.
    > [!NOTE]
    > The **AI Assistants (MCP)** option limits what an assistant can do with the scopes above it. It is preset to **As Granted Above**: to let an assistant write to pages, simply set **Pages** to **Read & Write**. Set it to **Read-only** to prevent any write, regardless of the other scopes. When creating a token from the **New Token** button instead, this option starts **Off** and must be turned on.
4. Give it a name (e.g. "*Claude Code Read-Only*"), select an expiry and create the token.
5. Copy the token or use the provided commands/settings for your AI / IDE client.
    > [!IMPORTANT]
    > The token will **NOT** be shown again. Make sure to copy it before closing the dialog.
::

## Configure your client

The server URL is the wiki's own address followed by `/_mcp`, for example `https://wiki.example.com/_mcp`. **Each site answers on its own hostname** and an assistant connected to one site sees only that site.

**Claude Code**

```sh
claude mcp add --transport http wiki https://wiki.example.com/_mcp --header "Authorization: Bearer YOUR-TOKEN"
```

**VS Code**, in `.vscode/mcp.json`:

```json
{
  "servers": {
    "wiki": {
      "type": "http",
      "url": "https://wiki.example.com/_mcp",
      "headers": { "Authorization": "Bearer YOUR-TOKEN" }
    }
  }
}
```

**Cursor**, in `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "wiki": {
      "url": "https://wiki.example.com/_mcp",
      "headers": { "Authorization": "Bearer YOUR-TOKEN" }
    }
  }
}
```

Some remote connectors, such as **claude.ai** and **ChatGPT** can't be given a token. Add the server URL as a custom connector and sign in when the connector asks. See [Signing in with OAuth](#signing-in-with-oauth) below.

## Signing in with OAuth

The remote connectors in claude.ai and ChatGPT use OAuth 2.1 to sign in. There's nothing to set up on the wiki for this:

::block-steps
1. Add `https://wiki.example.com/_mcp` *(replacing `wiki.example.com` with your wiki's hostname)* as a custom connector in the client.
2. The client registers itself with the wiki and sends your browser to the wiki's **consent screen**. If you aren't signed in, you'll be prompted to sign in first.
3. The consent screen names the client, the address it will send you back to, and the account it will act as. It shows the scope grid, starting from what the client asked for, or from **Read** access to **Pages** and **Glossary** if it asked for nothing. **You can change any row** before approving and you choose how long the grant lasts.
    > [!NOTE]
    > To let the connector write, set **Read & Write** on **BOTH** the **AI Assistants (MCP)** row and the area it should write to, e.g. **Pages**.
4. Click **Allow** and the connector is connected.
::

An OAuth grant behaves like a personal access token but with two differences: it works **only on the MCP server** and is refused on the REST API, and the tokens it issues last an hour and are refreshed automatically. Grants are listed under the **Profile** :la:arrow-right: **Personal Access Tokens** page with the client's name, marked *connected through OAuth*. Deleting one disconnects that client.

OAuth is available only while MCP, the API and Personal Access Tokens are all enabled.

## Disconnecting

Delete the token (or the OAuth connection) under the **Profile** :la:arrow-right: **Personal Access Tokens** page. It stops working immediately. An administrator can also delete a user's tokens from the user editor.

# Administration

MCP is configured under the **Administration Area** :la:arrow-right: **MCP** page.

> [!TIP]
> The sidebar light next to it shows whether the server is on. It turns amber when MCP is on but the API is off.

MCP is **one setting for the whole instance**. There is no per-site switch. Which sites and pages an assistant sees is decided by page rules, like everything else. The only per-site setting is the guidelines page.

This screen needs the **`manage:system`** permission. Changes apply on the next call, on every instance, with no restart required.

## Enable / Disable

The button in the header turns the MCP server on or off for everybody. It is **off by default**. While it is off, `/_mcp` refuses every request and OAuth isn't offered.

## Prerequisites

**MCP** can be enabled without the following prerequisites, but it will not be fully functional until they are met. The MCP page shows the current state of each one:

- **API** must be enabled. It can be enabled under the **Administration Area** :la:arrow-right: **API Access**. While the API is off, every token is refused and only anonymous access *(if enabled)* can work.
- **Personal Access Tokens** must be allowed. It is set under the **Administration Area** :la:arrow-right: **Authentication** :la:arrow-right: **Configuration**. It can be allowed for everyone, for nobody, only for members of specific groups, or for everyone except members of specific groups. The tokens and OAuth connections of a user who isn't allowed are refused *(they are kept and work again once the user is allowed again)*. If nobody is allowed, only anonymous access *(if enabled)* can work.
- **Puppeteer** extension must be installed. It comes already installed in the container image; it can be installed via the **Administration Area** :la:arrow-right: **Extensions** if not. A page's HTML is normally produced by the editor's browser when it is saved. A page an assistant writes has no browser behind it, so it is rendered in the background by Puppeteer. A page that hasn't been rendered is blank to readers and invisible to search. Without the extension, `create_page` and `update_page` report that they are unavailable and point the assistant to `suggest_edit`. Everything else, such as comments, glossary terms, bases, uploads and suggestions, works without it.

## Access

- **Who May Connect**: Members of a group that holds the **`use:mcp`** permission. Grant it under the **Administration Area** :la:arrow-right: **Groups**.
- **Allow Anonymous Access**: Answer requests that carry no token, as the **Guests** group. Only read-only tools are offered, under the page rules of that group. It is **off by default**. Once turned on, anybody who can reach your wiki can connect an assistant to it and read what the public can read.

## Tools

There is one switch per tool group, each labelled with the scopes its tools need. A group that is off is **offered to no one**, regardless of a token's scopes.

| Group | Scopes | Default | What it offers |
| --- | --- | --- | --- |
| **Search & Browse** | `pages` | On | Search, page tree, tags and recent changes |
| **Read Pages** | `pages` | On | Pages, their outline, links and backlinks, and the records of bases |
| **Page History** | `pages` | On | List, read and compare versions |
| **Glossary** | `glossary` | On | Look up, define and update terms |
| **Navigation** | `navigation` | On | Read and update sidebar menus |
| **Comments** | `comments` | On | Read and post comments |
| **Watched Pages** | `profile` | On | List, watch and stop watching pages |
| **Suggest Edits** | `approvals` | On | Submit an edit to the page's reviewers |
| **Create & Edit Pages** | `pages` | On | Create and update pages and bases |
| **Assets** | `assets` | Off | List, view and upload files |
| **Data Rooms** | `datarooms` | Off | Read, upload, edit, rename and delete files in data rooms |
| **Move & Delete Pages** | `pages` | Off | Move and delete pages, delete empty folders |

Each tool needs the scope listed above **and** the `mcp` scope, both at **Read** for a tool that reads or **Read & Write** for a tool that changes something.

- **Most groups with write tools are on by default.** The scopes given to each token determine whether write is allowed. Turn **Create & Edit Pages** off if no assistant should edit pages or bases directly on this wiki, regardless of what the tokens allow.
- **Assets** is off by default. Binary content is expensive in a model's context and an upload is the one write that isn't text a person can review in a diff.
- **Data Rooms** is off by default. A data room is private to the people in it, and what an assistant reads there is sent to the service that runs the assistant. On top of this switch, a manager of each room must turn on **Allow AI Assistants** in the room menu, and the token needs the **Data Rooms** scope.
- **Move & Delete Pages** is off by default, and turning it on shows a warning. Moves and deletions reorganize the wiki rather than add to it so enable with caution.

## Guidance

The **Guidelines Page** is a page on your wiki site, in its primary locale, whose text is given to every assistant that connects. Use it for the site's own conventions: where new pages go, how they are named, which sections are reference and which are history, and the house style. Example: `meta/assistant-guidelines`.

> [!TIP]
> - It is an ordinary page, so people and assistants can improve it like any other.
> - Up to 6,000 characters are included. An assistant receives the page only if its token's owner can read it.
> - Leave it empty for none. Assistants then get only the generic guidance.

## Safety

- **New Pages Created by an Assistant**: Whether new pages are **Published** *(default)* or saved as a **Draft**. A draft is visible only to those who may edit it, until somebody publishes it.
- **Editor for New Pages**: The editor people get when they edit a page an assistant created, either **Markdown** *(default)* or **Visual**. The user can ask the assistant for the other one. If the editor is turned off on a site, the other one is used.
- **Maximum Result Size**: The most characters a single tool result can carry *(50,000 by default)*. A longer result is cut and tells the assistant how to get the rest.
- **Burst** and **Refill Rate**: How many calls a user can make at once *(60 by default)* and how fast that budget refills *(300 per minute by default)*. All the tokens of a user share the same budget. Anonymous access is counted per IP address. On a high-availability setup, each instance counts separately.

> [!NOTE]
> Creating or updating pages has an additional limit, as the server must render each of them: **60 pages per 5 minutes** for each user by default. Change it under the **Administration Area** :la:arrow-right: **Security** :la:arrow-right: **Rate Limiting**, with the **Limit Pages Written by AI Assistants** setting. Users with the `manage:system` permission are not limited.

## Display

- **Show the AI Badge**: Whether to show the **AI** badge in the page history and on the page. Which versions were written by an assistant is recorded either way.

## History

The **History** tab shows how MCP is being used:

- **OAuth Clients**: The clients that registered to sign in through OAuth. Deleting one disconnects every assistant connected through it. A client that nobody connects is removed automatically a day after it registered.
- **Contributions**: The pages written by assistants on every site in the last 7 days *(up to the 50 most recent)*, with the user they acted for and the reason given.

# Troubleshooting

| Symptom | Likely cause |
| --- | --- |
| The client can't connect; `/_mcp` answers 404 or HTML | MCP is disabled, or the URL is wrong. It must be the wiki's own address plus `/_mcp`, on the hostname of the site you want. |
| Every call is refused with 401, even with a valid token | The API is off, or personal access tokens are not allowed for the token's owner. See [**Prerequisites**](#prerequisites). |
| 401 Unauthorized | The token is missing, mistyped, expired or deleted, the account it belongs to is deactivated, or the wiki certificates were regenerated after it was created. |
| 403, mentioning `use:mcp` | The token's owner isn't in a group that holds `use:mcp`. |
| 403, mentioning the `mcp` scope | The token was created without the **AI Assistants (MCP)** scope. Scopes can't be changed, so create a new token. |
| 403, mentioning another origin | The request comes from a web page, and its origin isn't the address of the wiki or the hostname isn't configured on a site. A site that only uses the catch-all hostname `*` refuses every request coming from a browser. Clients that don't run in a browser are not affected. |
| 403 with a system API key | System keys aren't accepted. Use a personal access token. |
| The assistant can't see any write tools | The token's **AI Assistants (MCP)** scope is read-only, it lacks **Read & Write** on the area, the tool group is switched off, or the site is in read-only maintenance mode. |
| `create_page` / `update_page` say they are unavailable | The Puppeteer extension isn't installed. Use `suggest_edit`, or install the extension. |
| An edit is refused because the page is open | Someone has the page open in the editor. Try again later, or suggest the edit. |
| An edit or suggestion is refused because the page is locked | The page is locked against edits. Somebody with `manage:pages` on the page must unlock it first. |
| A new page is blank for a few seconds | It is waiting for the background renderer, and appears in search once it has been rendered. |
| 429 Too Many Requests | The rate limit was reached. The client retries after the `Retry-After` delay. An administrator can raise **Burst** and **Refill Rate**. |
| The assistant is told that too many pages were written at once | The limit on pages written by AI assistants was reached. Try again later, or have an administrator raise it. See [**Safety**](#safety). |
| The glossary, comment or data room tools are missing | The feature is turned off for the site, the tool group is switched off, the token lacks the scope, or comments use a third-party provider. |
| A page is found but its content is withheld | The page is password-protected. An assistant cannot enter a password. |
| A page the user can see in the browser isn't found | Check that the page is on the site the assistant is connected to, that the token belongs to the same user, and whether the page is excluded from search or in another locale. Search covers every locale unless the assistant asks for specific ones, but a page looked up by its path is assumed to be in the primary locale. |
