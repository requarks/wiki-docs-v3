---
title: Authentication Modules
description: Write your own custom authentication module
published: true
date: '2027-01-01T20:22:56.223Z'
tags:
  - dev
editor: markdown
dateCreated: '2026-08-24T00:15:36.132Z'
---

# Overview

Write your own authentication module to let users login with a service that isn't included with Wiki.js.

An authentication module is made of a YAML file that describes the settings, and a TypeScript file that contains the login logic.

> [!TIP]
> If your service supports **OpenID Connect**, **OAuth2**, **SAML** or **LDAP**, you don't need to write a module. Use the built-in ones instead. See [Authentication](/admin/auth).

# Getting Started

There are 2 types of authentication modules:

- **Redirect**: The user is sent to the login page of the service, then back to the wiki.
- **Form**: The user enters a username and password in the wiki, which your module checks with the service.

::block-steps
1. Clone the [repository](https://github.com/requarks/wiki)
    > [!IMPORTANT] Requirements
    > Open the project inside the [devcontainer](/dev), so that you have a running wiki to test your module with.
2. Open the `backend/modules/authentication` directory.
3. Create a new directory named after your module, e.g. `acme`. Use lowercase letters, digits and dashes only.
4. Inside this new directory, create 2 files named `definition.yml` and `authentication.ts`.
5. Use one of the base templates below to write your module.
6. Restart the wiki. Modules are only loaded on startup, so you must do so after every change.
7. Go to **Administration** :la:arrow-right: **[Authentication](/admin/auth)** and add a new strategy using your module. Enable **Registration** if users without an account should be able to login.
8. Go to **Administration** :la:arrow-right: **[Login](/admin/login)** and make the strategy visible on the login screen of your site.
::

# Base Templates

## Redirect

This example uses the standard OAuth2 flow. Adjust the addresses and the user info fields to match your service.

:::block-tabs
::block-tab{label="definition.yml"}
```yaml title=definition.yml
title: Acme
description: Sign in with an Acme account.
icon: /_assets/icons/ultraviolet-plugin.svg
isAvailable: true
useForm: false
props:
  clientId:
    type: String
    title: Client ID
    hint: The ID of the application you registered with Acme.
    icon: key
    order: 1
  clientSecret:
    type: String
    title: Client Secret
    hint: The secret of the same application.
    sensitive: true
    icon: password
    order: 2
refs:
  callbackUrl:
    title: Callback URL
    hint: Enter this URL in the settings of your Acme application.
    icon: back
    value: '{host}/_api/auth/{id}/callback'
```
::

::block-tab{label="authentication.ts"}
```js title=authentication.ts
import { createHash } from 'node:crypto'

const SERVER_URL = 'https://login.acme.example'

export default class AcmeAuthentication {
  constructor(strategyId, conf) {
    this.strategyId = strategyId
    this.conf = conf
  }

  // Step 1: Where to send the user to login
  authorizationUrl({ redirectUri, state, codeVerifier }) {
    if (!this.conf.clientId || !this.conf.clientSecret) {
      throw new Error('ERR_STRATEGY_MISCONFIGURED')
    }
    const params = new URLSearchParams({
      response_type: 'code',
      client_id: this.conf.clientId,
      redirect_uri: redirectUri,
      scope: 'profile email',
      state,
      code_challenge: createHash('sha256').update(codeVerifier).digest('base64url'),
      code_challenge_method: 'S256'
    })
    return `${SERVER_URL}/authorize?${params}`
  }

  // Step 2: The user is back, find out who they are
  async profile({ redirectUri, codeVerifier, code }) {
    if (!code) {
      throw new Error('ERR_NO_AUTHORIZATION_CODE')
    }

    // Exchange the code for an access token
    const token = await fetchJson(`${SERVER_URL}/token`, {
      method: 'POST',
      body: new URLSearchParams({
        grant_type: 'authorization_code',
        client_id: this.conf.clientId,
        client_secret: this.conf.clientSecret,
        redirect_uri: redirectUri,
        code_verifier: codeVerifier,
        code
      })
    })

    // Fetch the user info
    const user = await fetchJson(`${SERVER_URL}/userinfo`, {
      headers: { Authorization: `Bearer ${token.access_token}` }
    })

    // Never accept an email address that wasn't verified by the provider
    if (!user.email || !user.email_verified) {
      throw new Error('ERR_NO_VERIFIED_EMAIL_FROM_PROVIDER')
    }

    return {
      id: String(user.id),
      email: user.email,
      name: user.name,
      picture: user.avatar_url
    }
  }
}

async function fetchJson(url, options) {
  const resp = await fetch(url, { ...options, signal: AbortSignal.timeout(10000) }).catch(() => null)
  if (!resp?.ok) {
    throw new Error('ERR_PROVIDER_REQUEST_FAILED')
  }
  return resp.json()
}
```
::
:::

## Form

This example sends the username and password to an API, which answers with the user info.

:::block-tabs
::block-tab{label="definition.yml"}
```yaml title=definition.yml
title: Acme Directory
description: Sign in with an Acme username and password.
icon: /_assets/icons/ultraviolet-plugin.svg
isAvailable: true
useForm: true
usernameType: username
props:
  apiKey:
    type: String
    title: API Key
    hint: The key used by the wiki to connect to the Acme API.
    sensitive: true
    icon: key
    order: 1
```
::

::block-tab{label="authentication.ts"}
```js title=authentication.ts
const SERVER_URL = 'https://login.acme.example'

export default class AcmeDirectoryAuthentication {
  constructor(strategyId, conf) {
    this.strategyId = strategyId
    this.conf = conf
  }

  // Check the username and password entered by the user
  async profile({ username, password }) {
    if (!this.conf.apiKey) {
      throw new Error('ERR_STRATEGY_MISCONFIGURED')
    }
    if (!username || !password) {
      throw new Error('ERR_LOGIN_FAILED')
    }

    const resp = await fetch(`${SERVER_URL}/verify`, {
      method: 'POST',
      headers: {
        Authorization: `Bearer ${this.conf.apiKey}`,
        'Content-Type': 'application/json'
      },
      body: JSON.stringify({ username, password }),
      signal: AbortSignal.timeout(10000)
    }).catch(() => null)

    // Wrong username or password
    if (resp?.status === 401) {
      throw new Error('ERR_LOGIN_FAILED')
    }
    // Anything else that went wrong
    if (!resp?.ok) {
      throw new Error('ERR_PROVIDER_REQUEST_FAILED')
    }

    const user = await resp.json()
    return {
      id: String(user.id),
      email: user.email,
      name: user.name,
      groups: user.groups
    }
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
| title | The human readable name, shown in the administration area. | `Acme` |
| description | A short description of the service. | `Sign in with an Acme account.` |
| icon | The address of the icon to display. | `/_assets/icons/ultraviolet-plugin.svg` |
| isAvailable | Must be `true`, otherwise the module can't be used. | `true` |
| useForm | Whether the user enters a username and password in the wiki (`true`) or is redirected to the service (`false`). | `false` |
| usernameType | **For form modules only**, what the user must enter: `email` or `username`. | `username` |
| postCallback | Set to `true` if the service sends the user back using a form POST instead of a link. Requires HTTPS. **Omit if not needed.** | `true` |
| props | The settings an administrator can change. Use `{}` if there are none. **[See reference below](#props).** |  |
| refs | The values an administrator needs to copy to the service. **[See reference below](#refs).** |  |
{.table-leading-col}

> [!CAUTION]
> A missing or invalid `definition.yml` file, or one without `props`, can prevent **other** authentication modules from loading. Always test your module before installing it on a live wiki.

### Props

Each entry under `props` is a field in the administration area. The key must be in camelCase, e.g. `clientId`.

| Attribute | Description | Example Value |
| :-- | :-- | :-- |
| type | The type of the field: `String`, `Number` or `Boolean`. | `String` |
| title | The human readable name of the field. | `Client ID` |
| hint | A short helper text. | `As shown in the Acme dashboard.` |
| default | The default value. | `abc` |
| sensitive | Set to `true` for passwords and secret keys, to hide the value. | `true` |
| enum | A list of values to choose from. **Omit if not needed.** | `['eu', 'us']` |
| enumDisplay | How to display the `enum` values: `select` (default) or `buttons`. | `buttons` |
| multiline | Set to `true` to display a large text box, e.g. for a certificate. | `true` |
| min | **For number fields only**, the lowest accepted value. | `1` |
| if | Only display the field when another field has a specific value. | `[{ key: 'mapGroups', eq: true }]` |
| icon | Icon key matching one of the bundled `ultraviolet-*` icons. | `key` |
| order | The position of the field in the form, from lowest to highest. | `1` |
{.table-leading-col}

To display a different text than the value in an `enum`, add a label after a `|` character:

```yaml
enum:
  - eu|Europe
  - us|United States
```

The values are available in your class as `this.conf`, e.g. `this.conf.clientId`.

> [!IMPORTANT]
> - The wiki doesn't check that a field is filled in. Your module must do it and throw `ERR_STRATEGY_MISCONFIGURED`.
> - If you add a new prop later, its value is `undefined` until the administrator saves the strategy again.

### Refs

Each entry under `refs` is a read-only value, with a `title`, a `hint`, an `icon` and a `value`. The following is replaced in the `value`:

- `{host}`: The address of the wiki, e.g. `https://wiki.example.com`
- `{id}`: The ID of the strategy

A redirect module should always display its callback URL, which is `{host}/_api/auth/{id}/callback`.

## Class

The `authentication.ts` file must export a class by default. An instance is created for each strategy using your module, and again every time the settings are saved.

| Method | Description | Required |
| :-- | :-- | :-- |
| `constructor(strategyId, conf)` | Receives the ID of the strategy and its settings. | ✅ |
| `authorizationUrl(options)` | Returns the address to send the user to. **[See reference below](#redirect-methods).** | Redirect only |
| `profile(options)` | Returns the info of the user who is logging in. **[See reference below](#user-profile).** | ✅ |
| `logoutUrl({ returnTo })` | Returns the address to send the user to after logging out of the wiki, or `null` for none. Use it to also log the user out of the service. |  |
| `metadata({ callbackUrl })` | Returns an XML document, available at `/_api/auth/{id}/metadata`. |  |
| `init()` | Called when the strategy is loaded. |  |
| `destroy()` | Called when the strategy is unloaded, e.g. to close a connection. |  |
{.table-leading-col}

All methods, except the constructor, can be `async`.

> [!TIP] TypeScript
> Plain JavaScript is valid in a `.ts` file, so using types is optional. If you use them, features that need to be compiled, such as `enum`, are not supported.

### Redirect methods

Both `authorizationUrl` and `profile` receive these options:

| Option | Description |
| :-- | :-- |
| redirectUri | The callback URL, where the service must send the user back. |
| state | A random value that **must** be sent to the service, which returns it as is. The wiki checks it for you. |
| nonce | A random value to include in the request, for services that support it. |
| codeVerifier | The [PKCE](https://oauth.net/2/pkce/) code verifier, for services that support it. |
{.table-leading-col}

In addition, `profile` receives what the service sent back:

| Option | Description |
| :-- | :-- |
| code | The `code` query parameter. |
| currentUrl | The full address the user came back to, with all query parameters. |
| body | The form fields, when using `postCallback`. |
{.table-leading-col}

> [!NOTE]
> The user has 15 minutes to complete the login.

### Form methods

For a form module, `profile` receives these options instead:

| Option | Description |
| :-- | :-- |
| username | The username or email address entered by the user. |
| password | The password entered by the user. |
| ip | The IP address of the user. |
| siteId | The ID of the site the user is logging in to. |
{.table-leading-col}

## User Profile

The `profile` method must return an object with the info of the user:

| Property | Description | Required |
| :-- | :-- | :-- |
| id | The ID of the user in the service, as a string. Must **never** change. | ✅ |
| email | The **verified** email address of the user. | ✅ |
| name | The display name of the user. | ✅ |
| picture | The full address of the user's picture. |  |
| pictureData | The user's picture as a `Buffer`, if it can't be downloaded from an address. |  |
| handle | The handle used to mention the user, e.g. `jsmith`. |  |
| meta | Additional info: `{ location, jobTitle, pronouns }` |  |
| groups | A list of group names. The user is added to the wiki groups with the same name. Groups that don't exist are ignored. |  |
| groupsExclusive | Set to `true` to also remove the user from the groups that are not in the list. |  |
{.table-leading-col}

> [!CAUTION]
> A user is matched to an existing wiki account using the email address. If your service lets users enter any address without verifying it, someone could **take over the account of another user**, including an administrator. Always refuse an email address that isn't verified.

## Errors

To refuse a login, throw an error with one of these codes. The user sees a translated message:

| Code | When to use it |
| :-- | :-- |
| `ERR_LOGIN_FAILED` | The username or password is wrong. |
| `ERR_ACCOUNT_NOT_ALLOWED` | The user isn't allowed to login, e.g. not a member of the organization. |
| `ERR_INACTIVE_USER` | The account is disabled. |
| `ERR_NO_EMAIL_FROM_PROVIDER` | The service didn't return an email address. |
| `ERR_NO_VERIFIED_EMAIL_FROM_PROVIDER` | The email address isn't verified. |
| `ERR_NO_AUTHORIZATION_CODE` | The service didn't return a code. |
| `ERR_TOKEN_EXCHANGE_FAILED` | The service refused the code. |
| `ERR_PROVIDER_REQUEST_FAILED` | The service can't be reached or returned an error. |
| `ERR_STRATEGY_MISCONFIGURED` | A setting is missing or invalid. |
{.table-leading-col}

> [!WARNING]
> Any other error message is displayed to the user as is. Make sure it doesn't contain sensitive info.

## Debugging

Use the `strategyDebug` helper to log why a login failed:

```js
import { strategyDebug } from '../../../helpers/authDebug.ts'

// Inside a method of your class:
strategyDebug(this, `Acme responded with ${resp.status}`)
```

The messages only appear in the server logs when the **Auth Debug** flag is enabled, under **Administration** :la:arrow-right: **[Flags](/admin/flags)**.

> [!CAUTION]
> **DO NOT** log passwords, secret keys or tokens.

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
      - ./acme:/wiki/backend/modules/authentication/acme:ro
```
::

::block-tab{label="Host" header="2"}
Copy the directory of your module to `backend/modules/authentication`, inside the directory where Wiki.js is installed.

> [!NOTE]
> Make sure your module is still there after upgrading Wiki.js. Copy it again if it isn't.
::
:::

> [!IMPORTANT]
> If you're running multiple replicas, the module must be installed on **all** of them.

