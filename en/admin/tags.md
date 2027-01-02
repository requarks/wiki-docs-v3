---
title: Tags
description: Manage the tags used by the pages of your wiki site
published: true
date: '2027-01-02T02:01:03.783Z'
tags:
  - admin
editor: markdown
dateCreated: '2027-01-02T01:52:30.391Z'
---

# Overview

The **Tags** page of the **Administration Area** lists all the tags used by the pages of a site. From there, you can rename, merge, clean up or delete a tag on all pages at once.

Only the tags of the site currently selected in the left sidebar are listed. See [Site Management](/admin/sites) if you have multiple sites.

> [!NOTE]
> Tags are not created from this page. A tag exists as soon as it's [added to a page](/guide/page-properties#tags), and disappears from the list once no page uses it.

# Find a Tag

The list shows each tag with the number of pages using it. Click the **Tag** or **Pages** column header to sort the list.

- Use the search field to find a tag by name.
- Select **Not Normalized** to only list the tags that can be [normalized](#normalize-a-tag).

Uppercase and lowercase letters make different tags: `API` and `api` are listed separately.

A tag with an **:la:shield-alt: Access Rule** label is used by a group [page rule](/admin/permissions#page-rules) to decide who can access pages. See [Access Rule Tags](#access-rule-tags) below.

# Manage Tags

Click the <kbd>:la:ellipsis-v:</kbd> button next to a tag to open its menu:

| Action | Description |
| :-- | :-- |
| View Pages | List the pages using the tag, in a new browser tab. |
| Rename Tag | [Change the name](#rename-a-tag) of the tag, or merge it with another tag. |
| Normalize to "..." | [Clean up the name](#normalize-a-tag) of the tag. Only shown if the tag isn't normalized already. |
| Delete Tag | [Remove the tag](#delete-a-tag) from all pages. |
{.table-leading-col}

## Rename a Tag

::block-steps
1. Click on the tag in the list, or select **Rename Tag** from its menu.
2. Enter the **New Name**. It can contain letters, numbers, spaces, hyphens, underscores and dots.
3. Click **Rename Tag**.
::

To merge 2 tags, rename one of them to the name of the other. Pages that have both tags keep a single one.

> [!WARNING]
> Merging cannot be undone by renaming the tag back, as all pages now have the same tag. A warning is displayed if the new name is already used by another tag.

## Normalize a Tag

Normalizing makes a tag lowercase and replaces spaces and other characters with hyphens:

| Tag | Normalized |
| :-- | :-- |
| `Getting Started` | `getting-started` |
| `getting_started` | `getting-started` |
| `Node.js` | `node-js` |
| `JavaScript` | `javascript` |
{.table-leading-col}

If the normalized tag already exists, the 2 tags are merged. A tag without any letter or number, e.g. `!!!`, is removed from its pages.

> [!TIP]
> To normalize all tags at once, use the [Check and Fix Content](/admin/utilities#check-and-fix-content) utility instead.

## Delete a Tag

Deleting a tag removes it from all pages. The pages themselves are not deleted.

# How Changes Are Applied

Each page using the tag is saved as if you had edited it yourself:

- A new version is added to the page [history](/guide/history), under your name. The previous version is kept.
- The page is updated on your [storage](/admin/storage) targets. With Git, all pages are part of a single commit.
- Users watching the page are notified.

Pages are updated a few at a time. Keep the dialog open until it finishes. If you click **Stop**, the remaining pages keep the tag. Make the same change again to finish.

> [!NOTE]
> Pages [locked](/guide/page-properties#lock) against edits are skipped and keep the tag. The number of skipped pages is displayed at the end.

# Where Tags Are Also Used

Tags can also be used outside of pages. These are **not** updated when you rename, normalize or delete a tag:

| Used By | Warning Displayed |
| :-- | :-- |
| Group [page rules](/admin/permissions#page-rules) | :white_check_mark: |
| [Approval](/admin/approvals) rules | :white_check_mark: |
| [Banners](/admin/banners) that are enabled | :white_check_mark: |
| Feedback board categories | :white_check_mark: |
| [Lifecycle rules](/guide/page-properties#lifecycle-rules) that apply the tag | :x: |
| Content blocks that list pages by tag | :x: |
{.table-leading-col}

Before you confirm, the dialog lists the rules, banners and boards that use the tag. Update them after the change, otherwise they no longer match these pages.

When renaming, it also lists the ones already using the new name, as they will now apply to these pages too.

> [!NOTE]
> Page rules are only listed if you have permission to edit groups.

# Access Rule Tags

Changing a tag used by a group page rule can change who has access to its pages. For example, if a rule denies access to pages with the `confidential` tag, deleting that tag could make these pages visible to everyone.

For this reason, you also need the `write:groups` or `manage:groups` permission to:

- Rename or delete a tag used by a page rule.
- Rename another tag to a name used by a page rule.

Changing only uppercase and lowercase letters, e.g. `Confidential` to `confidential`, doesn't affect page rules. The **Normalize** action remains available in this case.

# Permissions

Only users with the `manage:sites` or `manage:system` permission can manage tags from this page. See [Permissions](/admin/permissions).

Other users can change the tags of a single page if a page rule gives them the `write:tags` permission on it.

