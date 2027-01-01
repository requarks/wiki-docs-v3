---
title: Modules
description: Develop your own custom modules for Wiki.js
published: true
date: '2027-01-01T20:25:07.489Z'
tags:
  - dev
editor: markdown
dateCreated: '2026-08-15T00:10:18.090Z'
---

# Overview

Modules connect Wiki.js to other services, e.g. to login users, store files or track visitors. Many are included by default, and you can write your own for any service that isn't.

> [!TIP] Module or block?
> A module adds a service to the **whole wiki** and is set up by an administrator. To add something to the **content of a page**, write a [custom block](/dev/blocks) instead.

# How It Works

A module is a directory inside `backend/modules`, grouped by type. The name of the directory is the key of the module and must be unique for its type:

```
backend/modules
├── analytics
│   └── acme
│       ├── definition.yml
│       └── code.yml
└── storage
    └── acme
        ├── definition.yml
        └── storage.ts
```

Every module has a `definition.yml` file, which describes the module and the settings an administrator can change. The form in the administration area is created from it, so there's no interface to write.

The second file is what the module does:

| Type | Second file | What you write |
| :-- | :-- | :-- |
| [Analytics](/dev/modules/analytics) | `code.yml` | The HTML snippet to add to every page. |
| [Authentication](/dev/modules/auth) | `authentication.ts` | The code that logs in a user. |
| [Comments](/dev/modules/comments) | `code.yml` | The HTML snippets of the comments widget. |
| [Storage](/dev/modules/storage) | `storage.ts` | The code that reads and writes files. |
{.table-leading-col}

Modules are loaded when the wiki starts. Restart it after adding or changing a module.

> [!CAUTION]
> Authentication and storage modules run on the server, with full access to your wiki and its data. Only install modules from people you trust.

# Module Types

::block-index{path="dev/modules" columns="1" showIcons="true"}
::

