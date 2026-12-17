---
title: Page-Level Vector Search for Wiki.js via MCP
description: >-
  Could Wiki.js add vector indexing and expose semantic search as a tool that
  MCP clients can call? Each Markdown page should be indexed as one chunk,
  without splitting it into sections. That way, when…
published: true
date: '2026-12-17T01:45:23.351Z'
tags: []
editor: markdown
dateCreated: '2026-12-17T01:45:23.351Z'
---

Could Wiki.js add vector indexing and expose semantic search as a tool that MCP clients can call? Each Markdown page should be indexed as one chunk, without splitting it into sections. That way, when a page matches a query, the AI assistant can read it in context.

For example, asking “How do I sign in after losing my phone?” could surface the “MFA Recovery” page even if it uses different wording. The MCP tool could return the page title, Markdown content, and source link so the assistant can cite it.

Search should respect existing Wiki.js page permissions, and the index should update when pages are edited or deleted. This would let teams use Wiki.js as a knowledge base for AI assistants without maintaining a separate copy of their documentation.
