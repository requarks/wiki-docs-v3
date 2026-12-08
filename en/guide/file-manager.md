---
title: File Manager
description: Manage assets and pages
published: true
date: '2026-12-08T23:58:25.282Z'
tags:
  - user-guide
editor: markdown
dateCreated: '2026-08-20T07:53:30.407Z'
---

# Overview

The File Manager lists all pages and assets stored in your wiki site.

![File Manager](/guide/images/file-manager.png =1000x){.decor-shadow .decor-rounded}

> [!TIP]
> Right-click on any item or click the :mdi:dots-vertical: button on its right to view a list of actions you can perform on them.

# Folders

The folder tree is displayed on the left. Click a folder to list sub-folders under it.

To **create a new folder**, either:
- Right-click on the desired parent folder in the left sidebar tree and choose **New Folder** to create one underneath it.
- Click the :mdi:plus-circle-outline: **New** button at the top and select **New Folder** to create one inside the current location.

# Upload Assets

To upload new files, browse to the folder where files should be uploaded and click the :la:cloud-upload-alt: **Upload** button at the top.

# View Options

To change various view options, click the :mdi:view-list-outline: button at the top.

The following options can be changed:

| Property | Description |
| :-- | :-- |
| Browse using... | Whether to view the folder/page titles or paths in both the tree sidebar and the items list. |
| Compact List | Reduce the rows height to view more items at once. |
| Show Folders | Whether to show folders in the items list alongside pages and files. |
| List Folders First | Whether to list folders first, followed by pages and files. |
{.table-leading-col}

# Recycle Bin

Deleted pages can be restored from the **Recycle Bin**.

> [!IMPORTANT]
> You must have the `delete:pages` permission at the path where the page was prior to deletion in order to restore it.

## Restore a page

::block-steps
1. From the **File Manager**, click on **:la:recycle: Recycle Bin** in the lower-left corner.
2. Right-click on the desired page and select **Restore**.
3. Confirm the restore.

> [!NOTE]
> - If a page already exists at the path the page previously was, you'll be prompted to choose another location to restore it to.
> - A page can be restored as long as the page history has not been purged up to the page deletion timestamp. The page history can be purged from the **Administration Area** :la:arrow-right: **Utilities** page.
> - You cannot empty the recycle bin. Unlike a traditional file system, the recycle bin simply shows entries of type "page deletion" from the page history ledger. Purge the page history from the Administration Area to permanently destroy a page *(see previous point)*.
::
