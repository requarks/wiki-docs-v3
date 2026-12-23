---
title: >-
  Drawing editor: default Excalidraw libraries (admin setting) or "Add to
  Excalidraw" support
description: >-
  The library panel in the drawing editor is always empty. The "Browse
  libraries" button opens libraries.excalidraw.com, but clicking "Add to
  Excalidraw" there does not add anything to the wiki. Librar…
published: true
date: '2026-12-23T10:04:15.482Z'
tags:
  - editing
editor: markdown
dateCreated: '2026-12-23T09:57:25.047Z'
---

The library panel in the drawing editor is always empty. The "Browse libraries" button opens libraries.excalidraw.com, but clicking "Add to Excalidraw" there does not add anything to the wiki. Libraries loaded from a file work, but they are gone after reloading the page.

Either of these options would solve it for us:

**Option A: Default libraries, managed by administrators**
- A setting in the administration area, for example "Default libraries", where administrators upload one or more `.excalidrawlib` files per site
- These libraries are available to everyone in the drawing editor
- Only administrators decide what is added, and the files are stored once per site instead of per user

**Option B: Support "Add to Excalidraw"**
- The button adds the selected library to the editor
- Added libraries are kept, for example in the browser, so nothing has to be stored on the server
- Only libraries from libraries.excalidraw.com are allowed, with a confirmation

Option A would already be enough for us and probably avoids most of the security and storage concerns.

**Until then**
It would help to hide the "Browse libraries" button or to show a hint that libraries have to be downloaded and opened as a file. At the moment nothing tells the user why it does not work.

**Why**
Libraries with ready-made icons (servers, databases, cloud services) save a lot of time when drawing architecture diagrams, and shared libraries keep the drawings of a team consistent.
