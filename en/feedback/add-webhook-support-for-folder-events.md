---
title: Add webhook support for folder events
description: >-
  Wiki.js currently supports webhooks for page and asset events, but not for
  folder operations. I would like to propose the following additional webhook
  events: folder:create folder:rename folder:move…
published: true
date: '2026-12-05T04:30:25.490Z'
tags:
  - admin
editor: markdown
dateCreated: '2026-12-04T13:36:25.647Z'
---

Wiki.js currently supports webhooks for page and asset events, but not for folder operations.

I would like to propose the following additional webhook events:

- folder:create
- folder:rename
- folder:move
- folder:delete

The payload should include the folder ID, site ID, locale, folder path and, where applicable, the previous path.

Use case:

External automation services currently need to periodically scan the folder hierarchy or query the audit log to detect changes.

Native folder webhooks would enable reactive, event-driven integrations without unnecessary API requests, polling or direct database access.

This would improve performance, reduce server load and extend the automation capabilities of Wiki.js.
