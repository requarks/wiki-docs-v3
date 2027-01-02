---
title: SCIM Provisioning
description: Let an identity provider create and deactivate accounts
published: true
date: '2027-01-02T01:30:52.364Z'
tags:
  - admin
editor: markdown
dateCreated: '2026-09-20T06:36:16.971Z'
---

# Overview

**System for Cross-domain Identity Management** (SCIM) provides a common interface for an identity provider to create and deactivate accounts. This reduces the complexity of user management by keeping the state of users in sync with the identity provider.

Wiki.js implements the [SCIM 2.0 specification](https://scim.cloud/) for users and groups.

SCIM only manages accounts. It doesn't let users log in. You also need an [authentication strategy](/admin/auth), such as [OIDC](/admin/auth/oidc), connected to the same identity provider.

SCIM provisioning is disabled by default. Only users with the `manage:system` permission can change these settings. They apply to all sites.

## SCIM Provisioners

Some popular providers that can act as a SCIM provisioner:

| Identity Provider | Notes |
| :-- | :-- |
| Authentik | Using the built-in SCIM provider |
| JumpCloud | Using **Identity Management** on a custom SCIM app |
| Keycloak | Using the `scim-for-keycloak` extension |
| Microsoft Entra ID | Under **Enterprise application** :la:arrow-right: **Provisioning** |
| Okta | Using the **SCIM 2.0** app integration |
| OneLogin | Using the **SCIM Provisioner** with SAML |
| Ping Identity | Using **PingOne** / **PingFederate** |
{.table-leading-col}

# Setup

> [!IMPORTANT]
> Both the **SCIM Provisioning** and the **REST API** must be enabled for the endpoint to work. The **REST API** can be enabled under the **Administration Area** :la:arrow-right: **API Access**.

## Enable Provisioning

::block-steps
1. In the **Administration Area** :la:arrow-right: **SCIM Provisioning** page, review the [configuration](#configuration).
2. If you made any change, click **Apply**.
3. Click the **Activate** button in the top-right corner of the page.
::

All changes take effect immediately, without a server restart. Click **Deactivate** to turn off the endpoint.

## Create an API Key

The identity provider needs an API key with the `manage:scim` permission:

::block-steps
1. Create a [group](/admin/groups) with only the `manage:scim` permission. Don't add any user to it.
2. In the **Administration Area** :la:arrow-right: **API Access** page, make sure the API is enabled.
3. [Create an API key](/dev/api#create-api-key) and select the group you just created.
::

> [!WARNING]
> Provisioning stops working when the key expires. Make sure to replace it before then.

> [!NOTE]
> [Personal access tokens](/guide/profile#personal-access-tokens) can't be used for SCIM.

## Configure the Identity Provider

The name of these settings is different for each identity provider:

| Setting | Value |
| :-- | :-- |
| Tenant URL, Base URL or SCIM endpoint | The **Tenant URL** displayed on the **SCIM Provisioning** page, e.g. `https://wiki.example.com/_scim/v2` |
| Secret token, API token or bearer token | The API key you just created |
| Unique identifier for users | `userName` |
{.table-leading-col}

If the identity provider asks for the full `Authorization` header instead of a token, use:

```yaml
Authorization: Bearer eyJhbGciOi...
```

Most identity providers have a button to test the connection. The result is displayed in the [Status](#status) section. Try with a few users and a group before assigning everyone.

# Configuration

| Parameter | Description | Default |
| :-- | :-- | :-- |
| When the directory deletes a user | What to do with the account. See [Remove a User](#remove-a-user) below. | **Deactivate the account** |
| Email address comes from | Which attribute contains the email address of the user. Select `userName` if users login to the identity provider with their email address. Otherwise, select `emails[]`. | `userName` |
| Let the directory create groups | Whether new groups can be created. When disabled, the identity provider can only manage the members of groups that already exist in the wiki. | :white_check_mark: |
{.table-leading-col}

> [!IMPORTANT]
> Every account needs an email address. It must be the same as the one sent by your [authentication strategy](/admin/auth), as this is how the user is matched to their account when they login.

## Access

| Parameter | Description | Default |
| :-- | :-- | :-- |
| Rate limit requests | Limit how many requests can be made from the same IP address. | :white_check_mark: |
| Requests allowed | How many requests can be made during the **Window**. The first sync sends many requests, so don't set it too low. | `600` |
| Window | How long requests are counted for before starting over. | `1m` |
| Ban duration | How long requests are refused once the limit is exceeded. | `1m` |
| Allowed IP ranges | Only accept requests from these addresses, one per line. Both single addresses and CIDR ranges are accepted. Leave empty to accept any address. | |
{.table-leading-col}

Durations are written as a number followed by `s` (seconds), `m` (minutes), `h` (hours) or `d` (days), e.g. `30s` or `5m`.

```text title="Allowed IP ranges"
203.0.113.4
203.0.113.0/24
2001:db8::/32
```

> [!WARNING]
> If your wiki is behind a reverse proxy, select the option that matches your setup under **Administration Area** :la:arrow-right: **Security** :la:arrow-right: [**Reverse Proxy**](/admin/security#reverse-proxy) first. Otherwise, all requests appear to come from the proxy and the allowed IP ranges will not match.

## Status

This section shows how many users and groups are managed by the directory, as well as the last request received and its result.

If you run [multiple instances](/admin/instances), only the last request received by the instance you're connected to is displayed. It's empty after a restart.

# Users

The following attributes are used:

| SCIM Attribute | Wiki.js |
| :-- | :-- |
| `userName` or `emails` | Email address, depending on the **Email address comes from** option. |
| `displayName` | Name. If missing, `name.formatted` is used, then `name.givenName` and `name.familyName` together. |
| `active` | Whether the account is active. |
| `title` | Job title |
| `timezone` | Timezone |
| `externalId` | The ID of the user in the identity provider. |
{.table-leading-col}

> [!IMPORTANT]
> Remove all other attributes from the attribute mapping of your identity provider, e.g. phone number, address or department. Otherwise, an update that includes one of them can be refused, along with the other changes sent in the same request.

New accounts don't have a password and no welcome email is sent.

> [!NOTE]
> A new account isn't part of any group and [can't view anything](/admin/permissions). Make sure your identity provider also sends [groups](#groups), or that your authentication strategy assigns them using [Map Groups](/admin/auth/oidc#group-mapping).

## Existing Accounts

Accounts that already exist in the wiki are matched by email address. The first time the identity provider updates one, it becomes managed by the directory.

These accounts are marked with a **Managed by the directory** icon in the list of users.

## Remove a User

Most identity providers **deactivate** a user when they are unassigned or disabled. The user is logged out everywhere and can't login anymore. They stay in their groups and can be activated again at any time.

Some also **delete** the user later on. What happens next depends on the **When the directory deletes a user** option:

| Option | Description |
| :-- | :-- |
| Deactivate the account | The user is logged out everywhere, removed from all groups and can't login anymore. Their name stays on the pages they wrote. |
| Delete the account | The account is permanently deleted. The pages and versions they wrote no longer have an author. |
{.table-leading-col}

> [!CAUTION]
> Deleting an account can't be undone. Keep the **Deactivate the account** option unless you have a specific reason not to.

Accounts that are not managed by the directory can't be deleted by the identity provider.

# Groups

The identity provider can create groups, rename them and manage their members. What a group is allowed to do is always set in the wiki, under **Administration Area** :la:arrow-right: [**Groups**](/admin/groups).

> [!WARNING]
> A group created by the identity provider starts with the same default page rule as any new group. Its members **can view all pages and assets, on all sites**. Change its [page rules](/admin/permissions#page-rules) if this is not what you want, or turn off **Let the directory create groups** and create the groups yourself first.

- To use a group that already exists in the wiki, it must have the same name in the identity provider. Members you added yourself may be removed by the next sync.
- Groups inside other groups are not supported. Only send groups that directly contain users.
- Only groups managed by the directory can be deleted by the identity provider. They are marked with an icon in the list of groups.
- The built-in groups can't be renamed or deleted.

> [!TIP]
> Use either SCIM or the [Map Groups](/admin/auth/oidc#group-mapping) option of your authentication strategy to manage groups, but not both. Otherwise, one could undo the changes made by the other.

# Protected Accounts and Groups

The identity provider can't be used to take control of the wiki. With a key that only has the `manage:scim` permission, the following changes are refused:

- Any change to a user who has the `manage:system` permission.
- Changing the email address of a user who has any of the other [elevated admin permissions](/admin/permissions#user-management-matrix), activating or deactivating their account, or deleting it.
- Any change to a group that has an elevated admin permission, including its members.

Manage these users and groups from the wiki instead.

> [!CAUTION]
> Never use a key with the `manage:system` permission for SCIM. None of these protections would apply.

# Troubleshooting

Look at the last request in the [Status](#status) section, or at the provisioning logs of your identity provider.

| Error | Solution |
| :-- | :-- |
| `400` *... is not an email address* | Change the **Email address comes from** option, or send the email address in the `userName` attribute. |
| `400` *The path ... cannot be patched* | Remove this attribute from the attribute mapping of your identity provider. See [Users](#users). |
| `400` *No user with id ...* | The group contains a user that is no longer in the wiki, or another group. |
| `401` | The API key is missing, expired or revoked, or the **REST API** is disabled. |
| `403` *This address is not allowed ...* | Add the address of your identity provider to the **Allowed IP ranges**. |
| `403` *This endpoint requires the manage:scim permission* | Add the `manage:scim` permission to the group used by the API key. |
| `403` *This wiki does not accept groups ...* | Create the group in the wiki first, or turn on **Let the directory create groups**. |
| `403` for a specific user or group | See [Protected Accounts and Groups](#protected-accounts-and-groups). |
| `404` *SCIM provisioning is not enabled* | Click **Activate** on the **SCIM Provisioning** page. |
| `409` | There is already a user with the same email address, or a group with the same name. |
| `429` | Too many requests. Increase the number of **Requests allowed**. |
| `503` | The site at this address is in [maintenance mode](/admin/general#maintenance-mode). |
{.table-leading-col}

> [!NOTE]
> Requests refused because of their address, the rate limit, a missing API key or a missing permission are not displayed in the **Status** section. Look at the logs of your identity provider for these.

All changes made by the identity provider are recorded in the [audit log](/admin/audit).

