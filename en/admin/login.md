---
title: Login
description: Configure the login user experience of your wiki site
published: true
date: '2027-01-02T01:06:22.092Z'
tags:
  - admin
editor: markdown
dateCreated: '2026-08-21T07:58:02.305Z'
---

# Overview

The **Login** page of the **Administration Area** is where you choose which authentication providers are displayed on the login screen, what it looks like and where users are sent after they login or logout.

These settings only apply to the site currently selected in the left sidebar. You need the `manage:sites` permission to change them.

> [!IMPORTANT]
> Click the **Apply** button in the top-right corner to save your changes. Only the background image is saved as soon as you upload it.

# Login Providers

All the strategies enabled under **Administration Area** :la:arrow-right: **Authentication** are listed here. See [Authentication](/admin/auth) to add more.

- Turn on the **Visible** option to display a provider on the login screen. Providers you add are hidden by default.
- Drag the providers using the handle on the left to change their order. Providers with a username / password form are always displayed above the others, regardless of their position.

> [!WARNING]
> Hiding a provider doesn't disable it. Anyone can still display it and use it to login. To prevent its use entirely, disable the strategy under **Administration Area** :la:arrow-right: **Authentication** instead. This affects all sites. The built-in local authentication can't be disabled, only hidden.

## Show Hidden Providers

Add `?all=1` to the address of the login screen to temporarily display all providers, for example:

```
https://wiki.company.com/login?all=1
```

This is useful to login as a local administrator, while hiding the local authentication from your users.

# User Experience

## Background Image

Upload an image to be displayed in the background of the login screen. Click **Clear** to go back to the default image.

- SVG, PNG, JPG, WebP or GIF format.
- 10 MB or less.
- 1920x1080 is the recommended size. Larger or smaller images are automatically resized and cropped to this size (unless it's a SVG or an animated image). This requires the **Sharp** [extension](/admin/extensions).

## Bypass Options

| Option | Description | Default |
| :-- | :-- | :-- |
| Bypass Login Screen | Send users directly to the first visible provider in the list, without displaying the login screen. Has no effect if the first provider uses a username / password form, such as local authentication or LDAP. | :x: |
| Bypass Unauthorized Screen | When a visitor who is not logged in tries to access a page they can't read, send them to the login screen instead of displaying an error. Users who are already logged in still see the error. | :white_check_mark: |
{.table-leading-col}

> [!TIP]
> Turn on both options to send visitors of a private wiki directly to your identity provider.

If you can no longer reach the login screen because of the **Bypass Login Screen** option, [add `?all=1`](#show-hidden-providers) to its address. It's then always displayed.

## Redirects

| Option | Description | Default |
| :-- | :-- | :-- |
| Login Redirect | Where to send users after they login. Not used the first time a user logs in. | `/` |
| First-time Login Redirect | Where to send users the first time they login, such as a welcome page. | `/` |
| Logout Redirect | Where to send users after they logout. | `/` |
{.table-leading-col}

Enter either a path on your wiki, starting with `/` *(e.g. `/welcome`)*, or a full address, starting with `https://` or `http://`.

### After Login

The first of the following that applies is used:

1. The page the user was trying to access when they were asked to login.
2. The redirect set on one of the [groups](/admin/groups) of the user.
3. The redirect set on this page.
4. The page the user was on when they clicked the login button. This is only used if the redirects above are not set or are set to `/`.
5. The home page.

### After Logout

The redirect set on one of the [groups](/admin/groups) of the user is used first, then the one set on this page.

> [!NOTE]
> If a user logged in using an [OIDC](/admin/auth/oidc) or [OAuth2](/admin/auth/oauth2) provider that has a logout URL, they are sent to the provider instead, so that they are also logged out there. For OIDC, turn on the **Return After Logout** option of the strategy to send them back to the **Logout Redirect** afterwards.

