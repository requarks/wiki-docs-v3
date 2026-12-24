---
title: Permissions
description: Manage access to your pages
published: true
date: '2026-12-24T15:17:44.492Z'
tags:
  - admin
editor: markdown
dateCreated: '2026-09-14T01:38:35.093Z'
---

# Overview

Wiki.js has a powerful permission system with fine grained control over what your users can see and do.

Permissions are managed at the [group](/admin/groups) level.

- Until a user is assigned to a group, that user is not allowed to view or do anything.
- A user can be part of **one or more** groups.
- A group can have multiple [page rules](#page-rules) and a set of [global permissions](#global-permissions).
- A group without any page rule isn't allowed to view or do anything.

# Page Rules

Page rules specify what a user can do on one or more pages, whether it's viewing a page, making edits, upload assets or posting comments. They are optionally tied to specific sites and locales.

A page rule consists of the following elements:
- [Enforcement Mode](#enforcement-mode)
- [Permissions](#permissions)
- [Site Filter](#site-filter)
- [Locale Filter](#locale-filter)
- [Matching Pattern](#matching-pattern)

##  Enforcement Mode

The enformement mode determines whether the rule grants or deny permissions.

- :white_check_mark: **Allow**: Grant the ability to perform the selected actions unless overriden by a **Deny** rule of the same specificity. *(lowest priority)*
- :red_square: **Deny**: Deny the ability to perform the selected actions. This overrides an **Allow** rule of the same specificity.
- :blue_square: **Force Allow**: Grant the ability to perform the selected actions, bypassing any **Deny** rule of the same specificity. (highest priority)

## Permissions

One or more permissions can be selected for a page rule:

### Uses the matching pattern

> [!NOTE]
> The following permissions are tied to the [**site**](#site-filter), [**locale**](#locale-filter) and [**matching pattern**](#matching-pattern). 

| Name | Key | Description | Note |
| :-- | :-- | :-- | :-- |
| Read Pages | `read:pages` | Can view and search pages. |  |
| Write Pages | `write:pages` | Can create and edit pages. | Can also create folders to the allowed paths. |
| Review Pages | `review:pages` | Can review and approve edits submitted by users. |  |
| Manage Pages | `manage:pages` | Can move existing pages to other locations the user has write access to. | Can also manage *(rename, move, duplicate and delete)* folders at the allowed paths. |
| Delete Pages | `delete:pages` | Can delete existing pages and restore them from the recycle bin. |  |
| Assign Tags | `write:tags` | Can assign / unassign tags on pages. |  |
| Use CSS | `write:styles` | Can insert CSS styles in pages. |  |
| Use JavaScript | `write:scripts` | Can insert JavaScript in pages. | :warning: **Use with caution as users could inject malicious scripts into pages.**<br>Do **NOT** enable if you don't fully trust your users. |
| View Page Source | `read:source` | Can view the pages source. |  |
| View Page History | `read:history` | Can view previous versions of pages. |  |
| Submit Feedback | `write:feedback` | Can submit ideas to a feedback board, and edit or withdraw their own while they are open. |  |
| Manage Navigation | `manage:navigation` | Can change how pages here resolve their sidebar, and edit the menu itself where this rule also covers the page the menu belongs to. |  |
| View Assets | `read:assets` | Can view / use assets *(such as images and files)* in pages. |  |
| Upload Assets | `write:assets` | Can upload new assets *(such as images and files)*. |  |
| Manage Assets | `manage:assets` | Can edit and delete existing assets *(such as images and files)*. |  |
| Read Comments | `read:comments` | Can view page comments. |  |
| Write Comments | `write:comments` | Can post new comments on pages, edit and delete their own comments. |  |
| Manage Comments | `manage:comments` | Can edit and delete any existing page comments. |  |
{.table-leading-col}

### Doesn't use the matching pattern

> [!NOTE]
> The following permissions are tied to the [**site**](#site-filter) and [**locale**](#locale-filter) only. Pattern matching is ignored as it doesn't apply to their use case.

| Name | Key | Description | Note |
| :-- | :-- | :-- | :-- |
| Read Glossary | `read:glossary` | Can view the glossary and read terms definitions. |  |
| Manage Glossary | `manage:glossary` | Can create, edit and delete glossary entries. |  |
| Read Live Notes | `read:notes` | Can view live notes from a shared link. | Assumes the site primary locale. |
| Write Live Notes | `write:notes` | Can create and contribute to live notes. Can delete own notes. | Assumes the site primary locale. |
| Create Data Rooms | `write:datarooms` | Can create data rooms, and share them with people inside and outside the wiki. | Assumes the site primary locale.<br>Finding users and groups to share with also requires the **List Users** and **List Groups** [global permissions](#global-permissions). |
{.table-leading-col}

## Site Filter

A site filter can be applied to limit the page rule to only specific sites instead of all sites.

## Locale Filter

A locale filter can be applied to limit the page rule to only specific locales instead of all locales.

## Matching Pattern

Select how this page rule will match pages:

| Pattern | Description | Priority |
| :-- | :-- | :-: |
| Path Starts With... | Matches any path that starts with the entered value. Do **NOT** include a leading slash `/`. | Lowest |
| Path Ends With... | Matches any path that ends with the entered value. Do **NOT** include a trailing slash `/`. | :la:chevron-down: |
| Path is Exactly... + Children | Matches both an exact path and its children (e.g. `foo/bar` and `foo/bar/*`, but not `foo/bard`). Do **NOT** include a leading or trailing slash `/`. | :la:chevron-down: |
| Path Matches Regex... | Matches any path matching a regular expression. Do **NOT** include a leading or trailing slash `/`. | :la:chevron-down: |
| Has Any Tag... | Matches any page that has at least one of the selected tag(s). | :la:chevron-down: |
| Has All Tags... | Matches any page that has all of the tags selected. | :la:chevron-down: |
| Path is Exactly | Matches an exact path. Do **NOT** include a leading slash `/`. | Highest |
{.table-leading-col}

## Specificity

Rule specificity specifies which rule wins over another when they apply to the same page. The page with the highest specificity always win.

The specificity is determined in order by:
- **Path** *(highest specificity)*
- **Matching Pattern**
- **Enforcement Mode** *(lowest specificity)*

In other terms,
::block-steps
1. A longer path takes precedence over a shorter path.
2. If the 2 rules match the same path, the priority is given based on the [matching pattern](#matching-pattern).
3. If 2 rules match the same path and use the same matching pattern, the [enforcement mode](#enforcement-mode) with the highest priority wins.
::

### Examples

> [!TIP] Example 1 - Path
> Assuming you have 2 rules:
> | :-- | :-- | :-- |
> | Rule 1 | :red_square: Deny | Path starts with `foo` |
> | Rule 2 | :white_check_mark: Allow | Path starts with `foo/bar` |
> {.table-leading-col}
> 
> **Rule 2** wins because the path is more specific than Rule 1.

> [!TIP] Example 2 - Pattern Matching
> Assuming you have 2 rules:
> | :-- | :-- | :-- |
> | Rule 1 | :red_square: Deny | Path starts with `foo/bar` |
> | Rule 2 | :white_check_mark: Allow | Path is Exactly `foo/bar` |
> {.table-leading-col}
> 
> **Rule 2** wins because the matching pattern is more specific than Rule 1.

> [!TIP] Example 3 - Enforcement Mode
> Assuming you have 2 rules:
> | :-- | :-- | :-- |
> | Rule 1 | :red_square: Deny | Path starts with `foo/bar` |
> | Rule 2 | :white_check_mark: Allow | Path starts with `foo/bar` |
> {.table-leading-col}
> 
> **Rule 1** wins because a **Deny** overrides an **Allow** when everything else is the same.
> This use case mostly happens when a user is part of 2 groups, where one has **Allow** and another has **Deny** on the same path.

# Global Permissions

Global permissions represents administrative actions a user can perform. They are not tied to specific pages or sites.

> [!IMPORTANT]
> Some granular permissions are **cummulative**. For example, a group that should be able to create new users and list existing users should have both the `read:users` and `write:users`. A `write` prefix doesn't necessarily imply `read`. Refer to the matrix tables below for details.

## General Permissions Matrix

| Action / Group | access:admin | read:audit | read:metrics | use:mcp | manage:system |
| :-- | :-: | :-: | :-: | :-: | :-: |
| Access the admin dashboard| :green_circle: |  |  |  | :green_circle: |
| View / download the audit log |  | :green_circle: |  |  | :green_circle: |
| Access the Prometheus metrics endpoint^1^ |  |  | :green_circle: |  | :green_circle: |
| Use the MCP endpoint^2^ |  |  |  | :green_circle: | :green_circle: |
{.table-leading-col}

1. This is different than the [Metrics administration page](/admin/metrics) which requires the `manage:system` permission. The `read:metrics` permission is strictly for accessing the Prometheus metrics endpoint for sources that require authentication.
{.text-sm}
2. Refer to the [MCP page](/dev/mcp) for the other requirements and general usage info.

## Site Management Matrix

| Action / Group | manage:sites | manage:theme | manage:storage | manage:system |
| :-- | :-: | :-: | :-: | :-: |
| Create new site | :green_circle: |  |  | :green_circle: |
| Enable / disable a site | :green_circle: |  |  | :green_circle: |
| Modify site configuration^1^ | :green_circle: |  |  | :green_circle: |
| Modify site theme |  | :green_circle: |  | :green_circle: |
| Modify site storage |  |  | :green_circle: | :green_circle: |
{.table-leading-col}

1. With the exception of site theme and storage settings.
{.text-sm}

## Webhooks Management Matrix

| Action / Group | read:webhooks | manage:webhooks | manage:system |
| :-- | :-: | :-: | :-: | :-: |
| List and view webhooks configuration^1^ | :green_circle: |  | :green_circle: |
| Create, modify and delete webhooks |  | :green_circle: | :green_circle: |
{.table-leading-col}

1. The authentication header secret is masked and cannot be read with this permission alone.
{.text-sm}

## User Management Matrix

| Action / Group | list:users | read:users | write:users | manage:users | list:groups | read:groups | write:groups | manage:groups | manage:scim | manage:system |
| :-- | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: |
| List users | :green_circle: | :green_circle: |  | :green_circle: |  |  |  |  |  | :green_circle: |
| View user info |  | :green_circle: |  | :green_circle: |  |  |  |  |  | :green_circle: |
| Create new user |  |  | :green_circle: | :green_circle: |  |  |  |  |  | :green_circle: |
| Edit user info^1^ |  |  |  | :green_circle: |  |  |  |  |  | :green_circle: |
| Delete user^2^ |  |  |  | :green_circle: |  |  |  |  |  | :green_circle: |
| Assign user to normal groups |  |  | :green_circle: | :green_circle: |  |  | :green_circle: | :green_circle: |  | :green_circle: |
| Assign user to elevated groups |  |  |  | :green_circle: |  |  |  | :green_circle: |  | :green_circle: |
| Assign user to root admin groups |  |  |  |  |  |  |  |  |  | :green_circle: |
| List groups |  |  |  |  | :green_circle: | :green_circle: | :green_circle: | :green_circle: |  | :green_circle: |
| View group info |  |  |  |  |  | :green_circle: | :green_circle: | :green_circle: |  | :green_circle: |
| Create new group |  |  |  |  |  |  | :green_circle: | :green_circle: |  | :green_circle: |
| Edit group |  |  |  |  |  |  | :green_circle: | :green_circle: |  | :green_circle: |
| Set rules |  |  |  |  |  |  | :green_circle: | :green_circle: |  | :green_circle: |
| Set permissions^3^ |  |  |  |  |  |  |  | :green_circle: |  | :green_circle: |
| Delete group^4^ |  |  |  |  |  |  |  | :green_circle: |  | :green_circle: |
| Use the `/_scim/v2` endpoint |  |  |  |  |  |  |  |  | :green_circle: | :green_circle: |
{.table-leading-col}

1. Unless the user is part of any group with the `manage:system` (root admin) permission.
2. Unless the user is part of any group with elevated admin permissions.
3. Unless the group has any elevated admin permissions.
4. Unless the group has the `manage:system` (root admin) permission.
{.text-sm}

> [!TIP] Elevated Admin Permissions
> The following permissions are considered **Elevated Admin Permissions**:
> - write:users
> - manage:users
> - write:groups
> - manage:groups
> - manage:scim
> - manage:system

## Full Access

The `manage:system` grants complete access to absolutely everything and **bypasses any restriction**. A group rule with **DENY** enforcement has no effect on this group.

> [!CAUTION]
> This permission should only be given to **root administrators** managing the wiki instance.
> A user with this permission can essentially **delete everything and cause irreparable damage**. Use with caution.
