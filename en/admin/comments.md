---
title: Comments
description: Choose how readers discuss the pages of your wiki site
published: true
date: '2027-01-02T01:56:36.057Z'
tags:
  - admin
editor: markdown
dateCreated: '2027-01-02T01:49:52.325Z'
---

# Overview

The **Comments** page of the **Administration Area** is where you choose how users discuss the pages of your site. You can use the [built-in comments](#built-in-comments) *(default)* or an [external provider](#external-providers). Only one provider can be used at a time.

These settings only apply to the site currently selected in the left sidebar. See [Site Management](/admin/sites) if you have multiple sites.

> [!TIP]
> To turn comments on or off, use one of these options instead:
> - **For the whole site**: The **Allow Comments** option in the [General](/admin/general#features) page. It's on by default.
> - **For a single page**: The **Allow Comments** option in the [Page Properties](/guide/page-properties#allow-comments).

# Choose a Provider

::block-steps
1. Click a provider in the list to view its settings. This doesn't change the provider in use.
2. Fill in its settings. See the sections below.
3. Select the radio button to the left of the provider to use it.
4. Click **Apply** in the top-right corner.
::

The status of each provider is shown under its name:

| Status | Description |
| :-- | :-- |
| In use | This provider handles the comments of the site. |
| Not in use | This provider is not selected. Its settings are kept. |
| Incomplete | This provider is selected, but a required setting is empty. No comments are displayed until it's filled in. |
{.table-leading-col}

> [!IMPORTANT]
> Comments are not transferred from one provider to another. Existing built-in comments are hidden while an external provider is used. They are not deleted and are displayed again if you switch back.

# Built-in Comments

Comments are stored in your wiki and displayed in the **Talk** tab of each page. Users don't need another account. See [Comment on a Page](/guide/basics#comment-on-a-page) to learn how to post a comment.

The following features are only available with the built-in comments:

- Annotations, to comment on a specific passage of a page.
- Mentions, using the [handle](/guide/profile#my-info) of a user.
- [Notifications](/guide/profile#notifications) for replies, mentions and comments on watched pages.
- Comments on the records of a [base](/guide/editors/bases) and on the ideas of a feedback board.
- Comments in [webhooks](/admin/webhooks) and for [AI assistants](/dev/mcp).

## Settings

| Field | Description | Default |
| :-- | :-- | :-- |
| Posting Cooldown | How long a user must wait between two comments, e.g. `30s`, `2m` or `1h`. Set to `0` for no limit. Guests are limited by IP address. Users with the **Manage Comments** permission are not limited. | `30s` |
| Akismet API Key | Use [Akismet](https://akismet.com) to check every new comment for spam. Comments detected as spam are refused. Leave empty to turn off. |  |
{.table-leading-col}

> [!NOTE]
> - When using Akismet, the content of each comment is sent to their service, along with the name, email address and IP address of its author.
> - If Akismet can't be reached or the key is invalid, comments are accepted without being checked. A warning is added to the server logs.

## Who Can Comment

Use [Page Rules](/admin/permissions#page-rules) to choose who can read and write comments, and on which pages:

| Permission | Description |
| :-- | :-- |
| Read Comments | Can view comments. |
| Write Comments | Can post comments, and edit or delete their own. |
| Manage Comments | Can edit or delete any comment. |
{.table-leading-col}

These permissions don't include each other. For example, a group with **Write Comments** also needs **Read Comments**. Users must also be able to read the page itself.

By default, the **Users** group can read and write comments on all pages. Guests can't.

### Guests

To let visitors comment without an account, allow **Read Pages**, **Read Comments** and **Write Comments** in the page rules of the **Guests** group. This group has a default rule that denies these permissions on all pages: change it to **Allow**, or add an **Allow** rule for a more specific path.

- Guests must enter a name and an email address. The email address is never displayed.
- Guests can't add annotations, or edit and delete their comments.

> [!TIP]
> Use Akismet if anyone on the internet can comment on your wiki.

# External Providers

Comments are stored by another service and displayed at the bottom of each page, instead of the **Talk** tab.

> [!IMPORTANT]
> - The comments permissions of your wiki **don't apply** to external providers. Anyone who can read a page can see its comments. Who can post and moderate is set in the service itself.
> - Most external providers identify a page by its address. If you move a page, it starts with a new, empty discussion. Disqus is not affected.

You must first create an account or install the service on your own server. Click **Visit Website** to go to the website of the provider.

Settings marked with :la:asterisk: are required.

## Artalk

Self-hosted. Has its own moderation dashboard and notifications.

| Field | Description | Default |
| :-- | :-- | :-- |
| Server URL :la:asterisk: | The public address of your Artalk server, without a trailing slash, e.g. `https://artalk.example.com`. |  |
| Site Name | The name of the site in the Artalk dashboard. Leave empty to use its default site. |  |
| Follow Dark Mode | Use a dark theme for readers who prefer one. | :white_check_mark: |
{.table-leading-col}

## Comentario

Self-hosted. Privacy-friendly, and the successor to Commento.

| Field | Description | Default |
| :-- | :-- | :-- |
| Instance URL :la:asterisk: | The address of your Comentario server, without a trailing slash, e.g. `https://comentario.example.com`. |  |
| Auto Initialize | Display the comments as soon as the script is loaded. Only turn off if you start Comentario with your own code. | :white_check_mark: |
{.table-leading-col}

## Discourse

Uses a Discourse forum. A topic is created in the forum for each page.

| Field | Description | Default |
| :-- | :-- | :-- |
| Forum URL :la:asterisk: | The address of your forum, **with** a trailing slash, e.g. `https://forum.example.com/`. |  |
| Posting Username | The Discourse account used to create topics. Leave empty to use the one set in Discourse. |  |
{.table-leading-col}

> [!IMPORTANT]
> You must add the hostname of your wiki to the **Embedding** settings of Discourse.

## Disqus

Hosted service. The free plan displays ads.

| Field | Description | Default |
| :-- | :-- | :-- |
| Shortname :la:asterisk: | The unique name of your site, shown in the **Settings** :la:arrow-right: **General** page of Disqus. |  |
{.table-leading-col}

## Giscus

Uses GitHub Discussions. Users comment with their GitHub account.

The repository must be public, have **Discussions** turned on and have the [giscus app](https://github.com/apps/giscus) installed. Enter your repository on [giscus.app](https://giscus.app) to get the IDs below.

| Field | Description | Default |
| :-- | :-- | :-- |
| Repository :la:asterisk: | The owner and name of the repository, e.g. `acme/wiki-comments`. |  |
| Repository ID :la:asterisk: | The ID given by giscus.app. Starts with `R_`. |  |
| Discussion Category | The name of the category where discussions are created. | `Announcements` |
| Category ID :la:asterisk: | The ID given by giscus.app. Starts with `DIC_`. |  |
| Page Mapping | How a page is linked to its discussion: **Page path**, **Full page URL**, **Page title** or **Open Graph title**. | **Page path** |
| Theme | **Follow the reader**, **Light**, **Dark** or **Transparent dark**. | **Follow the reader** |
| Reactions | Show the reaction buttons above the comments. | :white_check_mark: |
| Language | The language code of the giscus interface. | `en` |
{.table-leading-col}

## Hyvor Talk

Paid hosted service. No ads and no tracking.

| Field | Description | Default |
| :-- | :-- | :-- |
| Website ID :la:asterisk: | The number of your website in the Hyvor Talk console. |  |
| Colour Scheme | **Follow the reader**, **Light** or **Dark**. | **Follow the reader** |
{.table-leading-col}

## Isso

Self-hosted. A small server where users can comment anonymously.

| Field | Description | Default |
| :-- | :-- | :-- |
| Server URL :la:asterisk: | The public address of your Isso server, without a trailing slash, e.g. `https://isso.example.com`. |  |
| Require a Name | Ask for a name to post a comment. It must also be turned on in the configuration of your Isso server. | :x: |
{.table-leading-col}

## Remark42

Self-hosted. Supports anonymous comments, social logins and votes.

| Field | Description | Default |
| :-- | :-- | :-- |
| Server URL :la:asterisk: | The public address of your Remark42 server, without a trailing slash, e.g. `https://remark42.example.com`. |  |
| Site ID :la:asterisk: | The value of the `SITE` environment variable of your Remark42 server. | `remark` |
| Theme | **Light** or **Dark**. | **Light** |
| Comments Shown | The number of comments displayed before having to click to see more. | `15` |
{.table-leading-col}

## Waline

Self-hosted. Can run on a serverless platform.

| Field | Description | Default |
| :-- | :-- | :-- |
| Server URL :la:asterisk: | The address of your Waline server, without a trailing slash, e.g. `https://waline.example.com`. |  |
| Client Script URL | Where to load the Waline script from. Change it to use a specific version or your own copy. | `unpkg.com` *(v3)* |
| Client Stylesheet URL | Where to load the Waline stylesheet from. It must be the same version as the script. | `unpkg.com` *(v3)* |
| Language | The language code of the Waline interface, e.g. `en`, `fr` or `zh-CN`. | `en` |
| Reactions | Show the reaction buttons above the comment box. | :x: |
{.table-leading-col}

## Other Services

To use a service that isn't listed above, write your own [comments module](/dev/modules/comments).

# Troubleshooting

| Problem | What to check |
| :-- | :-- |
| No comments on any page | **Allow Comments** is turned on in the [General](/admin/general#features) page, and the provider is **In use** and not **Incomplete**. |
| No comments on a single page | **Allow Comments** is turned on in the [Page Properties](/guide/page-properties#allow-comments). |
| The **Talk** tab is missing for some users | Their group has the **Read Comments** permission on the page. |
| An external provider doesn't load | The URL has the correct format and can be reached by your users. The hostname of your wiki must also be allowed in the settings of the service, if it has such an option. |
{.table-leading-col}

# Permissions

Only users with the `manage:sites` or `manage:system` permission can change these settings. See [Permissions](/admin/permissions#global-permissions).

