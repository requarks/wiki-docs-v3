---
title: >-
  Let a site behind a reverse proxy dismiss the "fallback wildcard hostname"
  banner, or allow extra hostnames per site
description: >-
  In 3.9.0 / 3.10.x the admin dashboard shows a red "Site X is using the
  fallback wildcard hostname, which is not secure" banner for every site whose
  hostname is . It cannot be dismissed, and it stays…
published: true
date: '2026-12-20T09:41:07.599Z'
tags:
  - admin
editor: markdown
dateCreated: '2026-12-18T15:13:27.559Z'
---

In 3.9.0 / 3.10.x the admin dashboard shows a red "Site X is using the fallback wildcard hostname, which is not secure" banner for every site whose hostname is `*`. It cannot be dismissed, and it stays even when the setup is safe:

- Wiki.js listens on 127.0.0.1 only, behind a reverse proxy.
- The proxy forwards one public hostname only and redirects any other Host header to it.
- A base URL is set under Admin → Mail, so email links are correct and emails are sent.

We keep `*` on purpose: several local services call Wiki.js directly at `127.0.0.1:3000` (a PDF exporter, sync and health-check scripts, other tools on the same box). With a fixed hostname those requests are refused, and a site can only have one hostname.

The notification warning already gets this right: `wildcardHostname` in `models/notifications.ts` only fires when the hostname is `*` **and** no mail base URL is set. The dashboard banner does not check the base URL, so it shows even in the setup its own hint text describes as safe.

Any one of these would solve it:

1. Show the dashboard banner under the same rule as the notification warning (`*` and no mail base URL).
2. Let a site have extra hostnames (aliases), e.g. `wiki.example.org` plus `127.0.0.1` / `localhost` for internal callers, so a fixed hostname becomes practical behind a proxy.
3. Let an admin dismiss or acknowledge the banner for a site.
