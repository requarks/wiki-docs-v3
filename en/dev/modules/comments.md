---
title: Comments Modules
description: Write your own custom comments module
published: true
date: '2027-01-01T20:28:26.070Z'
tags:
  - dev
editor: markdown
dateCreated: '2026-10-30T03:44:18.394Z'
---

# Overview

Write your own comments module to use a commenting service that isn't included with Wiki.js. The widget of the service is displayed at the bottom of each page, in place of the built-in comments.

A comments module is made of 2 YAML files: one that describes the settings and one that contains the HTML snippets of the widget.

# Getting Started

::block-steps
1. Clone the [repository](https://github.com/requarks/wiki)
    > [!IMPORTANT] Requirements
    > Open the project inside the [devcontainer](/dev), so that you have a running wiki to test your module with.
2. Open the `backend/modules/comments` directory.
3. Create a new directory named after your module, e.g. `acme`. Use lowercase letters, digits and dashes only.
4. Inside this new directory, create 2 files named `definition.yml` and `code.yml`.
5. Use the base template below to write your module.
6. Restart the wiki. Modules are only loaded on startup, so you must do so after every change.
7. Go to **Administration** :la:arrow-right: **Comments**, select your module and fill in its settings.
::

> [!NOTE]
> Comments must also be turned on for the site, under **Administration** :la:arrow-right: **[General](/admin/general)**.

# Base Template

:::block-tabs
::block-tab{label="definition.yml" header="2"}
```yaml title=definition.yml
title: Acme Comments
description: A short description of the service.
website: https://acme.example
icon: /_assets/icons/ultraviolet-plugin.svg
requires: ['siteId']
props:
  siteId:
    type: String
    title: Site ID
    hint: The ID of your site, as shown in the Acme dashboard.
    icon: key
    order: 1
  theme:
    type: String
    title: Theme
    hint: The look of the comments widget.
    default: auto
    enum:
      - auto|Automatic
      - light|Light
      - dark|Dark
    icon: comments
    order: 2
```
::

::block-tab{label="code.yml" header="2"}
```yaml title=code.yml
head: |
  <link rel="stylesheet" href="https://cdn.acme.example/comments.css">
  <script src="https://cdn.acme.example/comments.js"></script>
main: |
  <div id="acme-comments"></div>
body: |
  <script>
    window.AcmeComments.render('#acme-comments', {
      siteId: '{{js:siteId}}',
      theme: '{{js:theme}}',
      pageId: '{{js:page.id}}',
      pageTitle: '{{js:page.title}}',
      pageUrl: '{{js:page.url}}'
    })
  </script>
csp:
  script-src: ['https://cdn.acme.example']
  style-src: ['https://cdn.acme.example']
  connect-src: ['https://api.acme.example']
```
::
:::

# Reference

## Definition

The `definition.yml` file describes your module and its settings.

| Attribute | Description | Example Value |
| :-- | :-- | :-- |
| title | The human readable name, shown in the administration area. | `Acme Comments` |
| description | A short description of the service. | `Comments for your website.` |
| website | The address of the service's website. | `https://acme.example` |
| icon | The address of the icon to display. | `/_assets/icons/ultraviolet-plugin.svg` |
| requires | The props that must be filled in. The widget is not displayed as long as one of them is empty. | `['siteId']` |
| props | The settings an administrator can change. **[See reference below](#props).** |  |
{.table-leading-col}

### Props

Each entry under `props` is a field in the administration area. The key must be in camelCase, e.g. `siteId`.

| Attribute | Description | Example Value |
| :-- | :-- | :-- |
| type | The type of the field: `String`, `Number` or `Boolean`. | `String` |
| title | The human readable name of the field. | `Site ID` |
| hint | A short helper text. | `As shown in the Acme dashboard.` |
| default | The default value. | `abc` |
| enum | A list of values to choose from. **Omit if not needed.** | `['light', 'dark']` |
| icon | Icon key matching one of the bundled `ultraviolet-*` icons. | `key` |
| order | The position of the field in the form, from lowest to highest. | `1` |
{.table-leading-col}

To display a different text than the value in an `enum`, add a label after a `|` character, e.g. `light|Light`.

> [!CAUTION]
> **DO NOT** ask for a password or a secret key. The settings are sent to the browser, where anyone can read them.

## Code

The `code.yml` file contains the HTML of the widget, split in 3 parts:

| Attribute | Description | When |
| :-- | :-- | :-- |
| head | The stylesheets and scripts to load. | Once, before the other parts. |
| main | The element that contains the widget. | On every page. |
| body | The script that starts the widget. | On every page, after `head` is loaded and `main` is displayed. |
| csp | The external hosts your widget connects to. **[See reference below](#external-hosts).** |  |
{.table-leading-col}

All parts are optional. Omit the ones you don't need.

> [!IMPORTANT]
> Navigating to another page doesn't reload the browser window. The `body` script runs again for each page, while anything loaded earlier is still there. Make sure your script displays the comments of the **new** page, e.g. by calling the reset function of your service if it has one.

### Placeholders

Use placeholders to insert a value in your snippets. Choose the one that matches where the value goes, so that it's always escaped correctly:

| Placeholder | Where to use it | Example |
| :-- | :-- | :-- |
| `{{js:prop}}` | Inside a quoted JavaScript string. | `siteId: '{{js:siteId}}'` |
| `{{attr:prop}}` | Inside a quoted HTML attribute. | `data-site="{{attr:siteId}}"` |
| `{{num:prop}}` | As a JavaScript number, without quotes. | `limit: {{num:limit}}` |
| `{{bool:prop}}` | As a JavaScript boolean, without quotes. | `reactions: {{bool:reactions}}` |
{.table-leading-col}

> [!IMPORTANT]
> The quotes around `{{js:prop}}` and `{{attr:prop}}` are **required**.

In addition to your own props, you can use these values about the current page, e.g. `{{js:page.url}}`:

| Value | Description |
| :-- | :-- |
| page.id | The ID of the page. It never changes, even if the page is moved. |
| page.url | The full address of the page. |
| page.path | The path of the page. |
| page.title | The title of the page. |
| page.locale | The locale of the page, e.g. `en`. |
{.table-leading-col}

> [!TIP]
> If your service lets you choose how to identify a page, use `page.id`. The comments are then kept when the page is moved.

### External hosts

A site can enforce a Content-Security-Policy, which blocks anything loaded from a host it doesn't know about. List the hosts your widget uses in `csp`, and they are added to the policy when your module is selected:

```yaml
csp:
  script-src: ['https://cdn.acme.example']
  frame-src: ['https://widget.acme.example']
  connect-src: ['{{origin:serverUrl}}']
```

- Each key is a fetch directive, e.g. `script-src`, `style-src`, `connect-src`, `img-src` or `frame-src`. `default-src` is not accepted.
- Each source is either an `https://` or `wss://` host, or `{{origin:prop}}`, which is replaced with the origin of the URL in that setting.
- Each directive can have up to 20 sources.

> [!WARNING]
> Anything else, such as `'unsafe-eval'`, `data:` or `*`, is silently ignored.

## Good to Know

- Only one comments module can be used at a time on a site.
- The widget is not displayed on pages where comments are turned off.
- If your module doesn't show up in the administration area, look for a warning in the server logs. A module with a missing or invalid file is skipped.

# Installation

Once your module is ready, copy its directory to your Wiki.js instance and restart it.

:::block-tabs
::block-tab{label="Docker" header="2"}
Mount the directory of your module in your `compose.yaml` file:

```yaml title=compose.yaml
services:
  wiki:
    image: ghcr.io/requarks/wiki:3
    volumes:
      - ./acme:/wiki/backend/modules/comments/acme:ro
```
::

::block-tab{label="Host" header="2"}
Copy the directory of your module to `backend/modules/comments`, inside the directory where Wiki.js is installed.

> [!NOTE]
> Make sure your module is still there after upgrading Wiki.js. Copy it again if it isn't.
::
:::

> [!IMPORTANT]
> If you're running multiple replicas, the module must be installed on **all** of them.

