---
title: 'File manager: sort assets by date (created / updated), not only by name'
description: >-
  Problem The file manager (used to pick images and files in the page editor)
  lists assets only by name, ascending. The View Options menu offers Browse
  using..., Compact List, Show Folders and List Fol…
published: true
date: '2026-12-11T23:41:12.701Z'
tags:
  - file-manager
editor: markdown
dateCreated: '2026-12-10T17:27:15.778Z'
---

**Problem**

The file manager (used to pick images and files in the page editor) lists assets only by name, ascending. The View Options menu offers Browse using..., Compact List, Show Folders and List Folders First. There is no sort by date. In a folder with many similarly named files, finding a recently uploaded file means searching by name.

**What I would like**

A sort option in the file manager with at least: name, date created, date last updated, and ascending / descending.

**Notes**

- Observed on Wiki.js 3.9.0 (ghcr.io/requarks/wiki:3.9.0). The 3.x development branch (scarlett) has no sort option either.
- The tree API already accepts sorting: orderBy (createdAt, fileName, title, updatedAt) and orderByDirection. The file manager does not send orderBy when it lists a folder.
- Asset items already carry createdAt and updatedAt.

**Implementation on a fork branch**

A working change is on a fork branch: https://github.com/RogersonLogicbox/wiki/tree/file-manager-sort-order

Compare against scarlett: https://github.com/requarks/wiki/compare/scarlett...RogersonLogicbox:file-manager-sort-order

It adds a Sort By submenu (Name, Date Created, Last Updated) and a Descending toggle to View Options. Sorting runs in the browser and the choice is remembered with the other view options. `vite build` passes on Node 24.20 and oxlint reports nothing. It has not been run in a browser. A pull request was not opened because requarks/wiki only accepts pull requests from collaborators.
