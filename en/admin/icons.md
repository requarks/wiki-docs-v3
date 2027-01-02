---
title: Icons
description: Choose which icon sets can be used across the wiki
published: true
date: '2027-01-02T01:35:59.937Z'
tags:
  - admin
editor: markdown
dateCreated: '2026-08-14T08:07:53.354Z'
---

# Overview

The **Icons** page of the **Administration Area** is where you choose which icon sets can be used on your wiki. Icons can be added to pages, navigation menus, content blocks, banners and more.

Wiki.js uses [Iconify](https://icon-sets.iconify.design), which offers thousands of free icons, grouped into icon sets.

Only users with the `manage:system` permission can change these settings. They apply to all sites and changes take effect immediately.

> [!NOTE]
> The icons of the Wiki.js interface itself are built-in. They are not affected by the icon sets you add, disable or delete.

# Icon Sets

The following icon sets are available by default:

| Icon Set | Prefix | Example |
| :-- | :-- | :-- |
| Line Awesome | `la` | :la:rocket: `la:rocket` |
| Material Design Icons | `mdi` | :mdi:rocket-launch: `mdi:rocket-launch` |
{.table-leading-col}

The name of an icon always starts with the prefix of its set. Click the **Reference** button next to a set to see all its icons and their names on the Iconify website.

## Add an Icon Set

::block-steps
1. Click the **Add Icon Set** button in the top-right corner of the page.
2. Look for the set by name, prefix or category. Click the <kbd>:mdi:print-preview:</kbd> button to see its icons on the Iconify website.
3. Click the <kbd>:la:plus-circle:</kbd> button next to the set to add it.
::

Its icons can now be used everywhere on the wiki. Adding a set doesn't download all its icons. They are downloaded one by one, as they are needed.

> [!TIP]
> - Only add the sets you need. Too many sets make it harder to find the right icon.
> - Each set has its own license, displayed below its name. Make sure it allows your intended use.

> [!NOTE]
> Some sets have fixed colors, e.g. flags and logos. Their icons always keep their original colors, regardless of the color you select.

## Disable an Icon Set

Turn off the **Enabled** toggle next to a set to stop new icons from being used. The set is no longer shown in the icon picker. Icons that are already stored continue to work, so your existing pages are not affected.

## Delete an Icon Set

Click the <kbd>:la:trash:</kbd> button next to a set to delete it, along with all the icons stored for it.

> [!WARNING]
> Icons from this set will no longer be displayed on your existing pages and menus. If the set may still be in use, disable it instead.

If you deleted a set by mistake, simply add it again. Its icons are downloaded again when they are needed.

# Use an Icon

There are 2 ways to use an icon:

- With the **icon picker**, by clicking the <kbd>:la:icons:</kbd> button next to an icon field, e.g. in the [page properties](/guide/page-properties#icon) or the [navigation menu](/guide/navigation#edit-menu-items). Enter at least 2 characters to search. Search in English, as this is the language used for the names of the icons.
- By entering its name in the [page content](/guide/markdown#icons), e.g. `:mdi:candy:` for :mdi:candy:

To use your own image instead, select the **Image** tab in the icon picker.

# Storage

The first time an icon is used or displayed in the search results of the icon picker, the server downloads it from Iconify and saves it to the database permanently. From then on, it's always served by your wiki.

> [!NOTE]
> The browser of your visitors never connects to Iconify. All requests are made by the server.

The **Storage** section shows how many icons your wiki has:

| Property | Description |
| :-- | :-- |
| Stored icons | Icons saved in the database, including the ones that were only displayed in search results. |
| Disk cache | Icons copied to the [data path](/setup/config#reference) of this instance, for faster access. |
| Memory cache | Icons kept in the memory of this instance, for even faster access. |
{.table-leading-col}

## Purge Cache

Click the **Purge Cache** button to empty the disk and memory caches. No icon is lost, as both are filled again from the database. You normally never need to do this.

If you run [multiple instances](/admin/instances), only the cache of the instance you're connected to is purged.

# Without Internet Access

The server must be able to connect to `api.iconify.design` to search for icons, add icon sets and use new icons. If it can't, icons that are already stored continue to work.

To get new icons without internet access, or to use your own private icons, run your own [Iconify server](/setup/custom-iconify-server).

> [!IMPORTANT]
> When the `offline` option is enabled in the [configuration file](/setup/config#reference), the wiki doesn't connect to any Iconify server, **including your own**. Leave it disabled to use your own server.

# Troubleshooting

If an icon is not displayed:

- Make sure its set is in the list. If the icon was never used before, the set must also be **enabled**.
- Make sure the name is correct, by searching for it in the icon picker.
- Make sure the server can connect to Iconify. If it can't, an error is displayed when searching in the icon picker.
- Wait a minute and reload the page. The number of new icons that can be downloaded per minute is limited, e.g. when opening a page with many different icon sets for the first time.

