---
title: Navigation
description: Manage the sidebar navigation
published: true
date: '2027-01-02T01:58:56.387Z'
tags:
  - user-guide
editor: markdown
dateCreated: '2026-08-28T07:25:11.406Z'
---

# Overview

The site navigation sidebar is fully customizable and can be changed per path.

Additionally, the following buttons are present at the top:

- The **:la:globe: Locale** button to switch between locales *(shown if the [Show Locale Menu](/admin/locale#site-locale-settings) option is enabled)*.
- The **:la:sitemap: Browse** button to quickly navigate via the site hierarchy *(shown if the [Allow Browsing](/admin/general#features) option is enabled)*.

Depending on the page you're on, the following elements are also added automatically above the menu items. They can't be edited:

- **In this folder**: The pages located under the current page, up to 50. For example, on the page `guides`, it lists `guides/install` and `guides/upgrade`. Only the pages you can read are listed. Not shown on blogs and feedback boards.
- **:la:arrow-up: Go up**: A link to the page or folder above the one the current menu belongs to. Not shown in the root menu.
- **:la:arrow-left: Go back**: Shown instead of **Go up** after opening another menu from a [Menu](#menu) item. Click it to return to the previous menu.

> [!NOTE]
> An administrator can turn off **In this folder** and **Go up** for the whole site. See [Navigation Administration](/admin/navigation#general).

# Hierarchy / Visibility Modes

Click the <kbd>**:la:dharmachakra: Edit Nav**</kbd> button at the bottom of the site navigation sidebar to open the **Edit Navigation** menu.

> [!NOTE] Required Permission
> You must have the `manage:navigation` permission at the path you're on to edit its navigation. This button will not be shown otherwise. Refer to the [Permissions](/admin/permissions) page for more details.

## Root

On the homepage, you can choose to either **Show** or **Hide** the site navigation:

![Edit Navigation - Root](/guide/images/navigation-ui-modes-root.png =320x){.shadow-md}

## Descendants

On all other pages, you have the following options:

![Edit Navigation - Descendants](/guide/images/navigation-ui-modes.png =480x){.shadow-md}

| Mode | Description |
| :-- | :-- |
| Inherit | Use the menu items and settings from the parent path. **Editing the menu items with this mode selected will edit the parent navigation as well.** |
| Override Current + Descendants | Use a different menu configuration on this page and all children from this path will inherit it as well. |
| Override Current Only | Use a different menu configuration on this page and **only this page**. All children down from this path will keep inheriting the configuration from this page's parent. |
| Hide Current + Descendants | Hide the site navigation sidebar on this page and all children from this path will inherit this mode as well. |
| Hide Current Only | Hide the site navigation sidebar on this page and **only this page**. All children down from this path will keep inheriting the configuration from this page's parent. |
{.table-leading-col}

# Edit Menu Items

Click the orange <kbd>**:mdi:playlist-edit: Edit Menu Items**</kbd> button to open the **Edit Menu Items** overlay.

![Edit Menu Items](/guide/images/navigation-ui-edit-overlay.png =820x){.shadow-md}

Click the green <kbd>**:la:plus-circle: Add**</kbd> button to add one of: header, link, menu or separator.

- Click on a menu item to **edit** it.
- Menu items can be **re-ordered** by dragging the :mdi:drag-horizontal: handle.
- Right-click on a menu item to **duplicate**, **nest**/**unnest** or **delete** it.
- Click the <kbd>:la:ellipsis-v:</kbd> button to [sort](#smart-sort), [export or import](#export-import) the menu, or to remove all its items using <kbd>**:la:trash-alt: Clear All Items**</kbd>.

Any change is only persisted upon clicking the <kbd>**:la:check: Save**</kbd> button.

> [!TIP]
> Links can be added, moved and removed automatically when pages are created, moved and deleted. An administrator can turn this on or off for the whole site. See [Automations](/admin/navigation#automations).

## Header

| Property | Description |
| :-- | :-- |
| Label | Text to display on the menu item. |
| Visibility | Whether to show the menu item to everyone or just selected groups. |
{.table-leading-col}

## Link

| Property | Description |
| :-- | :-- |
| Label | Text to display on the menu item. |
| Icon | Icon or image to display to the left of the menu item. Click the :la:icons: button to open the icon picker. |
| Expand by Default | Whether the submenu is already expanded when the page loads. *(only shown when menu items are nested under it)* |
| Target | The target path or external link to point to. Click the :la:folder-open: button to open the page picker. |
| Open in New Window | Whether to open the link in a new window or not. |
| Visibility | Whether to show the menu item to everyone or just selected groups. |
{.table-leading-col}

### Submenu

To create submenus, first create a normal link menu item to act as the submenu trigger. Then create a second link menu item under it and click the <kbd>:mdi:format-indent-increase: Nest Item</kbd> to indent it. It is now nested under the first link and will only appear upon clicking the first link. You can nest any number of menu items.

A nested link without a normal link or another nested link above it will be shown in red as invalid.

## Menu

The **Menu** type shows a link (or combo Link + Chevron) to another navigation menu, allowing users to quickly navigate to children menus without leaving the page. It acts similar to the **Browse...** menu but more customizable.

| Property | Description |
| :-- | :-- |
| Label | Text to display on the menu item. |
| Icon | Icon or image to display to the left of the menu item. Click the :la:icons: button to open the icon picker. |
| Menu Target | Navigation menu to open, by the path of the page / folder it belongs to. |
| Show Both Link + Chevron | Whether the item also links to the page at the target menu's location, with a separate chevron to open the menu. |
| Visibility | Whether to show the menu item to everyone or just selected groups. |
{.table-leading-col}

## Separator

| Property | Description |
| :-- | :-- |
| Visibility | Whether to show the menu item to everyone or just selected groups. |
{.table-leading-col}

## Smart Sort

Click the <kbd>:la:ellipsis-v:</kbd> button, then <kbd>**:mdi:sort-alphabetical-ascending: Smart Sort**</kbd> to sort the menu items alphabetically.

- Headers and separators stay where they are. The items between them are sorted separately.
- Nested links move with the link above them and are sorted among themselves.

## Export / Import

Use this feature to copy a menu to another page, locale, site or wiki, or to keep a backup of it.

::block-steps
1. Open the menu to copy, click the <kbd>:la:ellipsis-v:</kbd> button, then <kbd>**:mdi:export: Export**</kbd>. The menu is saved as a `navigation.json` file, including any change you haven't saved yet.
2. Open the menu to copy it to, click the <kbd>:la:ellipsis-v:</kbd> button, then <kbd>**:mdi:import: Import**</kbd> and select the file.
3. If the menu already has items, choose between **Replace All Items** and **Add After Existing Items**.
4. Check the imported items, then click <kbd>**:la:check: Save**</kbd>.
::

> [!IMPORTANT]
> Check the following after importing a menu from another locale, site or wiki:
> - **Links** are not changed. Make sure that their target exists.
> - **Menu** items are linked to the menu at the same path. If there isn't one, you must select another **Menu Target** before saving.
> - **Visibility** groups are matched by name. An item limited to groups that don't exist is hidden from everyone until you change its visibility.


