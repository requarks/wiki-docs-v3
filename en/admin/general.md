---
title: General
description: Configure the main settings of your wiki
published: true
date: '2027-01-02T02:18:48.148Z'
tags:
  - admin
editor: markdown
dateCreated: '2026-08-18T01:22:37.840Z'
---

# Overview

The **General** page of the **Administration Area** is where the main configuration of your wiki site resides.

These settings only apply to the site currently selected in the left sidebar. See [Site Management](/admin/sites) if you have multiple sites.

> [!IMPORTANT]
> Click the **Apply** button in the top-right corner to save your changes. Only the logo and favicon are saved as soon as you upload them.

## Site Info

| Field | Description |
| :-- | :-- |
| Site Title | The name of your wiki, displayed in the site header and added to the title of all pages in the browser. |
| Site Description | A short description of your wiki, used as the meta description for pages that don't have their own. |
| Site Hostname | The hostname (e.g. `wiki.company.com`) the site should respond to, without `https://` or a port. Set to `*` for a catch-all / fallback domain *(not recommended)*. Note that you can only have 1 wildcard hostname wiki. |
{.table-leading-col}

## Footer / Copyright

| Field | Description |
| :-- | :-- |
| Company / Organization Name | Name to use when displaying copyright notice in the footer. Leave empty to hide. |
| Content License | License shown in the footer of all content pages. It's only displayed if the **Company / Organization Name** is also set. |
| Additional Footer Text | Optionally add more content to the footer, such as additional copyright terms or mandatory regulatory info. Accepts basic markdown syntax. |
{.table-leading-col}

## Features

| Feature | Description | Default |
| :-- | :-- | :-- |
| Allow Backlinks | Should pages have a **Links** tab, listing the pages that point to them? Can be turned off for a single page in the [Page Properties](/guide/page-properties#show-links-tab). | :white_check_mark: |
| Allow Browsing | Can users browse using the tree structure of the site to pages they have access to? The Browse button will be hidden when off. This does not affect the [File Manager](/guide/file-manager). | :white_check_mark: |
| Allow Collaborative Editing | Can several people edit the same page at the same time, seeing each other's cursors and changes live? Changes are still only stored when someone saves the page. See [Live Collaboration](/guide/live-collaboration). | :white_check_mark: |
| Allow Live Notes | Can users write [live notes](/guide/editors/live-notes) together? Who can view and create them is set using Page Rules. Requires **Allow Collaborative Editing**. | :white_check_mark: |
| Allow Data Rooms | Can users share files and write documents in private, temporary spaces? See [Data Rooms](#data-rooms) below. Requires **Allow Collaborative Editing**. | :x: |
| Allow Comments | Can users leave comments on pages? Can be restricted using Page Rules. | :white_check_mark: |
| Allow Last Edited By | Can the name of the last person who edited a page be displayed? Can be turned off for a single page in the [Page Properties](/guide/page-properties#show-last-edited-by). | :white_check_mark: |
| Allow Notifications | Should users be notified about the pages they watch, replies, mentions and suggestions to review? Each user can choose what they receive in their [profile](/guide/profile#notifications). See [Notifications](/admin/notifications) for the settings that apply to all sites. | :white_check_mark: |
| Allow Ratings | Can logged in users rate the pages they can read? Select **Thumbs** *(up or down)* or **Stars** *(1 to 5)*. Can be turned off for a single page in the [Page Properties](/guide/page-properties#allow-ratings). | **Off** |
| Allow Search | Can users search for content they have read access to? The search input field will be hidden when off. | :white_check_mark: |
| Glossary | Should the [glossary](/guide/glossary) be available? Who can read and edit it is set using Page Rules. | :white_check_mark: |
| Link Glossary Terms | Should glossary terms be linked the first time they are mentioned on a page? Can be turned off for a single term, or for a single page in the [Page Properties](/guide/page-properties#link-glossary-terms). Requires **Glossary**. | :white_check_mark: |
| List Children on Folder Pages | When a path has no page but there are pages under it, should they be listed? Users only see the pages they can read. | :white_check_mark: |
| Reason for Change | Should users be prompted the reason for changes made to a page? Select **Off**, **Optional** or **Required**. This is shown in the [Page History](/guide/history) timeline and in some storage targets *(e.g. commit message in git)*. | **Optional** |
{.table-leading-col}

> [!NOTE]
> The **Allow Profile Editing** option is now located under **Administration Area** :la:arrow-right: **Authentication**.

### Data Rooms

The following options are displayed once **Allow Data Rooms** is turned on:

| Option | Description | Default |
| :-- | :-- | :-- |
| Default Lifetime | How long a new data room lasts, unless its creator selects something else. | `30` days |
| Longest Lifetime | The longest lifetime that can be selected. Existing data rooms are not affected. | `90` days |
| Size Limit | The total size of all the files in a data room. Each file is also limited by the **Max Upload Size** set in the [Security](/admin/security#uploads) page. | `250` MB |
| Allow Rooms That Never Expire | Can users create data rooms that are kept until someone deletes them? | :x: |
{.table-leading-col}

> [!NOTE]
> Only users with the **Create Data Rooms** permission can create one. No group has it by default. See [Permissions](/admin/permissions#doesnt-use-the-matching-pattern).

Refer to the [Data Room Editor](/guide/editors/data-room) page to learn how to use them.

## Site Defaults

| Option | Description | Default |
| :-- | :-- | :-- |
| Default ToC Depth | The minimum and maximum header levels to display in the table of contents. Each page can use its own in the [Page Properties](/guide/page-properties#minmax-depth). | `H1` to `H2` |
{.table-leading-col}

To use the selected depth on all existing pages, click the **Override All Pages** button. Locked pages are not changed.

> [!CAUTION]
> **Override All Pages** replaces the depth set on every page of the site. It cannot be undone!

## Discovery

> [!WARNING]
> This feature is not yet implemented.

Turning discovery on allows your wiki to be discovered by other users and wikis, via the Wiki Directory project.

## Logo

Upload your site logo to be displayed in the top-left corner of your wiki. Click **Clear** to go back to the default logo.

### Image Specs

- SVG, PNG, JPG, WebP or GIF format.
- 10 MB or less.
- The uploaded image will automatically be resized and optimized (unless it's a SVG or an animated image). This requires the **Sharp** [extension](/admin/extensions).

### Aspect Ratio

By default, the logo will be constrained to a square aspect ratio. If you have a wide logo or wordmark that doesn't look right as a square, you can turn off the "**Display Site Title**" option; which will unlock the aspect ratio and hide the **Site Title**.

### Favicon

Upload an image to be used as the favicon *(shown in the browser tab)*. Unlike the site logo, favicons **MUST** be square and will be cropped.

## Site-wide Banner

You can display a banner to be displayed on all pages in your wiki by turning on the **Show Banner** option. This is useful for advertising maintenance notices or other warnings to all users.

Optionally provide a **Banner Title**.

The **Banner Contents** accepts basic markdown syntax for formatting.

Example:

::block-gallery{thumbnailSize="320" fit="contain" unlockAspectRatio="true"}
![admin-general-banner-example](/admin/images/admin-general-banner-example.png)
::

> [!TIP]
> To only display a banner on some pages, use the **Administration Area** :la:arrow-right: [**Banners**](/admin/banners) page instead. It displays banners based on the tags of a page.

## Maintenance Mode

Use the maintenance mode to prevent changes to your site, or to close it temporarily.

| Mode | Description |
| :-- | :-- |
| Off | The site works normally. This is the default. |
| Read-only | Users can still read the site, but can't change anything. |
| Restricted | All pages are replaced by a maintenance page. Users can still log in. |
{.table-leading-col}

The **Banner Title** and **Banner Contents** are used to inform your users, even if the **Show Banner** option is off. They are displayed as a banner in **Read-only** mode and on the maintenance page in **Restricted** mode.

Users with the `manage:system` permission are never affected. To let other users continue to work normally, select their groups under **Maintenance Bypass**. The **Guests** group can't be selected.

> [!NOTE]
> - The maintenance mode also applies to the API.
> - Scheduled tasks, such as storage synchronization, continue to run.
> - If you don't have the `manage:system` permission, you must add one of your own groups to **Maintenance Bypass** first. Otherwise, you couldn't turn off the maintenance mode afterwards.

## Cookie Consent

Turn on the **Show Cookie Consent Banner** option to ask visitors about cookies on their first visit. It's off by default.

Wiki.js only uses a cookie that is strictly necessary to keep users logged in. You only need this banner if you use analytics or if it's required by law in your region.

What visitors can choose depends on your site:

| Analytics | Choices |
| :-- | :-- |
| Not used | Visitors can only acknowledge the message. |
| Used | Visitors can accept all cookies or only the necessary ones. Analytics are only loaded for those who accept. They can change their mind using the **Cookie Preferences** link in the footer. |
{.table-leading-col}

The **Consent Message** accepts basic markdown syntax. Use it to add a link to your privacy policy.

## Uploads

**Upload Conflict Behavior** is what happens when uploading a file with the same name as an existing one:

| Option | Description |
| :-- | :-- |
| Overwrite | The existing file is replaced. Pages using it display the new version. This is the default. |
| Reject | The upload is refused. |
| Keep Both (Append Number) | The new file is renamed by adding a number to its name. |
{.table-leading-col}

**Pasted Uploads Destination** is where files pasted or dropped into the editor are stored. Missing folders are created automatically.

| Value | Destination |
| :-- | :-- |
| *(empty)* | The same folder as the page. This is the default. |
| `assets` | The `assets` folder, in the same folder as the page. |
| `/assets` | The `assets` folder at the root of the site, for all pages. |
{.table-leading-col}

> [!TIP]
> The maximum file size is set in the [Security](/admin/security#uploads) page.

## URL Handling

| Option | Description | Default |
| :-- | :-- | :-- |
| Page Extensions | File extensions that lead to a page, separated by commas. For example, `/foo/bar.md` redirects to `/foo/bar`. Files with these extensions can't be uploaded as assets. | `md,html,txt` |
| Colorize Broken Links | Display links to pages that don't exist in red. | :white_check_mark: |
{.table-leading-col}

## SEO

| Option | Description | Default |
| :-- | :-- | :-- |
| Allow Indexing by Search Engines | Can search engines include your site in their results? | :white_check_mark: |
| Allow Search Engines to Follow Links | Can search engines follow the links in your pages? | :white_check_mark: |
| Allow Sitemap | Make a list of your pages available to search engines at `/sitemap.xml`. Only pages that guests can read are included. | :white_check_mark: |
{.table-leading-col}

> [!IMPORTANT]
> These options are only instructions for search engines. They don't prevent anyone from accessing your pages. Use [Page Rules](/admin/permissions#page-rules) to make them private.

