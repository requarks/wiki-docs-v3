---
title: Tags
description: Organize your pages using tags
published: true
date: '2027-01-02T02:05:49.272Z'
tags:
  - user-guide
editor: markdown
dateCreated: '2026-10-11T06:31:16.375Z'
---

# Overview

Tags are keywords you add to pages to group them by topic, regardless of where they are located. For example, all pages about networking can have the `network` tag, even if they are in different folders. A page can have several tags.

The tags of a page are shown in the [page sidebar](/guide/basics#page-sidebar). Click on a tag to see all pages that have it.

# Edit the Tags of a Page

::block-steps
1. Move your cursor over the **Tags** section in the page sidebar and click the :la:pen: **Edit** button.
2. Type the name of a tag, then select it from the list or press <kbd>Enter</kbd> to create a new one. To remove a tag, click the **x** button on it.
3. Click the **Save Changes** button in the page header.
::

If the page has no tags yet, the **Tags** section isn't shown in the sidebar. Use the [Page Properties](/guide/page-properties#tags) dialog instead. It's also where you can add tags while editing or creating a page.

- A tag can contain letters, numbers, spaces, hyphens, underscores and dots.
- To add several tags at once, separate them with commas, e.g. `network, linux, dns`.

> [!NOTE]
> You must have both the `write:pages` and `write:tags` permissions on the page to edit its tags.

> [!TIP]
> - Use existing tags when possible. Uppercase and lowercase letters make different tags: `Network` and `network` are 2 separate tags.
> - Use lowercase words separated by hyphens, e.g. `getting-started`. They are easier to type when searching.

# Browse by Tags

To see all tags used on the site, click *:mdi:museum-outline:*{.text-positive} in the site header, then select **Tags**.

Select one or more tags on the left to list the matching pages:

| Option | Description |
| :-- | :-- |
| **AND** | List pages that have all the selected tags. This is the default. |
| **OR** | List pages that have at least one of the selected tags. |
| :mdi:sort-alphabetical-descending-variant: | Sort the tags alphabetically. This is the default. |
| :mdi:sort-numeric-descending-variant: | Sort the tags by popularity, with the most used first. |
| :mdi:clear-circle-multiple-outline: | Clear the selection. |
{.table-leading-col}

Above the list of pages, you can search within the results, change the order and, if the site has multiple languages, select a single language.

> [!TIP]
> The selected tags are part of the page address. Copy it from your browser to share the list with someone else.

> [!NOTE]
> Only pages you have access to are listed. Pages [excluded from search results](/guide/page-properties#include-in-search-results) are not listed either.

# Search by Tag

Type `#` followed by a tag in the [search](/guide/search) bar to only get pages that have this tag. You can combine it with other words and tags:

| Search | Results |
| :-- | :-- |
| `#network` | Pages with the `network` tag. |
| `#network #linux` | Pages with both the `network` and `linux` tags. |
| `firewall #network` | Pages with the `network` tag that contain the word *firewall*. |
| `#"getting started"` | Pages with the `getting started` tag. Quotes are required if the tag contains spaces. |
{.table-leading-col}

The most popular tags are suggested when you click in the search bar. Click on one to add it to your search.

On the search results page, you can also select tags from the **Filters** panel on the left.

> [!IMPORTANT]
> Type the tag exactly as it's written on the page, including uppercase and lowercase letters.

# What Tags Are Used For

In addition to finding pages, tags can be used to:

- **List pages**: The [Index](/guide/blocks/index) content block can list the pages that have certain tags.
- **Display a banner**: An administrator can set up [banners](/admin/banners) that are displayed at the top of all pages with a certain tag, e.g. `deprecated`.
- **Control access**: An administrator can use tags in [page rules](/admin/permissions#page-rules) to decide who can access a page.
- **Accept edit suggestions**: An administrator can use tags in [approval](/admin/approvals) rules to choose which pages accept [suggestions](/guide/suggest-edits) from readers, and who reviews them.

> [!WARNING]
> Adding or removing a tag can therefore change who can see or edit a page. If you're not sure what a tag is used for, ask your administrator.

# Rename or Delete a Tag

To rename, merge or delete a tag on all pages at once, an administrator can use the [Tags](/admin/tags) page of the **Administration Area**.

A tag that is no longer used by any page disappears automatically.

