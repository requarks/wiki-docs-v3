---
title: >-
  Automatically dismiss review notifications when an edit is approved or
  declined
description: >-
  When a reviewer approves or declines a suggested edit, please automatically
  dismiss the matching review request from every reviewer’s Inbox and update any
  unread counts. On Wiki.js 3.10.1, I declined…
published: true
date: '2026-12-18T01:54:46.348Z'
tags:
  - misc
editor: markdown
dateCreated: '2026-12-17T19:32:26.188Z'
---

When a reviewer approves or declines a suggested edit, please automatically dismiss the matching review request from every reviewer’s Inbox and update any unread counts.

On Wiki.js 3.10.1, I declined a suggested edit. The notification stayed in my Inbox. Clicking it confirmed that the suggestion was no longer open for review, but I still had to dismiss it manually. With several edits to review, that means clearing the same work twice.

The [fix for #8330](https://github.com/requarks/wiki/issues/8330) addressed where a completed review link takes you. This request is about clearing the notification itself.

Please match by suggestion ID so that other pending edits on the same page stay visible. Keep the decision history and any outcome notification sent to the person who suggested the edit.
