---
title: Safe plugin hooks, so niche features don't need forks
description: >-
  Would you be open to a small plugin mechanism for things that only some wikis
  need? For some context, I’d like to switch from DokuWiki to Wiki.js for our
  hackerspace, but a few features we’d really m…
published: true
date: '2026-12-22T01:26:42.243Z'
tags: []
editor: markdown
dateCreated: '2026-12-21T21:50:40.943Z'
---

Would you be open to a small plugin mechanism for things that only some wikis need?

For some context, I’d like to switch from DokuWiki to Wiki.js for our hackerspace, but a few features we’d really miss are not available there: falling back to the main language when a page isn’t translated yet ([#3236](https://github.com/requarks/wiki/discussions/3236) has been open since 2021) and a collapsible page tree in the sidebar ([#8237)](https://github.com/requarks/wiki/discussions/8237)); there are also other things that would be nice to have and would probably need plugins (a calendar of upcoming events, etc.). They make sense for some wikis and not for others, so I get why they wouldn’t all be in the core. But right now the only options are forking or injecting scripts through the theme settings. I don’t really want to maintain a fork for such minor changes, and injected scripts break whenever the markup changes and can’t respect page permissions etc.

I know plugins can go badly, WordPress being the obvious example, so maybe something very constrained:
 - plugins only installed from disk (baked into the image or mounted as a volume), never uploaded from the admin area, so a stolen admin account can’t run code on the server
 - a small set of hooks, maybe in three groups: 
    - transformers: adjust what a reader sees (resolving a missing page, the items of a menu); the output would be checked by the core for permissions. Plus a few named places in the interface where a plugin's element can appear, and maybe a way of disabling/replacing named core elements to avoid conflicts or CSS hiding hacks
    - observers: triggered when an event happens (a page saved, a user created); e.g. automatically creating a “personal” user page per user, sending event on Matrix to notify that a page is updated etc
    - validators that can refuse with a message but never change anything (before saving a page or uploading a file), e.g. enforce a template in a folder, check that links are available on archive.org etc
 - the core rechecks permissions on whatever a plugin returns, so a buggy plugin can’t leak a hidden page, i.e. asking for the content of a page the user shouldn’t have access to has to go through the core, which verifies the permissions
 - helpers instead of raw database access (not a real sandbox since it’s the same process, but worker threads could make it one)
 - interface bits loaded as custom elements, the way content blocks already are
 - a versioned API, and a plugin that fails just gets skipped
 - a way of completely disabling the plugin system for users that can’t afford a path to running custom code at all

A first step could be a single hook for missing pages plus one spot above the article, which would be enough for the language fallback in our case.

Is that something you’d consider? And if so, would you want to discuss it more together and work on an RFC or something similar? I’ve been pondering which wiki to use for quite a while now and with the release of the v3 I think Wiki.js has the best foundations, and it sounds like having a properly checked/constrained plugin system would allow people to make the best out of it.

edit: testing a Clauded prototype of it at https://github.com/maximeborges/wiki-js if anybody is curious how this could look like; but I didn't spend enough time in the Wiki.js code base to properly review it in any decent amount of time, so that's more of a demo to discuss ideas around.
