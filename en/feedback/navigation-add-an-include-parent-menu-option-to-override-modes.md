---
title: 'Navigation: add an "Include parent menu" option to override modes'
description: >-
  The problem In v3, a page can either inherit its parent menu or override it.
  With "Override Current + Descendants", the new menu replaces the parent menu
  entirely. Often, I only want to add a few lin…
published: true
date: '2026-12-28T11:15:48.184Z'
tags: []
editor: markdown
dateCreated: '2026-12-28T11:15:48.184Z'
---

**The problem**

In v3, a page can either inherit its parent menu or override it. With "Override Current + Descendants", the new menu replaces the parent menu entirely.

Often, I only want to add a few links for a specific section while keeping the site-wide menu. Today, this means recreating all the global items by hand in each overridden menu, then updating every one of them whenever the global menu changes.

**What I'd like**

An "Include parent menu" option in the Edit Nav panel, available with both override modes:

- Override Current + Descendants
- Override Current Only

When enabled:

- The parent menu items are displayed along with the page's own items.
- They stay in sync: any change to the parent menu is reflected automatically.
- They are read-only in this menu's editor, to avoid changing the parent menu by mistake.
- A position setting places them before or after the page's own items.

If the parent menu also includes its own parent, the items would be combined all the way up to the site-wide menu.

For example, on `/user-guides`, with the option enabled:

    Home                  (from parent menu)
    News                  (from parent menu)
    Contact support       (from parent menu)
    ─────────────
    User guides           (own item)
      Email               (own item)
      Printing            (own item)

The option could be disabled by default, so existing menus would not change.

**Nice to have**

A "Copy items from parent" button in the menu item editor, for cases where an independent copy is preferred.

**Why it matters**

Site-wide links stay available everywhere, each section can still have its own links, and there is only one global menu to maintain.

Thank you for your work on v3!
