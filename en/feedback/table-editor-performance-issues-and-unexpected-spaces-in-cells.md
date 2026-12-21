---
title: Table Editor - Performance Issues and Unexpected Spaces in Cells
description: >-
  We frequently work with large tables in Wiki.js, and we have noticed two
  issues with the table editor. Performance issues with large tables When a
  table contains more than approximately 100 rows, the…
published: true
date: '2026-12-21T07:08:16.604Z'
tags: []
editor: markdown
dateCreated: '2026-12-21T07:08:16.604Z'
---

We frequently work with large tables in Wiki.js, and we have noticed two issues with the table editor.

**1. Performance issues with large tables**

When a table contains more than approximately 100 rows, the editor becomes extremely slow.

- Loading a page containing a large table takes significantly longer.
- Editing the content of cells becomes very slow.
- Navigating between cells is sluggish, making it difficult to work efficiently with larger tables.

It would be great if the performance of the table editor could be improved, especially when working with tables containing hundreds of rows.

**2. Unexpected spaces inserted into table cells**

We have also noticed a strange issue when navigating between cells in a table.

Sometimes, seemingly at random, the editor automatically inserts an extra space at the beginning of a cell's content, even though we haven't typed any spaces.

This can happen while simply moving between cells, without intentionally modifying their content.

Over time, this can lead to unwanted changes in the table data.

**Expected behavior:**
- Large tables should remain responsive during loading, navigation, and editing.
- Navigating between cells should never modify their content unless the user explicitly makes a change.
- The editor should not automatically insert spaces into existing cell content.

Improving these issues would make working with large tables much more reliable and efficient.
