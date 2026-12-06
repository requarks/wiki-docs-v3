---
title: Add a per-site (and per-page) social preview image setting for og:image
description: >-
  Wiki.js 3.8.0 renders its own Open Graph tags, which is great. But the
  og:image can't be set separately from the site logo. What I tried I wanted
  link previews (Discord, Slack, Teams) to show a dedic…
published: true
date: '2026-12-06T00:42:12.376Z'
tags:
  - admin
editor: markdown
dateCreated: '2026-12-05T22:24:56.888Z'
---

Wiki.js 3.8.0 renders its own Open Graph tags, which is great. But the `og:image` can't be set separately from the site logo.

**What I tried**
I wanted link previews (Discord, Slack, Teams) to show a dedicated 1200×630 image instead of the logo. I added `og:image` and `twitter:card=summary_large_image` tags under Administration → Theme → Head HTML Injection.

**What I found**
The server already emits `og:image` (`backend/helpers/appShell.ts`). Its value is the site's `logoUrl` config if set, otherwise `/_site/current/logo` when a logo is uploaded. `twitter:card` is always `summary` when an image exists.
- Injected head HTML is placed after the built-in tags, so there are two `og:image` tags. Most scrapers use the first, which is the logo.
- `logoUrl` exists in the site config schema but has no field in the admin UI.
- The only other way to drop the logo image is to remove the uploaded logo, which also removes it from the header.

As far as I can tell, there's no supported workaround apart from editing the database.

**Suggestion**
- Add a "Social preview image" setting per site in Administration → General, with upload or URL, separate from the logo.
- Optionally allow a per-page override and a choice of `summary` or `summary_large_image`.
- If an injected `og:image` should take precedence, skip the built-in one when the head injection already contains it.

Wiki.js version: 3.8.0
