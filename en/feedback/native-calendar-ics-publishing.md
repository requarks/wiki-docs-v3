---
title: Native Calendar / ICS Publishing
description: >-
  We currently operate multiple calendars from our DokuWiki instance to inform
  people of upcoming events and other activities. This is possible by each page
  optionally exposing an .ics feed that people…
published: true
date: '2026-12-16T18:58:02.008Z'
tags: []
editor: markdown
dateCreated: '2026-12-16T18:55:05.732Z'
---

We currently operate multiple calendars from our DokuWiki instance to inform people of upcoming events and other activities. This is possible by each page optionally exposing an .ics feed that people can subscribe to and which the page can render into lists (next N entries) or a full calendar.

Would it be possible to include this in Wiki.js as well? We very much would like to migrate here :D
This would involve adding the ability to publish a standard .ics (iCalendar) feed (for individual wiki pages), so that page content (events, schedules, deadlines, etc.) can be subscribed to from external calendar clients such as Google Calendar, Apple Calendar, and Outlook.

There could be two different URLs exposed, one public one for read-only access and a read-write access for adding/removing/editing events. Alternatively one could edit the calendar directly in the wiki with page write access.

Content blocks to make use of calendars (Month, next few events in a list) would be a bonus but not strictly required at the beginning.

Would it be possible to add something of similar scope? Thanks!
