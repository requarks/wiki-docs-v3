---
title: Navigation
description: Manage the navigation menus of your wiki site
published: true
date: '2027-01-02T01:57:42.020Z'
tags:
  - admin
editor: markdown
dateCreated: '2027-01-02T01:50:29.016Z'
---

# Overview

The **Navigation** page of the **Administration Area** lets you manage all the sidebar navigation menus of your site in a single place, choose how they are displayed and update them automatically when pages are created, moved or deleted.

These settings only apply to the site currently selected in the left sidebar. See [Site Management](/admin/sites) if you have multiple sites.

> [!TIP]
> Menus can also be edited directly from any page of your wiki. Refer to the [Navigation](/guide/navigation) user guide to learn how menus work and about each type of menu item.

# Menus

The **Menus** tab lists every navigation menu of the site:

- Each locale has a **root menu**, shown as `/`. It's created along with the first page of the locale and is used by all pages that don't have another menu.
- Other menus belong to a page or folder, shown by its path. They are created when the navigation of a page or folder is set to [override](/guide/navigation#descendants) the one of its parent, or by the [Create Menu on Folder Creation](#automations) automation.

For each menu, you can see its locale, its number of items and how many pages use it. A menu shown as **No page** belonged to a page or folder that no longer exists.

Use the search field at the top to find a menu by its path.

## Edit a Menu

Click the **Edit** button next to a menu to change its items. See [Edit Menu Items](/guide/navigation#edit-menu-items). Changes apply to all pages that use the menu.

## Delete a Menu

Click the <kbd>:la:trash:</kbd> button next to a menu to delete it. Pages that were using it now use the menu of their nearest parent. Menu items that open the deleted menu are no longer shown to users, but you should remove them.

The root menu of a locale can't be deleted. To hide it, go to the homepage and set its navigation to [**Hide**](/guide/navigation#root).

> [!CAUTION]
> A deleted menu can't be restored.

# Configuration

The **Configuration** tab contains the display options and the automations. Click **Apply** to save your changes.

## General

| Option | Description | Default |
| :-- | :-- | :-- |
| Show In This Folder Section | On a page that has a folder at the same path, show an **In this folder** section at the top of the sidebar. It lists the pages in that folder that the user can read. Not shown on blogs and feedback boards. | :white_check_mark: |
| Show Go to Parent Link | Show a **Go up** link at the top of every menu except the root menu. It leads to the page or folder above the one the menu belongs to. | :white_check_mark: |
| Truncate Menu Items to Fit on Single Line | Cut long labels so that each menu item fits on a single line. When off, long labels continue on the next line. | :x: |
{.table-leading-col}

## Automations

Automations keep your menus up to date when the content of your site changes.

> [!IMPORTANT]
> All automations are **on** for new sites. They are **off** for sites created before this feature was added, until you turn them on.

| Automation | What it does |
| :-- | :-- |
| Add New Pages to Direct Parent Menu | When a page is created, add a link to it in the [direct parent menu](#direct-parent-menu). |
| Remove Pages from Direct Parent Menu on Delete | When a page or folder is deleted, remove it from the direct parent menu. |
| Migrate Link from Direct Parent Menu on Page Move | When a page or folder is moved, move its link to the direct parent menu of its new location. If there isn't one, the link is removed. If a moved page had no link, a new one is added. Links in other menus are updated to the new location. |
| Update Link Labels on Page/Folder Title Change | When the title of a page or folder changes, update the links to it in all menus. The same applies to the icon of a page. Labels and icons that you customized are not changed. |
| Create Menu on Folder Creation | When a folder is created, give it its own empty menu. If **Add New Pages to Direct Parent Menu** is also on, an item that opens this new menu is added to the direct parent menu. |
| Delete Menu When Orphaned | Every hour, delete the menus that are not used by any page or folder and not opened by any menu item. Root menus are never deleted. |
| Trigger Automations on Storage Operations | Also run these automations for content that is imported or synchronized from a [storage target](/admin/storage). When off, only changes made by users trigger them. |
{.table-leading-col}

Automations only apply to future changes. Turning them on doesn't add existing pages to your menus.

> [!WARNING]
> When **Delete Menu When Orphaned** is on and you change the navigation of a page from **Override** to **Inherit** or **Hide**, its menu is deleted within an hour, unless a menu item opens it. Turn off this option first if you plan to use the menu again later.

### Direct Parent Menu

The direct parent menu is the menu that belongs to the folder **directly above** a page. For a page at the root of the site, it's the root menu.

If that folder doesn't have its own menu, no link is added, even if it uses the menu of another folder above it. For example, when creating the page `guides/network/dns`:

| Menus | Result |
| :-- | :-- |
| `guides/network` has its own menu | The link is added to the `guides/network` menu. |
| Only `guides` has its own menu | No link is added. |
{.table-leading-col}

> [!TIP]
> Turn on both **Create Menu on Folder Creation** and **Add New Pages to Direct Parent Menu** to have a navigation that follows the structure of your folders. Each new folder gets its own menu, where its new pages are then added.

### Link Placement

These options are shown when the related automation is on:

| Option | Applies to |
| :-- | :-- |
| Placement of New Links | **Add New Pages to Direct Parent Menu** |
| Placement of Moved Links | **Migrate Link from Direct Parent Menu on Page Move** |
{.table-leading-col}

Select where links are added in the menu:

- **Smart Sort** *(default)*: In alphabetical order, in the last section of the menu. This is the section after the last header or separator. Existing items are not reordered.
- **At the End**: After all other items.

# Permissions

Only users with the `manage:sites` or `manage:system` permission can access this page.

To let other users edit the navigation from the pages of your wiki, give their group the **Manage Navigation** permission in its [page rules](/admin/permissions#page-rules). You can limit it to some paths only.

# Related Settings

- **Show Locale Menu**, to show the button to switch to another language: [Locale](/admin/locale#site-locale-settings) page.
- **Allow Browsing**, to show the **Browse** button: [General](/admin/general#features) page.
- Position and colors of the sidebar: [Theme](/admin/theme) page.

