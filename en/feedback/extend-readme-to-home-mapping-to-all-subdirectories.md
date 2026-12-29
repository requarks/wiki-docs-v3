---
title: Extend README-to-home mapping to all subdirectories
description: >-
  I use Git as the source of truth for my project documentation and task
  management, with Wiki.js providing a read-only interface. I would like the
  existing README-to-home mapping option to work recurs…
published: true
date: '2026-12-29T15:22:55.262Z'
tags:
  - misc
editor: markdown
dateCreated: '2026-12-29T11:28:25.394Z'
---

I use Git as the source of truth for my project documentation and task management, with Wiki.js providing a read-only interface.

I would like the existing README-to-home mapping option to work recursively, so that a README.md in any directory becomes the landing page for that directory, just as it does at the root of the site.

This would allow me to keep a conventional Git repository structure without creating separate overview pages alongside each directory or duplicating documentation specifically for Wiki.js.

Ideally, the existing setting could offer three options: disabled, site root only, or all directories, preserving backwards compatibility.
