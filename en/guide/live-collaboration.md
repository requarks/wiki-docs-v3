---
title: Live Collaboration
description: Write pages with other users in real-time
published: true
date: '2027-01-02T02:25:52.162Z'
tags:
  - user-guide
  - editing
editor: markdown
dateCreated: '2026-08-14T02:15:46.497Z'
---

# Overview

Several users can edit the same page at the same time. You see the changes of the other users as they type, along with their cursor, and they see yours.

There is nothing to start or to turn on in the editor. As soon as two users edit the same page, they are connected to each other.

# Requirements

- The **Allow Collaborative Editing** option must be enabled by an administrator, in **Administration Area** :la:arrow-right: [**General**](/admin/general#features). It is enabled by default.
- You must be logged in and have the permission to edit the page.
- The page must already exist. A new page can be edited with others once it has been saved for the first time.
- If the wiki is behind a reverse proxy, it must [allow WebSockets](/setup/requirements#reverse-proxy).

# Edit a Page Together

::block-steps
1. Create and save a page, or open an existing page.

2. Share the URL of the page with the other users.

3. Each user clicks the **Edit** button.

4. Start editing. The avatars of the connected users appear in the page header.

5. When you're done, one of the users clicks **Save Changes**.
::

> [!IMPORTANT]
> Changes are shared live, but they are **not saved automatically**. At least one user must click **Save Changes** before everyone leaves the editor.

# See Who Is Editing

The avatars of everyone editing the page are shown in the page header. Nothing is shown while you're the only one.

- **Names**: Move your mouse over an avatar to see the name of the user.
- **Typing**: An avatar pulses while that user is making changes.
- **More users**: Up to 5 avatars are shown. Click the **+** number next to them to list everyone.

Each user has their own color, which is also used for their cursor and the text they select. In the text editors, move your mouse over a cursor to see who it belongs to.

# What Is Shared

| Part of the page | Shared live |
|---|---|
| Content | :white_check_mark: |
| Title, description and icon | :white_check_mark: |
| Everything else in the [page properties](/guide/page-properties), such as the tags | :x: |
{.table-leading-col}

> [!TIP]
> Agree on a single user to change the page properties. If two users change them at the same time, the last one to save replaces the changes of the other.

# Save Changes

Anyone editing the page can save it. This saves the changes of **all** users, not just their own:

- The other users see a message with the name of the user who saved. They can continue editing.
- A single version is added to the [page history](/guide/history), under the name of the user who saved.

# Leave the Editor

You can leave at any time. Your unsaved changes remain in the page as long as another user is still editing it, and are saved when they save.

If everyone leaves without saving, the page stays as it was last saved. However, your browser keeps a copy of the unsaved changes. The next time you edit this page from the same browser, you're asked if you want to restore them.

> [!WARNING]
> Restoring replaces the **whole page** with your copy. If other users are editing the page at that moment, or if it was saved since, their changes are replaced. A warning is displayed when this is the case.

# Lose the Connection

If your connection drops, you can continue editing. Your changes are sent to the other users, and you receive theirs, once the connection is back.

> [!CAUTION]
> Avoid saving while you're disconnected from the other users. Your version of the page would be saved without their latest changes.

# Supported Editors

| Editor | Edit together | How changes are saved |
|---|---|---|
| [Markdown](/guide/editors/markdown) | :white_check_mark: | **Save Changes** button |
| [AsciiDoc](/guide/editors/asciidoc) | :white_check_mark: | **Save Changes** button |
| [Visual](/guide/editors/visual) | :white_check_mark: | **Save Changes** button |
| [Drawing](/guide/editors/excalidraw) | :white_check_mark: | **Save Changes** button |
| [Live Notes](/guide/editors/live-notes) | :white_check_mark: | Automatically |
| [Data Room](/guide/editors/data-room) | :white_check_mark: | Automatically |
| [Bases](/guide/editors/bases) | :white_check_mark: | Automatically, after each change |
{.table-leading-col}

In a drawing, two users can work on different shapes at the same time. If they change the same shape, the last change is kept.

> [!NOTE]
> [Edit suggestions](/guide/suggest-edits) are not shared live. Only you can see your suggestion until you submit it.

# Troubleshooting

## I can't see the other users

Check that:

- Everyone is in the **editor**, not only viewing the page.
- Everyone is editing the page directly, not suggesting an edit.
- The **Allow Collaborative Editing** option is enabled.
- The site is not in [maintenance mode](/admin/general#maintenance-mode).
- The reverse proxy [allows WebSockets](/setup/requirements#reverse-proxy). This is the most likely cause if it doesn't work for anyone.

> [!WARNING]
> Users who are not connected to each other work on separate copies of the page. The last one to save replaces the changes of the others. The replaced version can still be found in the [page history](/guide/history).

## The page is too large to be edited together

This message only appears on extremely large pages. You can continue editing and save, but the other users no longer see your changes, and saving replaces theirs. Agree on a single user to finish the changes, or split the page into smaller ones.

## You are no longer allowed to edit this page collaboratively

You are disconnected from the other users, because of one of the following:

- You no longer have the permission to edit the page.
- Collaborative editing was disabled.
- The site is now in maintenance mode.
- The page was deleted.

Contact your administrator if you think this is a mistake.

