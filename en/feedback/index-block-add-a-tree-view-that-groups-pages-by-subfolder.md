---
title: 'Index block: add a tree view that groups pages by subfolder'
description: >-
  The problem The v3 index block is a great addition, but it renders its results
  as a flat list. When a section contains subfolders, their pages are not
  grouped or visually separated, so readers can't…
published: true
date: '2026-12-28T16:19:37.584Z'
tags:
  - blocks
editor: markdown
dateCreated: '2026-12-28T11:09:22.831Z'
---

**The problem**

The v3 index block is a great addition, but it renders its results as a flat list. When a section contains subfolders, their pages are not grouped or visually separated, so readers can't see how the section is organized.

**What I'd like**

An optional tree layout for the index block that groups pages by subfolder, as in the image below. It reproduces the layout I currently have in v2 (with custom scripts on page), with sample content:

- Each subfolder is displayed as its own card.
- The card header shows a folder icon, the folder title and the number of pages it contains.
- The pages in that folder are listed under the header, each with its title and description on one line.
- If a page exists at the folder's path, the header uses its title and links to it. Otherwise, it shows the folder name.
- Deeper subfolders are nested inside their parent card, with extra indentation.
- Pages that are not in a subfolder are listed after the folders.

For example, an index block on a `/user-guides` page would look like this:

    📁 Email (3 pages)
       📄 Create a signature — Add your name and contact details
       📄 Set up an out-of-office reply — Before going on leave
       📄 Share a calendar — Give your colleagues access
    📁 Printing (2 pages)
       📄 Add a printer — On your work computer
       📄 Scan to email — Send a document from the printer
    📁 Remote work (1 page)
       📄 Connect to the VPN — Access your files from home
    📄 Contact support — How to get help

**Possible syntax**

    ::block-index{path="user-guides" display="tree"}
    ::

The property name is only a suggestion. The current flat list could remain the default, so existing pages would not change.

Two optional extras would be nice to have:

- a maximum depth for the tree
- collapsible folders, useful for large sections

**Why it matters**

I use this on section landing pages, where it acts as an automatic table of contents. New pages appear in the right place without anyone having to maintain a list of links.

In v2, I built this with a custom script and custom styles added to each page. Having it built into the block would remove the need for per-page scripts and make it available to all editors.

I'm happy to share my v2 code if it would help.

Thank you for your work on v3!
