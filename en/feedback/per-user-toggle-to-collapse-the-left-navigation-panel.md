---
title: Per-user toggle to collapse the left navigation panel
description: >-
  Problem The left navigation panel can be hidden site-wide, but not by
  individual readers. On pages with wide content (tables, code blocks, Mermaid
  diagrams), the panel takes up a lot of horizontal sp…
published: true
date: '2026-12-09T22:41:37.357Z'
tags: []
editor: markdown
dateCreated: '2026-12-09T22:41:37.357Z'
---

Problem
The left navigation panel can be hidden site-wide, but not by individual readers. On pages with wide content (tables, code blocks, Mermaid diagrams), the panel takes up a lot of horizontal space. Some readers want the full width, while others depend on the navigation menu. Today it's all or nothing for every reader.

Proposed solution
A collapse/expand control on the navigation panel, available to every signed-in reader.

Collapsing gives the content area the full width.
The choice is remembered per user, as a profile setting.
Ideally it works together with the existing request for the table of contents: https://docs.js.wiki/feedback/per-user-toggle-to-collapse-the-table-of-contents

Details worth getting right

Don't show the control in the page editor.
Collapsing the page navigation must not hide other drawers that use the same component, such as the glossary term list.
Make it keyboard accessible and labelled for screen readers.
Decide what happens on narrow screens, where the panel is already an overlay.

Alternatives considered
We built a workaround using the Theme → Body HTML injection field: two buttons that toggle CSS classes, with the state saved in the browser's local storage. It works, but it depends on internal class names that may change, and the choice doesn't follow the user across devices.

Willingness to contribute
We're happy to help build or test a native version once the approach is agreed.
