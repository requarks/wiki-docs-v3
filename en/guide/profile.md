---
title: Profile
description: Manage your user info and settings
published: true
date: '2027-01-02T02:18:48.652Z'
tags:
  - user-guide
editor: markdown
dateCreated: '2026-08-14T07:19:08.906Z'
---

To open your profile, click your avatar in the top-right corner of the site, then click **Profile**. Use the menu on the left to switch between the pages below.

> [!IMPORTANT]
> On the **Profile** and **Notifications** pages, changes only apply once you click the **Save Changes** button.

# Profile

## My Info

> [!NOTE]
> If your profile info is managed by your organization, you can't edit these fields or your avatar. You can still change your preferences and accessibility options.

| Field | Description | Notes |
| :-- | :-- | :-- |
| Display Name | Your full name; shown when authoring content *(e.g. pages, comments, etc.)*. |  |
| Email Address | The email address used for login. | Read-only. *Cannot be edited.* |
| Handle | The unique @name people mention you by in comments. 3 to 32 letters, digits, hyphens or underscores. Leave it empty to not be mentionable. |  |
| Location | Your city and country; shown on your profile page. |  |
| Job Title | Your position in your organization; shown on your profile page. |  |
| Pronouns | Let people know which pronouns they should use when referring to you; shown on your profile page. |  |
{.table-leading-col}

## Preferences

| Field | Description | Options / Default |
| :-- | :-- | :-- |
| Timezone | Set your timezone to display local time correctly. | **Browser Timezone** or any timezone. *The default value is set by your administrator.* |
| Date Format | Set your preferred format to display dates. | **Locale Default** or a specific format, e.g. YYYY-MM-DD. *The default value is set by your administrator.* |
| Time Format | Set your preferred format to display time. | **Locale Default**, 12 hour or 24 hour. *The default value is set by your administrator.* |
| Site Appearance | Use the light or dark theme. | **Site Default** *(default)*, Light or Dark |
| Preferred Language for Communications | The language to use for emails and notifications that are not locale-specific. | **Site Default** *(default)* or any available site locale |
{.table-leading-col}

## Accessibility

| Field | Description | Options / Default |
| :-- | :-- | :-- |
| Collapse Header on Scroll | Hide the breadcrumbs and shrink the page title while scrolling down a page, for more room to read. Scroll back up to bring them back. On a phone or tablet this is always on. | **Off** *(default)* or On |
| Color Vision Deficiency | Alter the color scheme of certain UI elements to account for certain color vision deficiencies. | **None** *(default)*, Protanopia, Deuteranopia or Tritanopia |
| Content Text Size | Enlarge the text of page content. The rest of the interface keeps its size. | **Default** *(default)*, Large or Larger |
| Reduce Motion | Turn off most animations and smooth scrolling. Always on if your operating system asks for reduced motion. | **Follow System** *(default)* or On |
| Underline Links | Always underline links in page content, so they can be told apart without relying on color. | **Off** *(default)* or On |
{.table-leading-col}

> [!NOTE]
> Your wiki administrator can turn on **Collapse Header on Scroll** and **Underline Links** for everyone. You can't turn them off in that case.

# Avatar

To change your profile picture:

::block-steps
1. Click **Upload New Image** and select a JPG, PNG, WebP or GIF file.
2. Drag the picture to move it and use the slider to zoom.
3. Click **Apply**.
::

Click **Clear** to remove your current picture.

# Authentication

This page lists the authentication methods you can use to login to your account. A **2FA** badge is shown next to a method protected by Two-Factor Authentication.

## Local Authentication

Click the <kbd>:la:cog:</kbd> button to access the following options:

- **Change Password**: Change your current password to a new one. *This option may not be available if disabled by your wiki administrator.*
- **Set 2FA** / **Turn Off 2FA**: Add or remove a Two-Factor Authentication (2FA) step to protect your account. You need a mobile authenticator app or a password manager that supports TOTP codes. Scan the QR code *(or enter the code shown below it)*, then enter the 6 digits shown by your app.
- **Turn Off Password Login** / **Turn On Password Login**: Disable the password-based authentication to instead use other more secure methods. This requires at least one other authentication method or a passkey to be created first.

> [!WARNING]
> Before turning off password login, make sure that you can login with your passkey or other authentication method. Otherwise, only an administrator can restore your access.

## Passkeys

Passkeys are a replacement for passwords for a faster, easier and more secure login. It relies on your device existing biometrics *(phone, computer, security key)* to validate your identity.
*This option may not be available if disabled by your wiki administrator.*

> [!TIP]
> Passkeys are the most secure authentication method and can be used as an alternative to other methods.

To add a passkey:

::block-steps
1. Click **Add Passkey**.
2. Follow the instructions of your browser or device.
3. Enter a name to recognize the passkey later, e.g. the device it is on.
::

A passkey only works on the site hostname it was created on, which is shown next to its name. If your wiki has several sites on different hostnames, add a passkey on each one.

To remove a passkey, click the <kbd>:la:trash:</kbd> button next to it. You will be signed out everywhere else. You may still need to remove the passkey from your device.

# Groups

See the groups you are assigned to. Note that only an administrator can change your group assignment(s).

# Notifications

Select which notifications to receive and whether to receive them via **In-App** *(in your [inbox](/guide/inbox))* and/or **Email**. Your choices apply on every site of the wiki.

| Notification | You are notified when | Default |
| :-- | :-- | :-- |
| Changes to watched pages | A page you watch is edited, moved, published, unpublished, rescheduled or deleted. | :white_check_mark: |
| Comments on watched pages | Somebody comments on a page you watch. | :white_check_mark: |
| Replies to your comments | Somebody answers a comment you wrote. | :white_check_mark: |
| Mentions | Somebody mentions your handle in a comment. | :white_check_mark: |
| Feedback you follow | An idea you submitted or voted for on a feedback board changes status. | :white_check_mark: |
| Suggestions to review | Somebody suggests an edit to a page your group reviews. | :white_check_mark: |
| Pages you own | A lifecycle rule on a page you own asks for it to be looked at. | :white_check_mark: |
| Data rooms you manage | A data room you manage is about to expire, a week ahead and again the day before. | :white_check_mark: |
| New pages | A page is created anywhere you can read. This can be busy on a large wiki. | :x: |
| Deleted pages | A page is deleted anywhere you could read it. | :x: |
{.table-leading-col}

Click **Turn off all emails** to only receive in-app notifications.

> [!NOTE]
> Your wiki administrator chooses which [notifications](/admin/notifications) are offered and whether they can be sent by email. Some of the above may not be shown.

# Personal Access Tokens

Personal access tokens (PAT) let scripts, automations and other integrations to act on your behalf. A token can only do what you can do, and only in the areas you grant it. Treat it like a password.

*This option may not be available if disabled by your wiki administrator.*

## Create a Token

Click the **New Token** button in the top-right to create a token, then fill in the following fields:

| Field | Description | Options / Default |
| :-- | :-- | :-- |
| Name | A name to recognize the token later, e.g. what it is used for. |  |
| Expiration | How long the token works. | 7 days, 30 days, **90 days** *(default)*, 180 days, 1 year or 3 years |
| Scopes | What the token can access. Select a level for each area. At least one area is required. | **No Access** *(default)*, Read or Read & Write |
{.table-leading-col}

The following scopes are available:

| Scope | What it gives access to |
| :-- | :-- |
| Pages | Pages, folders, tags, history, search and ratings. |
| Assets | Uploaded files and images. |
| Comments | Comments, replies and annotations. |
| Glossary | Glossary terms. |
| Navigation | Navigation menus. |
| Approvals | Edit suggestions: submitting them and reviewing the ones waiting for you. |
| Data Rooms | Files in the data rooms you are in. Only for AI assistants and only in rooms that allow them. |
| Profile | Your profile, notifications and watched pages. Never your password, 2FA, passkeys or tokens. |
| AI Assistants (MCP) | Let an AI assistant use the token. See [Connect an AI Assistant](#connect-an-ai-assistant). |
{.table-leading-col}

**Data Rooms** and **AI Assistants (MCP)** are only shown if the MCP server is enabled on your wiki.

A token never gives access to the administration area, even if you are an administrator.

> [!WARNING]
> Make sure to save the token in a safe place. It will not be shown again!

Refer to the [API](/dev/api) page to learn how to use a token.

> [!NOTE]
> Tokens only work while the API is enabled on your wiki. A message is shown at the top of the page if it is turned off.

## Delete a Token

The list shows the last characters of each token, its scopes, when it expires and when it was last used.

To revoke a token, click the <kbd>:la:trash-alt:</kbd> button. Anything using it stops working immediately.

> [!NOTE]
> The scopes and expiration of a token can't be changed. Create a new token instead, then delete the old one.

## Connect an AI Assistant

The **Connect an AI Assistant** tab lets an AI assistant, such as Claude Code, VS Code or Cursor, search and read the wiki as you. It can also write to it if you allow it.

Click **Create a Token for an Assistant**, then copy the settings shown for your client. Refer to the [MCP](/dev/mcp#getting-connected) page for the detailed steps.

> [!NOTE]
> This tab is only shown if the MCP server is enabled on your wiki. You also need the `use:mcp` permission, which an administrator grants to a group.

# Public Profile

Click **View Public Profile** in the left menu to see your profile as others see it. Anyone who can read the wiki can open it, e.g. by clicking your name on a page.

It shows:

- Your name, avatar, pronouns, job title and location. Fields you left empty are not shown.
- Your local time and timezone, if you have set a timezone.
- The last time you logged in.
- The pages you created, the pages you last modified and your comments. Visitors only see those they have access to.

Your email address is never shown.
