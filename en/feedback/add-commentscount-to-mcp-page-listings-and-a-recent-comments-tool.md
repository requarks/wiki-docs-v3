---
title: Add "commentsCount" to MCP page listings and a "recent_comments" tool
description: >-
  Right now, the MCP server only exposes comments one page at a time through
  listcomments. Neither searchpages nor recentchanges includes a comment count,
  and there is no site-wide way to find recent d…
published: true
date: '2026-12-20T09:42:54.354Z'
tags:
  - mcp
editor: markdown
dateCreated: '2026-12-19T23:46:48.014Z'
---

Right now, the MCP server only exposes comments one page at a time through `list_comments`. Neither `search_pages` nor `recent_changes` includes a comment count, and there is no site-wide way to find recent discussion. On an 85-page wiki, checking whether any page has new comments takes 85 separate `list_comments` calls.

Proposed additions:
1. Add `commentsCount` (matching the existing field name on page and feedback payloads) to `search_pages`, `recent_changes`, and `get_page` results so an assistant can spot pages with active discussion in one call.
2. Add a read-only `recent_comments` tool in the existing `comments` group that returns recent non-deleted comments newest first, with optional `path` prefix, `locales`, `since` (ISO timestamp), `limit`, and `offset` filters. Each item would return the comment metadata (`id`, `parentId`, `author`, `excerpt`, `annotationCount`, `createdAt`) along with the page reference (`id`, `title`, `url`, `path`, `locale`).

Notes on permissions and existing helpers:
- `WIKI.models.comments.countForPages(pageIds)` already batches counts for a set of pages, and `listByAuthor` already implements the per-page permission and password filtering pattern.
- Omit `commentsCount` and hide `recent_comments` unless built-in comments are enabled on the site and the token holds `comments:read`. Keep per-page checks for `read:pages`, `read:comments`, `allowComments`, live/unpublished visibility, and password-lock rules (`SearchResult` does not carry lock or `allowComments` fields today) so nothing leaks about restricted pages.
