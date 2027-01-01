---
title: Webhooks
description: Manage webhooks to external services
published: true
date: '2027-01-01T20:57:40.046Z'
tags: []
editor: markdown
dateCreated: '2026-08-17T07:16:25.873Z'
---

# Overview

Webhooks are endpoints to be called upon specific events. This is useful for automation with external services.

For example, you may want an API to be notified when a new page is created or updated.

# New Webhook

To create a new webhook, click the **New Webhook** button in the top-right corner of the page.

::block-gallery{thumbnailSize="640" fit="contain" unlockAspectRatio="true"}
![admin-webhook-new.png](/admin/images/admin-webhook-new.png)
::

| Property | Description |
| :-- | :-- |
| Name | Name of the webhook |
| Events | Select one or more events that should trigger this webhook. Refer to the [Events](#events) section below for details. |
| URL | The remote endpoint URL to call when this webhook is triggered |
| Include Metadata | Should the payload include metadata such as title, description, author, etc. Refer to [Event Data](#event-data) for details. |
| Include Content | Should the payload include content (e.g. the full page source). Refer to [Event Data](#event-data) for details. Make sure that your remote endpoint can accept large payloads! |
| Accept untrusted SSL certificates | It is recommended that you leave this off for proper security. |
| Authentication Header | *(optional)* The value of the `Authorization` header to send along the request. |
{.table-leading-col}

> [!IMPORTANT]
> Only public addresses can be reached by default. To call an endpoint on a private network or on the wiki server itself, allow it under **Administration Area** :la:arrow-right: **Security** :la:arrow-right: **Outbound Access**.

# Manage Webhooks

| State | Description |
| :-- | :-- |
| **Pending** | No event has triggered this webhook yet, or its URL, events or authentication header were changed since. |
| **Healthy** | The last call to the endpoint was successful. |
| **Failed** | The last call to the endpoint failed. Click the **Edit** button to see the error. |
{.table-leading-col}

- Click the **Edit** button next to the desired webhook to edit its configuration.
- Click the **Delete** button next to the desired webhook to permanently delete it. You'll be prompted to confirm before deletion.

# Events

| Event | Triggered when |
| :-- | :-- |
| `page:create` | A page is created, or a deleted page is restored. |
| `page:edit` | A page is updated. |
| `page:rename` | A page is renamed or moved. |
| `page:delete` | A page is deleted. |
| `folder:create` | A folder is created. |
| `folder:rename` | A folder is renamed or moved. |
| `folder:delete` | A folder is deleted. |
| `asset:upload` | A new asset is uploaded. |
| `asset:edit` | The file of an existing asset is replaced or edited. |
| `asset:rename` | An asset is renamed or moved. |
| `asset:delete` | An asset is deleted. |
| `comment:new` | A comment or a reply is posted. |
| `comment:edit` | A comment is edited. |
| `comment:delete` | A comment is deleted. |
| `submission:new` | A new edit suggestion is submitted. |
| `submission:edit` | A pending edit suggestion is updated by its author. |
| `submission:approve` | An edit suggestion is approved. A `page:edit` event is also sent for the page. |
| `submission:reject` | An edit suggestion is rejected. |
| `user:join` | A user account is created, either by an administrator, by registering or on the first login from an external provider. |
| `user:login` | A user logs in. |
| `user:logout` | A user logs out. |
{.table-leading-col}

> [!NOTE]
> - Renaming or moving a folder only sends `folder:rename`. No event is sent for the pages and assets inside it.
> - Deleting a folder sends `folder:delete`, as well as `page:delete` and `asset:delete` for every page and asset inside it. No event is sent for its subfolders.

# Payload

Events are sent as a `POST` request with a JSON body:

```json title="JSON"
{
  "event": "page:create",
  "sentAt": "2027-01-01T12:00:00.000Z",
  "instance": "V1StGXR8_Z",
  "data": {
    "id": "7f3c1a52-4c0e-4d8b-9a67-2b1f0c5e8d34",
    "path": "guides/getting-started",
    "locale": "en",
    "siteId": "c2a9e6b0-15d7-4f3a-8e21-6d4b7c90fa12",
    "authorId": "e81b4d7f-93a6-4c25-b0de-5f7a2c1638b9",
    "metadata": {
      "title": "Getting Started",
      "description": "First steps with the wiki",
      "editor": "markdown"
    }
  }
}
```

| Property | Description |
| :-- | :-- |
| `event` | The event that triggered the webhook. |
| `sentAt` | When the request was sent, in UTC. A retry has a new value. |
| `instance` | The ID of the Wiki.js instance the event comes from. |
| `data` | The details of the event. See [Event Data](#event-data) below. |
{.table-leading-col}

The endpoint must answer with a `2xx` status code within 15 seconds. Redirects are not followed. When a call fails, it is tried again up to 2 times by default.

## Event Data

The `data` object contains the following properties. `metadata` is only sent when **Include Metadata** is enabled, and `content` when **Include Content** is enabled.

| Event | Properties | Metadata | Content |
| :-- | :-- | :-- | :-- |
| `page:create` | `id`, `path`, `locale`, `siteId`, `authorId` | `title`, `description`, `editor` | The page source |
| `page:edit` | `id`, `path`, `locale`, `siteId`, `authorId` | `title`, `description` | The page source, even if only other properties were changed |
| `page:rename` | `id`, `path`, `previousPath`, `locale`, `siteId`, `authorId` | | |
| `page:delete` | `id`, `path`, `locale`, `siteId`, `authorId` | | |
| `folder:create` | `id`, `siteId`, `locale`, `path` | `title` | |
| `folder:rename` | `id`, `siteId`, `locale`, `path`, `previousLocale`, `previousPath` | `title`, `previousTitle` | |
| `folder:delete` | `id`, `siteId`, `locale`, `path` | `title` | |
| `asset:upload` | `id`, `fileName`, `folderPath`, `siteId`, `authorId` | `fileSize`, `mimeType`, `kind` | |
| `asset:edit` | `id`, `fileName`, `folderPath`, `siteId`, `authorId` | `fileSize`, `mimeType`, `kind` | |
| `asset:rename` | `id`, `fileName`, `previousFileName`, `folderPath`, `previousFolderPath`, `locale`, `previousLocale`, `siteId` | | |
| `asset:delete` | `id`, `fileName`, `folderPath`, `siteId` | | |
| `comment:new` | `id`, `parentId`, `pageId`, `recordId`, `path`, `locale`, `siteId`, `authorId` | `authorName`, `authorEmail`, `authorIP`, `isGuest`, `pageTitle` | The comment |
| `comment:edit` | `id`, `parentId`, `pageId`, `recordId`, `path`, `locale`, `siteId`, `authorId`, `actorId` | `authorName`, `authorEmail`, `authorIP`, `isGuest` | The updated comment |
| `comment:delete` | `id`, `parentId`, `pageId`, `recordId`, `path`, `locale`, `siteId`, `authorId`, `actorId`, `keptForReplies`, `repliesDeleted` | `authorEmail`, `authorIP`, `isGuest` | |
| `submission:new` | `id`, `pageId`, `path`, `locale`, `siteId`, `authorId` | `pageTitle`, `authorName`, `authorEmail`, `isGuest` | The suggested page source |
| `submission:edit` | `id`, `pageId`, `path`, `locale`, `siteId`, `authorId` | `pageTitle`, `authorName`, `authorEmail`, `isGuest` | The suggested page source |
| `submission:approve` | `id`, `pageId`, `path`, `locale`, `siteId`, `authorId`, `reviewerId`, `isModified` | `pageTitle`, `authorName`, `authorEmail`, `isGuest` | The page source, as approved |
| `submission:reject` | `id`, `pageId`, `path`, `locale`, `siteId`, `authorId`, `reviewerId` | `pageTitle`, `authorName`, `authorEmail`, `isGuest` | The suggested page source |
| `user:join` | `userId` | `name`, `email` | |
| `user:login` | `userId`, `strategyId`, `ip` | `name`, `email` | |
| `user:logout` | `userId`, `ip` | `name`, `email` | |
{.table-leading-col}

> [!WARNING]
> Page events are sent for every page, including unpublished and password-protected ones. Only enable **Include Content** for endpoints you trust with the source of all your pages.

Some properties need more explanation:

| Property | Description |
| :-- | :-- |
| `authorId` | For pages and assets, the user who made the change. For comments and edit suggestions, the user who wrote it, or `null` for a guest. |
| `actorId` | The user who edited or deleted the comment, who may not be its author. |
| `authorEmail` | Only set for guests. Use `authorId` to identify a user. |
| `parentId` | The comment being replied to, or `null` if it is not a reply. |
| `recordId` | The record the comment is about, when it was posted on a record of a base. |
| `keptForReplies` | Whether the comment was replaced by a placeholder because it has replies. |
| `repliesDeleted` | How many replies were deleted along with the comment. |
| `isModified` | Whether the reviewer changed the suggestion before approving it. |
| `kind` | The type of asset: `image`, `document` or `other`. |
{.table-leading-col}
