---
title: Allow MCP to read and set References in glossary entries
description: >-
  The built-in MCP glossary tools do not expose a term's References, although
  the glossary supports them in the UI. Current behavior (checked in the 3.14.0
  source) lookupterm does not return references…
published: true
date: '2026-12-31T06:09:14.263Z'
tags: []
editor: markdown
dateCreated: '2026-12-31T06:09:14.263Z'
---

The built-in MCP glossary tools do not expose a term's References, although the glossary supports them in the UI.

**Current behavior (checked in the 3.14.0 source)**

- `lookup_term` does not return references.
- `define_term` and `update_term` have no `references` parameter. `update_term` only keeps the existing ones unchanged.

References set in the UI are therefore invisible to assistants, and assistants cannot add them.

**Proposed behavior**

- `lookup_term` returns `references` (url and label).
- `define_term` and `update_term` accept `references` with the same validation as the UI (`http:`/`https:` only, optional label, max 20).

**Use case**

Our documentation guideline asks for one official link (website or source repository) per company, product or service term. An assistant that maintains the glossary has to hand this step back to a person.

This is similar to the completed idea [Allow MCP to control Case Sensitivity in glossary entries](https://docs.js.wiki/feedback/allow-mcp-to-control-case-sensitivity-in-glossary-entries).

*Drafted with the help of an AI assistant (Claude), and reviewed by me before submitting.*
