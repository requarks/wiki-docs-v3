---
title: Search
description: Search across all pages and filter results
published: true
date: '2027-01-02T02:08:02.218Z'
tags:
  - user-guide
editor: markdown
dateCreated: '2026-08-27T06:17:53.011Z'
---

# Overview

The search bar in the site header finds pages by their title, description and contents. Click on it, or press <kbd>Ctrl/Cmd</kbd> + <kbd>K</kbd> from any page, and start typing.

- **Go directly to a page**: As you type, pages with a matching title or path are suggested. Click on one to open it, or select it with the arrow keys and press <kbd>Enter</kbd>. Only pages in your current language are suggested.
- **Search all contents**: Press <kbd>Enter</kbd> without selecting a suggestion to open the search results.

> [!NOTE]
> The search bar isn't displayed if an administrator turned off the search feature.

# Search Operators

By default, a page must contain **all** the words you type, in any order. Uppercase and lowercase letters are treated the same. Use the following operators to be more precise:

| Search | Results |
| :-- | :-- |
| `firewall rules` | Pages that contain both words. |
| `"firewall rules"` | Pages that contain this exact phrase. |
| `firewall -cisco` | Pages that contain *firewall* but not *cisco*. |
| `fire*` | Pages that contain a word starting with *fire*. |
| `firewall,router` | Pages that contain either word. You can also type `firewall or router`. |
| `#network` | Pages with the `network` [tag](/guide/tags). |
| `#"getting started"` | Pages with a tag that contains spaces. |
{.table-leading-col}

Operators can be combined. For example, `firewall,router -cisco #network` finds pages with the `network` tag that contain *firewall* or *router*, but not *cisco*.

> [!NOTE]
> - Depending on the language of the page, other forms of a word are also found. For example, `install` also finds *installed* and *installing*.
> - Unlike words, tags must be typed exactly as they are written on the page, including uppercase and lowercase letters.

# Search Results

Each result shows the title, description, path, last modification date and tags of the page, as well as an excerpt with the matching words.

Only the first 100 results are displayed. Use a more precise search or the filters below if you can't find your page.

## Sort By

By default, the most relevant pages are listed first. A word found in the title of a page counts more than one found in its description or contents.

Select **Title** or **Last Updated** on the left to change the order. Click on the same option again to reverse it.

## Filters

Use the filters on the left to narrow down the results:

| Filter | Description |
| :-- | :-- |
| Path starting with... | Only pages under this path, e.g. `guides/network`. |
| Tags | Only pages that have all the selected [tags](/guide/tags). |
| Locale | Only pages in the selected languages. Your current language is selected by default. Only shown if the site has multiple languages. |
| Editor | Only pages that use this [editor](/guide/editors). |
| Publish State | Only pages that are published, unpublished or scheduled. |
{.table-leading-col}

> [!TIP]
> To find a page in another language, unselect your current language from the **Locale** filter. All languages are searched if none is selected.

# Why Is a Page Missing?

A page isn't listed in the search results if:

- You don't have access to it.
- It isn't published, unless you're allowed to edit it.
- The [Include in Search Results](/guide/page-properties#include-in-search-results) option is turned off for this page.
- It's in a language that isn't selected in the **Locale** filter.

> [!NOTE]
> [Password-protected](/guide/page-properties#require-password) pages can only be found by their title, description and tags. Their contents are never searched or shown in the results.

