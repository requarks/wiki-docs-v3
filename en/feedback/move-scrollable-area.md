---
title: Move scrollable area
description: >-
  I am running a fresh install of Wiki.js, in the hope of at some point
  migrating our current wiki over. Currently, the design of the web pages feel a
  bit clunky. In particular, as a user, the most imp…
published: true
date: '2026-12-01T14:35:18.879Z'
tags: []
editor: markdown
dateCreated: '2026-12-01T14:35:18.879Z'
---

I am running a fresh install of Wiki.js, in the hope of at some point migrating our current wiki over. Currently, the design of the web pages feel a bit clunky.

In particular, as a user, the most important thing on any wiki page is the content of the wiki page itself, or more precisely the vertical space it occupies on the page. Currently, the size of this content (/the vertical area) is reduced in multiple ways:
1. The title of the page, with a big icon and sub-title, occupy quite a bit of space. This is fine for getting a feel of the page, but when scrolling down, I would assume that this disappears (stays at the top, as other content also does).
2. For users with no permissions to view page versions, source, and everything else that is on the right-most panel when viewing a page, it would be better to hide this "sidebar" entirely. Since no quick-action is possible, the container should not be rendered (imo)
3. The left sidebar is very helpful while navigating the site (i.e. when not already on a page). As soon as that happens, it becomes no longer relevant until attention is directed at it again. Would it be possible to shrink it down while the cursor is not hovering over it, and expanding it again when the cursor is on it? Here is an example of what I was thinking about: https://vuetifyjs.com/en/components/navigation-drawers/#expand-on-hover
It might also make sense to add custom icons the sites and folders in the navbar to make better use of this feature.

Coming from DokuWiki, these directly caught my eye. Are some already in the process of being changed? Can I change them locally myself? Looking forward to a response :D
