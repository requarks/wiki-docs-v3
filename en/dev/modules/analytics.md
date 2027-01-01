---
title: Analytics Modules
description: Write your own custom analytics module
published: true
date: '2027-01-01T20:28:14.341Z'
tags:
  - dev
editor: markdown
dateCreated: '2026-10-30T03:45:03.201Z'
---

# Overview

Write your own analytics module to add a tracking service that isn't included with Wiki.js.

An analytics module is made of 2 YAML files: one that describes the settings and one that contains the HTML snippet to add to every page. There's no code to write, other than the snippet itself.

# Getting Started

::block-steps
1. Clone the [repository](https://github.com/requarks/wiki)
    > [!IMPORTANT] Requirements
    > Open the project inside the [devcontainer](/dev), so that you have a running wiki to test your module with.
2. Open the `backend/modules/analytics` directory.
3. Create a new directory named after your module, e.g. `acme`. Use lowercase letters, digits and dashes only.
4. Inside this new directory, create 2 files named `definition.yml` and `code.yml`.
5. Use the base template below to write your module.
6. Restart the wiki. Modules are only loaded on startup, so you must do so after every change.
7. Go to **Administration** :la:arrow-right: **Analytics**, enable your module and fill in its settings.
::

# Base Template

:::block-tabs
::block-tab{label="definition.yml" header="2"}
```yaml title=definition.yml
title: Acme Analytics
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
  respectDnt:
    type: Boolean
    title: Respect Do Not Track
    hint: Ignore visitors whose browser asks not to be tracked.
    default: true
    icon: person
    order: 2
```
::

::block-tab{label="code.yml" header="2"}
```yaml title=code.yml
head: |
  <script async src="https://cdn.acme.example/tracker.js"></script>
  <script>
    window.acme = window.acme || []
    window.acme.push({
      siteId: '{{js:siteId}}',
      respectDnt: {{bool:respectDnt}}
    })
  </script>
csp:
  script-src: ['https://cdn.acme.example']
  connect-src: ['https://collect.acme.example']
```
::
:::

# Reference

## Definition

The `definition.yml` file describes your module and its settings.

| Attribute | Description | Example Value |
| :-- | :-- | :-- |
| title | The human readable name, shown in the administration area. | `Acme Analytics` |
| description | A short description of the service. | `Privacy-friendly website analytics.` |
| website | The address of the service's website. | `https://acme.example` |
| icon | The address of the icon to display. | `/_assets/icons/ultraviolet-plugin.svg` |
| requires | The props that must be filled in. Nothing is added to the page as long as one of them is empty. | `['siteId']` |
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
| enum | A list of values to choose from. **Omit if not needed.** | `['eu', 'us']` |
| icon | Icon key matching one of the bundled `ultraviolet-*` icons. | `key` |
| order | The position of the field in the form, from lowest to highest. | `1` |
{.table-leading-col}

To display a different text than the value in an `enum`, add a label after a `|` character:

```yaml
enum:
  - eu|Europe
  - us|United States
```

> [!CAUTION]
> **DO NOT** ask for a password or a secret key. The settings end up in the HTML of the page, where anyone can read them.

## Code

The `code.yml` file contains the HTML to add to the page.

| Attribute | Description |
| :-- | :-- |
| head | HTML added at the end of the `<head>` section. This is where most snippets go. |
| bodyStart | HTML added right after the opening `<body>` tag, e.g. a `<noscript>` fallback. **Omit if not needed.** |
| csp | The external hosts your snippet connects to. **[See reference below](#external-hosts).** |
{.table-leading-col}

### Placeholders

Use placeholders to insert the value of a setting in your snippet. Choose the one that matches where the value goes, so that it's always escaped correctly:

| Placeholder | Where to use it | Example |
| :-- | :-- | :-- |
| `{{js:prop}}` | Inside a quoted JavaScript string. | `siteId: '{{js:siteId}}'` |
| `{{attr:prop}}` | Inside a quoted HTML attribute. | `data-site="{{attr:siteId}}"` |
| `{{num:prop}}` | As a JavaScript number, without quotes. | `sampleRate: {{num:sampleRate}}` |
| `{{bool:prop}}` | As a JavaScript boolean, without quotes. | `respectDnt: {{bool:respectDnt}}` |
{.table-leading-col}

> [!IMPORTANT]
> The quotes around `{{js:prop}}` and `{{attr:prop}}` are **required**.

### External hosts

A site can enforce a Content-Security-Policy, which blocks anything loaded from a host it doesn't know about. List the hosts your snippet uses in `csp`, and they are added to the policy when your module is enabled:

```yaml
csp:
  script-src: ['https://cdn.acme.example']
  connect-src: ['https://collect.acme.example']
  img-src: ['{{origin:serverUrl}}']
```

- Each key is a fetch directive, e.g. `script-src`, `connect-src`, `img-src` or `frame-src`. `default-src` is not accepted.
- Each source is either an `https://` or `wss://` host, or `{{origin:prop}}`, which is replaced with the origin of the URL in that setting.
- Each directive can have up to 20 sources.

> [!WARNING]
> Anything else, such as `'unsafe-eval'`, `data:` or `*`, is silently ignored.

## Good to Know

- The snippet runs when the wiki is first loaded, **not** every time the user navigates to another page. The script of your service must detect address changes by itself to count every page view.
- The snippet is never added to the administration area.
- If the cookie consent banner is enabled, the snippet is only added for users who accepted tracking.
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
      - ./acme:/wiki/backend/modules/analytics/acme:ro
```
::

::block-tab{label="Host" header="2"}
Copy the directory of your module to `backend/modules/analytics`, inside the directory where Wiki.js is installed.

> [!NOTE]
> Make sure your module is still there after upgrading Wiki.js. Copy it again if it isn't.
::
:::

> [!IMPORTANT]
> If you're running multiple replicas, the module must be installed on **all** of them.

