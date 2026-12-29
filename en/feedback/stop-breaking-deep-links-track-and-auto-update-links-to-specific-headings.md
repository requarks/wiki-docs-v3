---
title: 'Stop breaking deep links: track and auto update links to specific headings'
description: >-
  Wiki.js handles internal page links well. When you move a page, links pointing
  to it update automatically. Linking to a specific heading doesn't work the
  same way. You have to enter a custom URL like…
published: true
date: '2026-12-29T15:23:11.354Z'
tags:
  - navigation
editor: markdown
dateCreated: '2026-12-29T08:26:56.038Z'
---

Wiki.js handles internal page links well. When you move a page, links pointing to it update automatically. Linking to a specific heading doesn't work the same way. You have to enter a custom URL like /some-page#my-heading, which breaks silently whenever the page moves or the heading text changes.

Proposal: Let users pick both a page and a specific heading when inserting an internal link.

Store a stable reference to both the page and the heading instead of relying on a raw path and slug. That way moving the page or renaming the heading keeps existing links working automatically. Such a reference could be a random alphanumerical string ID or something else.

Keep the link target separate from the display text, so updating the target never rewrites sentences on other pages. When a heading with incoming links is removed or replaced in a way the editor cannot track, warn the user on save and show every page that references it.
From that view, offer a few simple bulk actions: retarget those links to another heading or page, drop the anchor so they link to the parent page instead, or leave them flagged as broken for manual cleanup later.

A nice to have would be a small indicator on headings that have incoming links, so editors can check references when changing a section's meaning without getting interrupted by a popup for every typo fix.

This matters because larger wikis depend on linking straight to sections inside longer pages. Without heading-level tracking, refactoring documentation either breaks links silently or forces people to split content into lots of tiny pages just to keep links from breaking.
