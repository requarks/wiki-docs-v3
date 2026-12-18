---
title: Page History - Restore CSS and JavaScript
description: >-
  We have many Wiki.js pages that use custom JavaScript and CSS to provide
  interactive functionality. Currently, when restoring a previous version from
  Page History, only the page content is restored.…
published: true
date: '2026-12-18T01:46:02.403Z'
tags:
  - misc
editor: markdown
dateCreated: '2026-12-17T11:30:56.196Z'
---


We have many Wiki.js pages that use custom JavaScript and CSS to provide interactive functionality.
Currently, when restoring a previous version from Page History, only the page content is restored. The page-specific JavaScript and CSS are not restored to their previous versions.
This is particularly problematic when changes to a script or stylesheet cause something to stop working, as there is no easy way to revert those changes using Page History.
Suggested improvement:
Page History should store and restore the complete page state, including:

- Page content
- Custom JavaScript (Page Script)
- Custom CSS (Page Styles)
- Other page-specific settings
Ideally, users should also be able to choose whether to restore the entire page or only specific components, such as the content, JavaScript, or CSS.

