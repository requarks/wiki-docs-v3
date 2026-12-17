---
title: Hide "This page does not exist" for folders without assigned page
description: >-
  In a documentation tree, many folders serve purely as containers for pages and
  do not necessarily need an associated page of their own. However, when a user
  clicks such a folder in the breadcrumb bar…
published: true
date: '2026-12-17T04:08:03.444Z'
tags:
  - navigation
editor: markdown
dateCreated: '2026-12-16T07:34:22.599Z'
---

In a documentation tree, many folders serve purely as containers for pages and do not necessarily need an associated page of their own.

However, when a user clicks such a folder in the breadcrumb bar, Wiki.js displays the "This page does not exist" message along with the corresponding no-page icon.

For example, in the official Wiki.js documentation, if you open the Editors page and then click "guide" in the breadcrumb path (guide > editors), you are presented with this message.

From a reader's perspective, this can be confusing and may give the impression that something is broken or missing in the documentation.

Suggested improvement:

Please add a navigation setting that allows administrators to hide the "This page does not exist" message and its corresponding icon when a folder has no associated page.

When this option is enabled, the folder should display only the "In this folder" section, which already provides a useful overview of its contents.

This would make navigation through documentation trees more intuitive and avoid presenting a normal folder structure as an error.
