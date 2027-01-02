---
title: Banners
description: Display banners at the top of pages based on their tags
published: true
date: '2027-01-02T02:02:21.835Z'
tags:
  - admin
editor: markdown
dateCreated: '2027-01-02T01:45:34.785Z'
---

# Overview

The **Banners** page of the **Administration Area** lets you display a banner at the top of all pages that have certain tags. For example, you can warn readers that a page is outdated simply by adding the `deprecated` tag to it.

Banners only apply to the site currently selected in the left sidebar. See [Site Management](/admin/sites) if you have multiple sites.

> [!TIP]
> - To display a banner on all pages, use the [Site-wide Banner](/admin/general#site-wide-banner) instead.
> - To display a banner on a page after a certain time, e.g. to ask for a review, use [Lifecycle Rules](/guide/page-properties#lifecycle-rules) instead.

# Create a Banner

::block-steps
1. Click the **New Banner** button in the top-right corner.
2. Fill in the fields below. The **Preview** at the bottom shows how the banner will look.
3. Click **Create**.
::

| Field | Description | Default |
| :-- | :-- | :-- |
| Title | The text shown in bold at the top of the banner. Required. |  |
| Description | Optional text shown below the title. Accepts basic markdown syntax, such as bold text, lists and links. HTML is not supported. |  |
| Icon | The icon shown to the left of the title. Click the <kbd>:la:icons:</kbd> button to select one. Leave empty for no icon. | :la:info-circle: |
| Color | The color of the text, icon and background. | **Blue** |
| Tags | The tags a page must have to display the banner. Select existing tags or type new ones. At least one is required. |  |
{.table-leading-col}

The banner is turned on as soon as it is created.

# Where Banners Are Displayed

A banner is displayed on a page that has **all** of its tags:

| Banner Tags | Page Tags | Displayed |
| :-- | :-- | :-- |
| `deprecated` | `deprecated`, `network` | :white_check_mark: |
| `deprecated`, `network` | `deprecated`, `network`, `linux` | :white_check_mark: |
| `deprecated`, `network` | `deprecated` | :x: |
{.table-leading-col}

- Uppercase and lowercase letters are treated the same: `Deprecated` and `deprecated` both match.
- If several banners match, they are all displayed, sorted by title.
- On a [password-protected](/guide/page-properties#require-password) page, banners are only displayed once the password is entered.

The pages themselves are not modified. Banners appear or disappear as soon as the tags of a page change. Anyone who can edit the [tags](/guide/page-properties#tags) of a page can therefore add or remove a banner on it.

> [!TIP]
> To use the same tag on several banners, e.g. one for all `deprecated` pages and another with more details for those that also have the `network` tag, simply create both. Pages with the 2 tags display both banners.

# Manage Banners

- **Turn off a banner**: Use the **Enabled** toggle next to it. The banner is no longer displayed on any page, but it's kept so that you can turn it on again later.
- **Edit a banner**: Click the **Edit** button next to it. Changes apply to all matching pages.
- **Delete a banner**: Click the <kbd>:la:trash:</kbd> button next to it. The tags stay on the pages.

> [!IMPORTANT]
> Banners are not updated when a tag is renamed or deleted from the [Tags](/admin/tags) page of the **Administration Area**. You are warned if an enabled banner uses the tag, so that you can edit the banner afterwards.

# Permissions

Only users with the `manage:sites` or `manage:system` permission can manage banners. See [Permissions](/admin/permissions).

