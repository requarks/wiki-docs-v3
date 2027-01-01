---
title: Storage Modules
description: Write your own custom storage module
published: true
date: '2027-01-01T20:32:29.200Z'
tags:
  - dev
editor: markdown
dateCreated: '2026-08-24T00:15:00.924Z'
---

# Overview

Write your own storage module to store assets and copies of your pages on a service that isn't included with Wiki.js.

A storage module is made of a YAML file that describes the settings, and a TypeScript file that reads and writes the files.

> [!TIP]
> If your service is compatible with **S3**, you don't need to write a module. Use the built-in one instead.

# Getting Started

::block-steps
1. Clone the [repository](https://github.com/requarks/wiki)
    > [!IMPORTANT] Requirements
    > Open the project inside the [devcontainer](/dev), so that you have a running wiki to test your module with.
2. Open the `backend/modules/storage` directory.
3. Create a new directory named after your module, e.g. `acme`. Use lowercase letters, digits and dashes only.
4. Inside this new directory, create 2 files named `definition.yml` and `storage.ts`.
5. Use one of the base templates below to write your module.
6. Restart the wiki. Modules are only loaded on startup, so you must do so after every change.
7. Go to **Administration** :la:arrow-right: **[Storage](/admin/storage)**, select your module, fill in its settings and enable it.
::

> [!NOTE]
> If your module doesn't show up in the administration area, look for a warning in the server logs. A module with a missing or invalid `definition.yml` file is skipped. Its saved settings are kept and used again once the file is fixed.

# Base Templates

## Object Storage

Use this template if your service stores files by path, like a bucket. You only need to write 4 functions and the wiki takes care of the rest.

:::block-tabs
::block-tab{label="definition.yml"}
```yaml title=definition.yml
title: Acme Object Storage
icon: /_assets/icons/ultraviolet-plugin.svg
banner: /_assets/storage/s3.jpg
description: A short description of the service.
assetDelivery:
  isDeliverySupported: true
  isDirectAccessSupported: false
contentTypes:
  defaultTypesEnabled: ['images', 'documents', 'others', 'large']
props:
  bucket:
    type: String
    title: Bucket
    hint: The name of the bucket to store files in.
    icon: open-box
    order: 1
  apiKey:
    type: String
    title: API Key
    hint: A key that can read, write and delete files in the bucket.
    sensitive: true
    icon: key
    order: 2
  pathPrefix:
    type: String
    title: Path Prefix
    hint: (optional) Store files in this folder instead of the root of the bucket.
    icon: symlink-directory
    order: 3
actions:
  exportAll:
    label: Export All
    hint: Copy all existing pages and assets to this target.
    icon: this-way-up
```
::

::block-tab{label="storage.ts"}
```js title=storage.ts
import { objectStorageModule } from '../../../helpers/storageObjects.ts'

const SERVER_URL = 'https://storage.acme.example'

async function request(target, method, key, options = {}) {
  const path = key.split('/').map(encodeURIComponent).join('/')
  const resp = await fetch(`${SERVER_URL}/${target.config.bucket}/${path}`, {
    method,
    body: options.body,
    headers: { Authorization: `Bearer ${target.config.apiKey}`, ...options.headers },
    signal: AbortSignal.timeout(60000)
  })
  // A missing file is not an error, but anything else is
  if (!resp.ok && resp.status !== 404) {
    throw new Error(`Acme responded with ${resp.status} ${resp.statusText}`)
  }
  return resp
}

const client = {
  // Save a file, replacing the existing one
  async put(target, key, data, contentType) {
    const resp = await request(target, 'PUT', key, {
      body: data,
      headers: { 'Content-Type': contentType }
    })
    if (!resp.ok) {
      throw new Error(`Bucket ${target.config.bucket} does not exist.`)
    }
  },

  // Return the contents of a file, or null if it doesn't exist
  async get(target, key) {
    const resp = await request(target, 'GET', key)
    return resp.ok ? Buffer.from(await resp.arrayBuffer()) : null
  },

  // Delete a file, without failing if it doesn't exist
  async remove(target, key) {
    await request(target, 'DELETE', key)
  },

  // Copy a file, or return false if it doesn't exist
  async copy(target, fromKey, toKey) {
    const resp = await request(target, 'GET', fromKey)
    if (!resp.ok) {
      return false
    }
    const data = Buffer.from(await resp.arrayBuffer())
    await client.put(target, toKey, data, resp.headers.get('content-type'))
    return true
  }
}

export default objectStorageModule(client)
```
::
:::

> [!TIP]
> If your service can copy a file by itself, use that in `copy` instead of downloading and uploading it again.

## Custom

Use this template for any other service. You have full control over how the assets and pages are stored. In this example, they are stored by ID using an API.

:::block-tabs
::block-tab{label="definition.yml"}
```yaml title=definition.yml
title: Acme Vault
icon: /_assets/icons/ultraviolet-plugin.svg
banner: /_assets/storage/database.jpg
description: A short description of the service.
assetDelivery:
  isDeliverySupported: true
  isDirectAccessSupported: false
contentTypes:
  defaultTypesEnabled: ['images', 'documents', 'others', 'large']
props:
  apiKey:
    type: String
    title: API Key
    hint: A key that can read, write and delete files.
    sensitive: true
    icon: key
    order: 1
actions:
  testConnection:
    label: Test Connection
    hint: Check that the API key is valid.
    icon: server
```
::

::block-tab{label="storage.ts"}
```js title=storage.ts
const SERVER_URL = 'https://vault.acme.example'

async function request(target, method, path, body, contentType = 'application/json') {
  const resp = await fetch(`${SERVER_URL}${path}`, {
    method,
    body,
    headers: {
      Authorization: `Bearer ${target.config.apiKey}`,
      ...(body ? { 'Content-Type': contentType } : {})
    },
    signal: AbortSignal.timeout(60000)
  })
  if (resp.status === 404) {
    return null
  }
  if (!resp.ok) {
    throw new Error(`Acme responded with ${resp.status} ${resp.statusText}`)
  }
  return resp
}

export default {
  // -- ASSETS --

  async putAsset(target, ref, data) {
    await request(target, 'PUT', `/files/${ref.id}`, data, 'application/octet-stream')
  },

  async getAsset(target, ref) {
    const resp = await request(target, 'GET', `/files/${ref.id}`)
    return resp ? Buffer.from(await resp.arrayBuffer()) : null
  },

  async deleteAsset(target, ref) {
    await request(target, 'DELETE', `/files/${ref.id}`)
  },

  async moveAsset(target, ref, previous) {
    // Nothing to do here, as files are stored by ID and not by path
  },

  // -- PAGES --

  async putPage(target, ref, page) {
    const body = JSON.stringify({ locale: ref.locale, path: ref.path, ...page })
    await request(target, 'PUT', `/pages/${ref.id}`, body)
  },

  async deletePage(target, ref) {
    await request(target, 'DELETE', `/pages/${ref.id}`)
  },

  async movePage(target, ref, previous) {
    const body = JSON.stringify({ locale: ref.locale, path: ref.path })
    await request(target, 'PATCH', `/pages/${ref.id}`, body)
  },

  // -- ACTIONS --

  async testConnection(target, actorId) {
    if (!(await request(target, 'GET', '/status'))) {
      throw new Error('The Acme API could not be found.')
    }
    return 'Connected successfully.'
  }
}
```
::
:::

# Reference

## Definition

The `definition.yml` file describes your module and its settings.

| Attribute | Description | Example Value |
| :-- | :-- | :-- |
| title | The human readable name, shown in the administration area. | `Acme Object Storage` |
| description | A short description of the service. | `Store files in an Acme bucket.` |
| icon | The address of the icon to display. | `/_assets/icons/ultraviolet-plugin.svg` |
| banner | The address of the image displayed next to the settings. | `/_assets/storage/s3.jpg` |
| assetDelivery.isDeliverySupported | Whether files can be read back to be displayed to users. Set to `false` if your module only keeps a copy. | `true` |
| assetDelivery.isDirectAccessSupported | Whether users can download files directly from the service, using a temporary link. Requires the `presignAsset` method. | `false` |
| contentTypes.defaultTypesEnabled | The content types enabled by default: `pages`, `images`, `documents`, `others` and `large`. | `['images', 'documents']` |
| props | The settings an administrator can change. **[See reference below](#props).** |  |
| actions | The buttons an administrator can click. **[See reference below](#actions).** |  |
{.table-leading-col}

### Props

Each entry under `props` is a field in the administration area. The key must be in camelCase, e.g. `apiKey`.

| Attribute | Description | Example Value |
| :-- | :-- | :-- |
| type | The type of the field: `String`, `Number` or `Boolean`. | `String` |
| title | The human readable name of the field. | `API Key` |
| hint | A short helper text. | `As shown in the Acme dashboard.` |
| default | The default value. | `abc` |
| sensitive | Set to `true` for passwords and secret keys, to hide the value. | `true` |
| credentialScope | Set to `true` for a field that decides where the secrets are sent, e.g. a server address. Changing it clears the saved secrets. | `true` |
| enum | A list of values to choose from. **Omit if not needed.** | `['eu', 'us']` |
| enumDisplay | How to display the `enum` values: `select` (default) or `buttons`. | `buttons` |
| multiline | Set to `true` to display a large text box, e.g. for a private key. | `true` |
| min | **For number fields only**, the lowest accepted value. | `1` |
| if | Only display the field when another field has a specific value. | `[{ key: 'mode', eq: 'custom' }]` |
| icon | Icon key matching one of the bundled `ultraviolet-*` icons. | `key` |
| order | The position of the field in the form, from lowest to highest. | `1` |
{.table-leading-col}

To display a different text than the value in an `enum`, add a label after a `|` character:

```yaml
enum:
  - eu|Europe
  - us|United States
```

The values are available in every method as `target.config`, e.g. `target.config.apiKey`.

### Actions

Each entry under `actions` is a button in the administration area. The key is the name of the method to call in your module.

| Attribute | Description | Example Value |
| :-- | :-- | :-- |
| label | The name of the action. | `Export All` |
| hint | A short description of what it does. | `Copy all existing pages and assets to this target.` |
| warn | Set to `true` if the action can cause data loss. The administrator must confirm before it runs. | `true` |
| icon | Icon key matching one of the bundled `ultraviolet-*` icons. | `this-way-up` |
{.table-leading-col}

The method receives `(target, actorId)`, where `actorId` is the ID of the administrator, and returns the message to display once completed.

> [!NOTE]
> - The `exportAll` action is already included when using the Object Storage template. You only need to add it to your definition.
> - An action named `sync` also runs automatically, at the sync interval configured for the site *(5 minutes by default)*.

## Object Storage Functions

When using `objectStorageModule`, you must provide an object with the following functions. The `key` is the full path of the file, e.g. `en/docs/diagram.png`.

| Function | Description | Returns | Required |
| :-- | :-- | :-- | :-- |
| `put(target, key, data, contentType)` | Save a file, replacing the existing one. |  | ✅ |
| `get(target, key)` | Read a file. | A `Buffer`, or `null` if it doesn't exist. | ✅ |
| `remove(target, key)` | Delete a file. Must not fail if it doesn't exist. |  | ✅ |
| `copy(target, fromKey, toKey)` | Copy a file. Used when a file is moved or renamed. | `true`, or `false` if it doesn't exist. | ✅ |
| `presign(target, options)` | Create a temporary download link. The options are `key`, `expiresInSeconds`, `contentType` and `downloadAs`. | The address, or `null` if not possible. |  |
{.table-leading-col}

> [!TIP]
> Add a prop named `pathPrefix` to let the administrator choose a folder inside the bucket. It's already handled for you.

## Module Methods

When **not** using `objectStorageModule`, your `storage.ts` file must export an object by default, with the following methods:

| Method | Description | Required |
| :-- | :-- | :-- |
| `putAsset(target, ref, data)` | Save an asset, replacing the existing one. `data` is a `Buffer`. | ✅ |
| `getAsset(target, ref)` | Return the contents of an asset as a `Buffer`, or `null` if it doesn't exist. | ✅ |
| `deleteAsset(target, ref)` | Delete an asset. Must not fail if it doesn't exist. | ✅ |
| `moveAsset(target, ref, previous)` | An asset was moved or renamed. | ✅ |
| `putPage(target, ref, page)` | Save a copy of a page, replacing the existing one. | ✅ |
| `deletePage(target, ref)` | Delete the copy of a page. Must not fail if it doesn't exist. | ✅ |
| `movePage(target, ref, previous)` | A page was moved. | ✅ |
| `canStore(target, ref)` | Return `false` if content in the locale `ref.locale` can't be stored. |  |
| `presignAsset(target, ref, options)` | Return a temporary download link, or `null` if not possible. The options are `expiresInSeconds`, `contentType` and `downloadAs`. |  |
{.table-leading-col}

> [!TIP] TypeScript
> Plain JavaScript is valid in a `.ts` file, so using types is optional. If you use them, features that need to be compiled, such as `enum`, are not supported.

### Target

The `target` object is the configuration of your module for a site:

| Property | Description |
| :-- | :-- |
| id | The ID of the target. |
| siteId | The ID of the site. |
| title | The name of the target. |
| config | The values of your props. |
| contentTypes.activeTypes | The content types enabled by the administrator. |
{.table-leading-col}

### Assets and pages

The `ref` object tells you which asset or page it is. When something is moved, `ref` is the **new** location and `previous` is the old one.

| Object | Properties |
| :-- | :-- |
| ref *(asset)* | `id`, `siteId`, `locale`, `folderPath`, `fileName`, `fileSize` and `kind` *(`image`, `document` or `other`)* |
| previous *(asset)* | `locale`, `folderPath` and `fileName` |
| ref *(page)* | `id`, `siteId`, `locale`, `path` and `contentType` |
| previous *(page)* | `locale` and `path` |
| page | `title`, `description`, `editor`, `tags`, `isPublished`, `createdAt`, `updatedAt` and `content` |
{.table-leading-col}

## Handling Errors

If something goes wrong, throw an error with a clear message. It's shown to the administrator on the storage page.

- If an **asset** can't be saved, the upload fails.
- If a **page** can't be saved, the user isn't affected. Pages are always kept in the database, your module only has a copy.

> [!CAUTION]
> Your module may be the **only** place where an asset is stored:
> - **DO NOT** ignore an error when saving an asset, otherwise the file is lost.
> - **ONLY** return `null` from `getAsset` when the file really doesn't exist. Throw an error if the service can't be reached.

## Helpers

These helpers can be imported in your module, e.g. to store files by path without using `objectStorageModule`:

| Helper | Import from | Description |
| :-- | :-- | :-- |
| `assetRelPath(target, ref)` | `../../../helpers/storageFiles.ts` | The path to store an asset at, e.g. `en/docs/diagram.png`, or `null` if its locale isn't stored. |
| `pageRelPath(target, ref)` | `../../../helpers/storageFiles.ts` | The path to store a page at, e.g. `en/docs/hello.md`, or `null` if its locale isn't stored. |
| `serializePage(ref, page)` | `../../../helpers/storageFiles.ts` | The contents of a page as a text file, including its title, tags and other info. |
| `resolveStorageHost(host, policy)` | `../../../helpers/storageNetwork.ts` | Checks that the wiki is allowed to connect to a server. See below. |
{.table-leading-col}

### Custom server address

If the administrator can enter the address of the server, check that the wiki is allowed to connect to it before sending a request. This prevents access to private servers on your network, unless allowed under **Administration** :la:arrow-right: **[Security](/admin/security)**.

```js
import { resolveStorageHost } from '../../../helpers/storageNetwork.ts'

// Throws an error if not allowed
const { hostname } = new URL(target.config.serverUrl)
await resolveStorageHost(hostname, WIKI.models.security.storagePolicy())
```

This isn't needed if the address is fixed, like in the base templates above.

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
      - ./acme:/wiki/backend/modules/storage/acme:ro
```
::

::block-tab{label="Host" header="2"}
Copy the directory of your module to `backend/modules/storage`, inside the directory where Wiki.js is installed.

> [!NOTE]
> Make sure your module is still there after upgrading Wiki.js. Copy it again if it isn't.
::
:::

> [!IMPORTANT]
> If you're running multiple replicas, the module must be installed on **all** of them.

> [!WARNING]
> Before removing your module, make sure that no asset is stored **only** on it. These files would no longer be available. The settings of the module are also deleted, on all sites, the next time the wiki starts.

