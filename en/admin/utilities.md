---
title: Utilities
description: Maintenance and miscellaneous tools
published: true
date: '2027-01-01T20:50:26.054Z'
tags: []
editor: markdown
dateCreated: '2026-08-14T06:23:44.054Z'
---

# Overview

Utilities are miscellaneous maintenance tasks an administrator can run.

# Authentication Utilities

## Delete Unbound Users

Delete every user who has not authored any page, asset, pending edit or comment.

The following accounts are always kept:

- Your own account
- System users
- Members of a group with the `manage:system` permission
- Users who are the only manager of a data room

> [!CAUTION]
> A deleted account cannot be recovered! Its owner will have to register or be invited again.

## Disconnect WebSocket Sessions

Force all active websocket connections to be closed, on every instance.

> [!CAUTION]
> This will disrupt live collaboration services and the admin terminal feature.

## Import Users

Create several accounts at once. Paste CSV, cells copied from a spreadsheet, a JSON list or email addresses one per line, or select a file.

```csv title="CSV"
email,name,groups
jane@example.com,Jane Doe,Editors
john@example.com,John Smith,Editors;Reviewers
```

Click **Check** to see what will happen to each row. Nothing is created until you click **Import**.

### Columns

Only the email address is required. Columns are recognized by their name when possible, and can be changed before importing.

| Column | Description |
| :-- | :-- |
| **Email** | The email address of the user. |
| **Name** | The full name of the user. **First Name** and **Last Name** can be used instead. |
| **Password** | At least 8 characters. |
| **Groups** | The names of the groups to add the user to, separated by semicolons. The groups must already exist. |
| **Job Title**, **Location**, **Pronouns** | Shown on the user profile. |
| **Language** | A language code, e.g. `en`. |
| **Timezone** | A time zone name, e.g. `Europe/Paris`. |
{.table-leading-col}

### Options

| Option | Description |
| :-- | :-- |
| **Groups** | Every user is added to these groups, as well as the ones named in their row. |
| **Users without a password** | **Email a link to choose one**: Each user receives a link, valid for 7 days, to choose their own password.<br>**Generate a password**: The passwords can be downloaded once the import is complete. They are not emailed to users.<br>**No password**: Users sign in through another authentication provider, using the same email address. |
| **Must Change Password** | Users with an imported or generated password must choose a new one when they first sign in. |
| **Require 2FA** | Users must set up 2FA when they first sign in with a password. |
| **Send Welcome Email** | Tell users that their account exists. The password is not included. |
| **Site for the emails** | The emails carry this site's name and link to it. |
| **Existing accounts** | Skip users whose email address already has an account, or add them to the groups. Nothing else about the account is changed. |
{.table-leading-col}

> [!IMPORTANT]
> Generated passwords are not stored anywhere. Click **Download Results** before closing the screen, as they cannot be shown again.

> [!TIP]
> The same list can safely be imported again, e.g. after an import was stopped. Accounts that already exist are never created twice.

## Invalidate API Keys Certificates

Regenerate the passphrase and the keypair API keys are signed with. **Every key already issued stops working and must be reissued.**

> [!NOTE]
> User sessions are not affected.

## Invalidate User Sessions Secret

Rotate the secret used to sign session cookies and end every open session. **Everyone is logged out.**

> [!NOTE]
> API keys are not affected.

## Purge Revoked API Keys

Permanently delete the API keys that have been revoked. Invalidated keys are kept.

# Data Regeneration Utilities

## Rebuild Page Links

Work out again what every page links to, from the content already stored, and mark the links that point to pages that do not exist. Runs in the background.

## Rebuild Page Ratings

Recalculate the rating totals shown on every page from the ratings actually recorded, in case they have fallen out of step.

## Rebuild Search Index

Index every page on every site again for search. Runs in the background.

The index normally keeps itself up to date. Use this after changing the dictionaries of the [Search Engine](/admin/search), or when search does not find a page it should.

## Regenerate Asset Thumbnails

Make the thumbnail of every image and PDF on every site again, for those that show none in the file manager. Runs in the background.

The files themselves are not changed, and a file that cannot be read keeps the thumbnail it has. This can take a while on a wiki with many images and PDFs.

> [!IMPORTANT]
> The **Sharp** [extension](/admin/extensions) must be installed.

## Rerender All Pages

Render every page on every site again from its source, in this browser. For pages that show a blank or out-of-date render, or after the markdown settings changed.

# Maintenance Utilities

## Check and Fix Content

Bring pages imported from Wiki.js 2.x or another wiki up to date with the syntax of Wiki.js 3.x. Choose a site and what to fix:

| Fix | Description |
| :-- | :-- |
| **Normalize tags** | Tags are made lowercase, with spaces and other characters replaced by hyphens, e.g. `Getting Started` becomes `getting-started`. |
| **Draw.io diagrams** | Diagram code blocks become Draw.io blocks. |
| **KaTeX math** | Formulas between `$$` become KaTeX blocks, and formulas between single `$` signs become inline math. |
| **Kroki diagrams** | Kroki code blocks become Kroki blocks. Diagram types not supported by 3.x are left alone. |
| **Mermaid diagrams** | Mermaid code blocks become Diagram blocks. |
| **PlantUML diagrams** | PlantUML code blocks become PlantUML blocks. |
| **Admonitions** | Blockquotes with the `is-info`, `is-success`, `is-warning` or `is-danger` class become alerts. |
| **Tabsets** | Headings with the `tabset` class become Tabs blocks. |
{.table-leading-col}

Except for tags, the fixes only apply to pages using the Markdown or Visual editor. Every page that changes is saved as a new version under your name. Pages locked against edits are skipped.

Pages are fixed one at a time in this browser. Keep the screen open until it finishes.

> [!WARNING]
> Page rules that match a tag are not changed when tags are normalized. Update them to the new tag, or they will no longer apply. The rules affected are listed in the progress log.

## Delete Empty Folders

Delete every folder with no page or asset anywhere below it, on every site. A folder left holding only empty folders is deleted as well.

## Flush Cache

Files, icons and site settings are cached for better performance. Flushing forces everything to be fetched from the database again, on every instance.

## Purge History

Delete history *(content versioning)* older than the selected timeframe. **This applies to all sites.**

> [!CAUTION]
> - Pages keep the content they have now, but a discarded version cannot be brought back!
> - Any deleted page older than the selected timeframe cannot be recovered!

## Review Data Rooms

List the [data rooms](/guide/editors/data-room) of every site, with who can enter each one, its size, when it was last active and when it will be deleted. Delete the ones that are no longer needed.

The list can be limited to a single site, or to the rooms that never expire.

> [!NOTE]
> The content of a room is never shown to administrators.

> [!CAUTION]
> Deleting a data room deletes everything in it. It cannot be recovered!

## Review Live Notes for Spam

List the [live notes](/guide/editors/live-notes) of a site, newest first, and mark the ones that are spam. Then choose what to do with the marked notes:

- **Delete Notes**: Delete the notes, along with their history and images.
- **Delete Notes + Ban Users**: Also deactivate the accounts that created them and sign them out everywhere.

A report of what was deleted and who was banned is shown at the end.

> [!NOTE]
> System accounts, your own account and members of a group with an elevated admin permission are never banned.

> [!CAUTION]
> Deleted notes cannot be recovered!

## Scan for Page Problems

Check every page on every site for empty or unreadable content, broken redirections, file tree entries out of step and more. Nothing is changed.

# Migration / Backup Utilities

## Import from Wiki.js 2.x

Migrate content from a Wiki.js 2.x backup. Refer to the [Upgrade from 2.x](/setup/upgrade#upgrade-from-2x) guide for instructions.

### Inputs

| Section | Parameter | Description |
| :-- | :-- | :-- |
| Destination | **Site to import into** | Everything in the archive is written to this site. |
| What to import || Assets, Pages, Comments, History, Groups, Users, Navigation and Settings |
| Options | **Overwrite on conflict** | What to do when the destination already has something at the same path, name or ID. *This is a destructive action. Existing content cannot be recovered!*{.text-negative} |
| ^^ | **Visual Editor Conversion** | 3.x uses markdown for the visual editor and requires a conversion from HTML to markdown to be editable. Should affected pages be converted to markdown to keep using the visual editor or stay as HTML but only editable as code? |
| Archive || Select the `.wkbackup` file to import. |
{.table-leading-col}

> [!TIP]
> The import is idempotent and can safely be performed multiple times. Existing items will be skipped unless the **Overwrite on conflict** option is checked.

## Import from Confluence

Migrate spaces, pages and comments from a Confluence backup (Cloud or Server / Data Center).

> [!WARNING]
> Confluence and Wiki.js work in very different ways, so not everything can be imported, and imported pages may look different from the originals. The import log lists what could not be carried over.

### Inputs

| Section | Parameter | Description |
| :-- | :-- | :-- |
| Source and Destination | **Site to import into** | Every space selected is written to this site. |
| ^^ | **Select backup...** | A .zip backup of a Confluence site, from Cloud (CSV) or Server / Data Center (XML). |
| Spaces || Each space selected is imported under its own path, with its home page at that path. Leave a path empty to import that space at the root of the site. |
| What to import || Pages, History, Comments and Attachments |
| Authors || Choose which account on this wiki becomes the author of each person's pages and comments. |
| Options | **Overwrite on conflict** | What to do when the destination already has something at the same path, name or ID. *This is a destructive action. Existing content cannot be recovered!*{.text-negative} |
| ^^ | **Page Format** | Confluence pages are HTML. Converted to markdown, they open in the visual editor; kept as HTML, they render the same but are only editable as code. |
{.table-leading-col}

> [!TIP]
> The import is idempotent and can safely be performed multiple times. Existing items will be skipped unless the **Overwrite on conflict** option is checked.

## Import from DokuWiki

Migrate pages, history and media from a DokuWiki data directory.

> [!WARNING]
> DokuWiki and Wiki.js work in different ways, so not everything can be imported, and imported pages may look different from the originals. The import log lists what could not be carried over.

### Inputs

| Section | Parameter | Description |
| :-- | :-- | :-- |
| Source and Destination | **Site to import into** | Everything selected is written to this site. |
| ^^ | **Select zip / folder...** | The data directory of a DokuWiki install (or of the whole install), as a folder or a .zip of it. Include the conf folder to bring user names and email addresses along. |
| Namespaces | **Namespaces**| The namespaces selected are imported as folders, each with its start page at the folder's own path. DokuWiki's sample namespaces start unselected. |
| ^^ | **Import Under** | The path the wiki is imported under. Leave it empty to import at the root of the site, where the start page becomes the home page. |
| What to import || Pages, History, Media Files|
| Authors || Choose which account on this wiki becomes the author of each DokuWiki user's pages and files. Users with the same email address as an account are already matched. For anyone you leave as is, you will be the author. |
| Options | **Overwrite on conflict** | What to do when the destination already has something at the same path, name or ID. *This is a destructive action. Existing content cannot be recovered!*{.text-negative} |
| ^^ | **Page Format** | DokuWiki pages are converted from DokuWiki syntax. As markdown, they can be edited in either editor; kept as HTML, they look the same but are only editable as code. |
| ^^ | **Editor** | The editor the imported pages open in, either the Visual Editor or the Markdown editor. |
{.table-leading-col}

> [!TIP]
> The import is idempotent and can safely be performed multiple times. Existing items will be skipped unless the **Overwrite on conflict** option is checked.

## Import from HedgeDoc

Bring the notes and accounts of a HedgeDoc instance in as live notes.

### Inputs

| Section | Parameter | Description |
| :-- | :-- | :-- |
| Source | **PostgreSQL Connection String** | The HedgeDoc database, as the wiki server reaches it. Only read from, and used for this import only: it is not stored anywhere. |
| ^^ | Upload URLs | Where HedgeDoc served uploaded images from, one per line, e.g. `https://notes.example.org/uploads/`. Images under these are copied into the notes that show them; any other image is left where it is. An upload server on a private address has to be allowed under **Security** :la:arrow-right: **Outbound Requests**. |
| Destination | **Site to import into** | Every note is imported as a live note of this site. Accounts are shared by every site. |
| Options | **Overwrite on conflict** | What to do when the site already has a live note under the same key. Off, the note is skipped. Existing accounts are never changed. *This is a destructive action. Existing notes cannot be recovered!*{.text-negative} |
{.table-leading-col}

## Import from MediaWiki

Migrate pages, history and files from a MediaWiki XML dump.

> [!WARNING]
> MediaWiki and Wiki.js work in different ways, so not everything can be imported, and imported pages may look different from the originals. Templates in particular are not imported. The import log lists what could not be carried over.

### Inputs

| Section | Parameter | Description |
| :-- | :-- | :-- |
| Source and Destination | **Site to import into** | Everything selected is written to this site. |
| ^^ | **Select file / folder...** | An XML dump made with `Special:Export` or `dumpBackup.php` (`.xml` or `.xml.gz`). Use `dumpBackup.php --full` to bring the history along. To import files too, select a .zip or a folder holding the dump and the wiki's images folder, or make the dump with `--uploads --include-files`. |
| Namespaces | **Namespaces** | The main namespace is imported at the path below, and every other namespace selected as a folder. Subpages become folders under their parent page. Talk pages, user pages and templates are not imported. |
| ^^ | **Import Under** | The path the wiki is imported under. Leave it empty to import at the root of the site, where the main page becomes the home page. |
| What to import || Pages, History and Files |
| Authors || Choose which account on this wiki becomes the author of each MediaWiki user's pages, revisions and files. A dump has no email addresses, so nobody can be matched automatically. For anyone you leave as is, you will be the author. |
| Options | **Overwrite on conflict** | What to do when the destination already has a page or a file at the same path. *This is a destructive action. Existing content cannot be recovered!*{.text-negative} |
| ^^ | **Import redirects** | Create a redirection page for each MediaWiki redirect, so that links and bookmarks to the old title keep working. Links within imported pages go straight to the target either way. |
| ^^ | **Page Format** | MediaWiki pages are converted from wikitext. As markdown, they can be edited in either editor; kept as HTML, they look the same but are only editable as code. |
| ^^ | **Editor** | The editor the imported pages open in, either the Visual Editor or the Markdown editor. |
{.table-leading-col}

> [!TIP]
> The import is idempotent and can safely be performed multiple times. Existing items will be skipped unless the **Overwrite on conflict** option is checked.

## Import from XWiki

Migrate pages, history, attachments and comments from an XWiki XAR export.

> [!WARNING]
> XWiki and Wiki.js work in different ways, so not everything can be imported, and imported pages may look different from the originals. The import log lists what could not be carried over.

### Inputs

| Section | Parameter | Description |
| :-- | :-- | :-- |
| Source and Destination | **Site to import into** | Everything selected is written to this site. |
| ^^ | **Select XAR...** | A XAR exported from XWiki. Export it with history to bring earlier versions along, and with the users' profile pages to bring their names and email addresses. |
| Spaces | **Spaces** | The spaces selected are imported as folders, each with its home page (WebHome) at the folder's own path. XWiki's own spaces start unselected. |
| ^^ | **Include hidden pages** | XWiki hides the pages that make up its own applications, skins and settings. Leave this off unless pages of your own content were hidden. |
| ^^ | **Import Under** | The path the wiki is imported under. Leave it empty to import at the root of the site, where XWiki's home page (Main.WebHome) becomes the home page. |
| What to import || Pages, History, Attachments and Comments |
| Authors || Choose which account on your wiki becomes the author of each XWiki user's pages, attachments and comments. |
| Options | **Overwrite on conflict** | What to do when the destination already has something at the same path, name or ID. *This is a destructive action. Existing content cannot be recovered!*{.text-negative} |
| ^^ | **Page Format** | XWiki pages are converted from XWiki syntax. As markdown, they open in the visual editor; kept as HTML, they render the same but are only editable as code. Pages written in markdown in XWiki are kept as they are. |
{.table-leading-col}

> [!TIP]
> The import is idempotent and can safely be performed multiple times. Existing items will be skipped unless the **Overwrite on conflict** option is checked.

# Testing Utilities

## Generate Sample Content

Fill this site with pages covering every kind of formatting and every block, in a folder tree several levels deep, a page with a busy discussion on it, plus a blog at /my-blog with 25 posts under it, and a home page linking to all of it if the site has none. Mostly for development / debugging purposes.

## Purge Sample Content

Delete every page on this site tagged "test", which is what Generate Sample Content tags the pages it writes.
