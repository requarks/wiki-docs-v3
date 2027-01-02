---
title: Notifications
description: How notifications are kept and emailed on your wiki instance
published: true
date: '2027-01-02T02:15:49.503Z'
tags:
  - admin
editor: markdown
dateCreated: '2027-01-02T02:15:10.472Z'
---

# Overview

The **Notifications** page of the **Administration Area** lets you choose which notifications can be sent, how they are emailed and how long they are kept. It also shows whether emails are being sent properly.

These settings apply to all sites. To turn off notifications for a single site, use the **Allow Notifications** option on its [General](/admin/general#features) page instead.

Users receive notifications in their [inbox](/guide/inbox) and by email. They choose what they want to receive in their [profile](/guide/profile#notifications).

> [!IMPORTANT]
> - Changes only apply once you click the **Apply** button.
> - Emails are only sent if a [mail server](/admin/mail) is configured. Otherwise, users only receive notifications in their inbox.

# Settings

| Setting | Description | Default |
| :-- | :-- | :-- |
| Email Delay | How long to wait before emailing a notification. Enter a number followed by `s` *(seconds)*, `m` *(minutes)* or `h` *(hours)*, up to `1h`. | `3m` |
| Retention | How many days notifications are kept, whether they are read or not. From `1` to `3650`. Older ones are deleted once a day. | `60` days |
| Mail Batch Size | How many people can be emailed at a time, from `1` to `1000`. Use a lower number if your mail server limits how many emails can be sent at once. | `100` |
{.table-leading-col}

## How Emails Are Grouped

To avoid sending too many emails:

- All notifications waiting to be sent to a user are grouped in a single email. Users active on several sites receive one email per site.
- If a page changes several times during the **Email Delay**, the user is only notified once.
- Once a user was emailed about a page, no other email is sent about the same kind of activity on it until they read the notification or open the page.

Use a longer **Email Delay** to send fewer emails, or a shorter one to notify users faster.

# Categories

Choose how the notifications of each category can be sent:

| Category | Notifications |
| :-- | :-- |
| Pages you watch | Changes to watched pages |
| Discussions | Comments on watched pages, replies, mentions and feedback status changes |
| Reviews | Edit suggestions to review, [lifecycle rules](/guide/page-properties#lifecycle-rules) of owned pages and data rooms about to expire |
| Everything on the wiki | New and deleted pages |
{.table-leading-col}

| Option | Description |
| :-- | :-- |
| **Off** | No notifications are sent. The category is hidden from user profiles. |
| **In-App Only** | Notifications are only sent to the inbox. Users can't select email for this category. Emails waiting to be sent are canceled. |
| **In-App + Email** | Users can choose to receive notifications in their inbox, by email or both. This is the default for all categories. |
{.table-leading-col}

> [!NOTE]
> - This only sets what users are allowed to receive. For example, the notifications for new and deleted pages stay off until a user turns them on in their profile.
> - The choices made by users are kept. They apply again if you turn a category back on.

# Status

This section shows how well notifications are being sent:

| Status | Description |
| :-- | :-- |
| Outgoing Mail | Whether a mail server is configured. Click **Configure** to open the [Mail](/admin/mail) page. |
| Backlog | The number of recent events, e.g. a page edit or a comment, for which notifications haven't been created yet. It should be at or near `0`. If it keeps growing, notifications are falling behind. |
| Emails | The number of notifications waiting to be emailed, and those sent or failed in the last 24 hours. An email can include several notifications, which are all counted. |
{.table-leading-col}

If an email can't be sent, it's tried again after 10 minutes. It's marked as **Failed** after 3 attempts. The error is written to the server logs.

Click the <kbd>:la:redo-alt:</kbd> button in the top-right corner to refresh these numbers. This also discards any changes you haven't applied.

## Warnings

A warning is displayed at the bottom if there is a problem with the links included in emails:

| Problem | Solution |
| :-- | :-- |
| A site uses the wildcard hostname (`*`) and no **Default Base URL** is set. Notification emails are **not sent** for this site. | Set a **Default Base URL** on the [Mail](/admin/mail#configuration) page, or give the site its own [hostname](/admin/sites). |
| The **Default Base URL** starts with `http://`. The unsubscribe button of some mail apps, such as Gmail, doesn't work. | Use an `https://` address instead. |

# Why Is a User Not Notified?

Check the following:

- The category isn't set to **Off**, or to **In-App Only** if they expect an email.
- **Allow Notifications** is turned on for the site.
- The notification is turned on in their profile. Users can also turn off emails from the unsubscribe link in any notification email.
- They have access to the page.
- Their account is active. Emails also require a verified account.

Users are never notified of their own actions.

# Permissions

Only users with the `manage:system` permission can access this page. See [Permissions](/admin/permissions).

