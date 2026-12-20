---
title: Add MCP tools to watch, unwatch, and list watched pages
description: >-
  When an AI assistant creates or updates a page through /mcp (such as a Q&A
  page or a runbook), the user still has to open the page in a browser and click
  Watch to get notifications on edits or commen…
published: true
date: '2026-12-20T09:43:01.139Z'
tags:
  - mcp
editor: markdown
dateCreated: '2026-12-19T23:45:34.302Z'
---

When an AI assistant creates or updates a page through `/_mcp` (such as a Q&A page or a runbook), the user still has to open the page in a browser and click Watch to get notifications on edits or comments. Wiki.js does not auto-watch pages on creation, so the MCP workflow breaks on the last step.

Proposed tools:
- `list_watching`: list the pages the authenticated user is currently watching on this site.
- `watch_page`: subscribe the authenticated user to a page (by `id`, `url`, or `path` + `locale`).
- `unwatch_page`: unsubscribe the authenticated user from a page. When given `id`, this should still work if the page later became restricted, unpublished, or deleted, matching the REST API behavior.
- Optional: include `isWatching` in `get_page` metadata for authenticated callers whose token holds `profile:read`.

Notes on existing support and permissions:
- The REST routes (`GET /_api/sites/:siteId/watching`, `PUT` and `DELETE /_api/sites/:siteId/pages/:pageId/watch`) and the `profile` personal access token scope already exist, so these tools could reuse them via `callApi` and keep audit logging and OAuth token replay consistent.
- Only list these tools for authenticated users (never for anonymous callers), gated on `mcp:read`/`profile:read` for listing and `mcp:write`/`profile:write` for watch and unwatch.
