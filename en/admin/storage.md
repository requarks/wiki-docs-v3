---
title: Storage
description: Choose where the content of your wiki is stored and served from
published: true
date: '2027-01-02T01:25:23.369Z'
tags:
  - admin
editor: markdown
dateCreated: '2026-08-21T07:56:57.036Z'
---

# Overview

The **Storage** page of the **Administration Area** is where you choose where your pages and files are stored, and where files are served from.

By default, everything is stored in the database. You can add other storage targets to:

- Keep a copy of your content somewhere else, such as a Git repository.
- Move your files out of the database, such as to an S3 bucket.
- Edit your content outside of the wiki, using Git.

These settings only apply to the site currently selected in the left sidebar. You need the `manage:storage` permission to change them.

> [!IMPORTANT]
> Click the **Apply** button in the top-right corner to save your changes.

# Targets

A storage target is a location where content is stored. You can enable several targets at the same time. The same content can be stored on more than one.

| Target | Description | Can import | Can serve files |
| :-- | :-- | :-- | :-- |
| [Database](#database) | The PostgreSQL database of your wiki. Always enabled. | :x: | :white_check_mark: |
| [Azure Blob Storage](#azure-blob-storage) | A container in Microsoft Azure. | :x: | :white_check_mark: |
| [Git](#git) | A Git repository, synchronized with a remote such as GitHub or GitLab. | :white_check_mark: | :white_check_mark: |
| [Google Cloud Storage](#google-cloud-storage) | A bucket in Google Cloud. | :x: | :white_check_mark: |
| [Local File System](#local-file-system) | A folder on the server or a network drive. | :white_check_mark: | :white_check_mark: |
| [S3 Object Storage](#s3-object-storage) | A bucket in Amazon S3 or any compatible service, such as Cloudflare R2 or MinIO. | :x: | :white_check_mark: |
| [SFTP](#sftp) | A folder on a remote server, over SSH. | :white_check_mark: | :x: |
{.table-leading-col}

> [!TIP]
> Need to store content somewhere else? You can [write your own storage module](/dev/modules/storage).

## Enable a Target

::block-steps
1. Select the target in the list.
2. Select the [content types](#content-types) to store on it.
3. Fill in its configuration. See [Available Targets](#available-targets) below.
4. Click **Enable**, then confirm. This also saves any other change you made on the page.
5. Copy your existing content to the target by running its **Export Everything** action *(**Add Untracked Changes** for Git)*.
::

> [!IMPORTANT]
> Enabling a target only affects content created or modified from now on. Your existing content is **NOT** copied until you run the action in the last step.

## Content Types

Select which types of content are stored on each target:

| Content Type | Description |
| :-- | :-- |
| Pages | The source of your pages. |
| Images | Image files, such as JPG, PNG, GIF, WebP and SVG. |
| Documents | Text and office documents, such as PDF, TXT, Word, Excel and PowerPoint. |
| Others | Any other file. |
| Large Files | Any file that reaches the [Large File Size Threshold](#configuration), regardless of its type. |
{.table-leading-col}

- **Pages** are always stored in the database. Other targets only receive a copy.
- **Files** are stored on all the targets where their content type is selected. If one of them can't store the file, the upload fails.

> [!CAUTION]
> The wiki only looks for a file on the enabled targets where its content type is selected. Before you disable a target or clear a content type, make sure that the files are also stored on another target. Otherwise, they will no longer be available.
>
> The same applies when you change the **Large File Size Threshold**, as some files will then have a different content type.

If one of these changes affects existing files, you're asked to confirm before it's saved. The number of files is displayed for each case:

| Message | What to do |
| :-- | :-- |
| Files will no longer be available | No other target has these files. Click **Go Back** and copy them to another target first. |
| Files will only be available if they were already copied to another target | Another target stores this content type, but the wiki can't tell if it has the older files. If you're not sure, click **Go Back** and run its **Export Everything** action first *(**Add Untracked Changes** for Git)*. |
{.table-leading-col}

No file is deleted if you click **Save Anyway**. Undo the change to make the files available again.

> [!NOTE]
> There is no confirmation when you change the location of a target, such as its bucket or folder, or one of the prefix options in the [Configuration](#configuration) tab. Files that are only stored at the previous location will no longer be available, unless you move them yourself.

## Actions

The actions you can run depend on the target. They are only available once the target is enabled.

| Action | Description | Targets |
| :-- | :-- | :-- |
| Export Everything | Copy all your existing content to the target, replacing the files already there. Nothing is removed from the wiki. | All except Database and Git |
| Import Everything | Add the content of the target to the wiki. Content that already exists in the wiki is not modified, except when using [Git](#git). | Local File System, SFTP, Git |
| Import Everything and Overwrite | Same as above, but content that already exists in the wiki is replaced. | Local File System, SFTP |
| Forget Host Key | Forget the identity of the SSH server, when its key was replaced. The next key it presents is then trusted. | Git, SFTP |
{.table-leading-col}

The other actions are described in the [Database](#database) and [Git](#git) sections.

> [!WARNING]
> When an import replaces a page, the previous version is kept in the [page history](/guide/history). Files don't have a history, so the previous file is lost.

## Status

The status of a target is displayed on the right side of the page:

| Status | Description |
| :-- | :-- |
| Healthy | No problem was detected the last time the target was used. |
| Degraded | Something failed, but users were not affected. For example, the copy of a page couldn't be saved. |
| Error | Something failed, such as an upload or a synchronization. |
| No content type | The target is enabled, but no content type is selected. |
| Not in use | The target is disabled. |
{.table-leading-col}

The error message is displayed below the status. It's cleared automatically the next time the target works.

> [!NOTE]
> The status is only updated when the target is used. A target you just enabled is always **Healthy**, even if its configuration is wrong. Run an action or upload a file to test it.

# Content Delivery

When a file is stored on several targets, use the **Content Delivery** tab to select which one it's served from. Files are served from the database, unless you select something else.

Only the enabled targets that store the content type can be selected. Pages are always served from the database.

> [!NOTE]
> If a file can't be found on the selected target, the wiki looks for it on the other targets.

## Direct Access

Azure Blob Storage, Google Cloud Storage and S3 can send files directly to your users. This is set in the **Content Delivery Configuration** section of the target:

| Option | Description |
| :-- | :-- |
| Asset Streaming | The wiki downloads the file from the provider, then sends it to the user. This is the default. |
| Direct Access via Presigned URLs | The user is redirected to a temporary link and downloads the file directly from the provider. This is faster and reduces the load on your server. |
{.table-leading-col}

The following options are available when using direct access:

| Option | Description | Default |
| :-- | :-- | :-- |
| Custom Base URL | Use your own domain in the links, e.g. `https://files.example.com`. This domain must point to the bucket without changing the hostname of the request. Services that do, such as CloudFront, are not supported. | |
| Link Expiration | How long a link can be used, e.g. `5m` or `1h`. Maximum 7 days. | `5m` |
{.table-leading-col}

> [!WARNING]
> Anyone who has the link can download the file until it expires, even if they don't have access to it in the wiki. Use a short expiration.

# Configuration

The options in the **Configuration** tab apply to all the targets of the site.

| Option | Description | Default |
| :-- | :-- | :-- |
| Large File Size Threshold | Files of this size or more use the **Large Files** content type. | `25MB` |
| Sync Interval | How often targets are synchronized with their remote, in minutes or hours, e.g. `5m` or `1h`. Only used by Git. | `5m` |
| Add Site ID Prefix | Store content in a folder named after the ID of the site. Turn on if several sites use the same location. | :x: |
| Add Locale Prefix | Store content in a folder for each locale, e.g. `en`. When off, only the content in the primary locale is stored. | :white_check_mark: |
| Strip Leading H1 and Use as Page Title | When importing a Markdown or AsciiDoc page that starts with a main heading, use it as the title of the page and remove it from the content. It's added back when the page is stored. | :x: |
| Map README to Home | Use the README file at the root as the home page, and store the home page as a README file. Only for Markdown and AsciiDoc. | :x: |
| Failed Direct Links | What to do when a [direct link](#direct-access) can't be created. Either send the file through the wiki or return an error. | **Fallback to asset streaming** |
{.table-leading-col}

> [!IMPORTANT]
> Changing one of the prefix options doesn't move the content that is already stored. Run the **Export Everything** action *(**Add Untracked Changes** for Git)* to store it again at the new location. This only works for files that are also stored on another target, such as the database. Otherwise, you must move them to the new location yourself.

## File Structure

Except in the database, content is stored using the same paths as in your wiki:

```
en/
  home.md
  guides/
    setup.md
    diagram.png
fr/
  home.md
```

Each page includes its information at the top of the file:

```markdown
---
title: Setup Guide
description: How to get started
published: true
date: '2027-01-02T10:00:00.000Z'
tags:
  - guide
editor: markdown
dateCreated: '2026-12-20T10:00:00.000Z'
---

Content of the page...
```

When importing, a file becomes a page if one of the following is true. Otherwise, it's imported as a file.

- Its extension is one of the **Page Extensions** set in the [General](/admin/general#url-handling) page.
- It has an `editor` property, like in the example above.

Files and folders starting with a dot, such as `.github`, are ignored.

# Available Targets

> [!NOTE] Security Restrictions
> For security reasons, targets can't connect to your private network, use the credentials of the server or write outside of the data directory by default. An administrator with the `manage:system` permission can allow it in the [Security](/admin/security#storage) page.

Passwords and keys are hidden once saved. You must enter them again if you change the server they are used for.

## Database

The database has no configuration and can't be disabled.

> [!TIP]
> Storing large files in the database can cause performance issues. Consider using another target for these.

### Move Files out of the Database

Files that are already in the database stay there, even after you enable another target. To move them:

::block-steps
1. Make a backup of your database.
2. [Enable another target](#enable-a-target) and select the content types to move.
3. Run the **Export Everything** action on this target *(**Add Untracked Changes** for Git)*.
4. In the **Content Delivery** tab, select this target for these content types, then click **Apply**.
5. Select the **Database** target, clear these content types, then click **Apply**.
6. Run the **Offload Unchecked Content Types** action. Each file is verified on the other target before it's removed from the database.
::

File names, folders and thumbnails always stay in the database.

## Azure Blob Storage

| Option | Description | Default |
| :-- | :-- | :-- |
| Account Name | The name of your storage account. | |
| Account Access Key | Either key 1 or key 2 of the storage account. | |
| Container Name | The container to store content in. It's created if it doesn't exist. | `wiki` |
| Path Prefix | Store content in this folder of the container, e.g. `apps/docs`. Leave empty to use the root. | |
| Access Tier | The access tier of new files. Use **Hot** if your files are served from this target. | **Cool** |
{.table-leading-col}

> [!CAUTION]
> Don't use the **Archive** tier if your files are served from this target. Azure doesn't allow archived files to be read until they are restored.

## Git

Each change made in the wiki is saved as a commit, using the name and email of the user who made it. Commits are sent to the remote repository at each [sync interval](#configuration), not right away.

> [!IMPORTANT]
> Git must be installed on the server. It's already included in the docker image. See [Extensions](/admin/extensions).

::block-steps
1. Create a repository at your Git provider, such as GitHub or GitLab.
2. Create an SSH key **without a passphrase** and add the public key to the repository. It must have write access, unless you use the **Pull only** mode.
3. Fill in the configuration below and click **Enable**.
4. Run the **Force Sync** action to check that the connection works.
5. Run one of the following actions:
    - **Add Untracked Changes** to copy the existing content of your wiki to the repository.
    - **Import Everything** to add the existing content of the repository to your wiki.
::

| Option | Description | Default |
| :-- | :-- | :-- |
| Authentication Type | Use **SSH** to connect with a key or **Basic** to connect with a username and password. | **SSH** |
| Repository URI | The address of the repository, e.g. `git@github.com:org/repo.git` for SSH or `https://github.com/org/repo.git` for basic. | |
| Branch | The branch to use. | `main` |
| Sync Direction | [See below](#sync-direction). | **Sync** |
| SSH Private Key Mode | Enter the key directly or use a file on the server. Using a file must be allowed in the [Security](/admin/security#storage) page. | **Inline Contents** |
| SSH Private Key Path | The path of the key file, when using the **File Path** mode. | |
| SSH Private Key Contents | The private key, when using the **Inline Contents** mode. | |
| Verify SSL Certificate | Check the certificate of the server when using `https://`. | :white_check_mark: |
| Accept Any Host Key | [See below](#ssh-host-keys). | :x: |
| Known Host Keys | [See below](#ssh-host-keys). | |
| Username | The username, for basic authentication. | |
| Password / PAT | The password or personal access token, for basic authentication. | |
| Always Commit as the Default Author | Don't include the names and emails of your users in the commits. Turn on if the repository is public. | :x: |
| Default Author Name | The name used when a change wasn't made by a single user, or for all commits if the option above is on. | `Wiki.js` |
| Default Author Email | The email used in the same cases. | `wiki@example.com` |
| Local Repository Path | The folder where the local copy of the repository is kept. Each site must use a different folder. | `./data/repo` |
{.table-leading-col}

> [!NOTE]
> If you leave the **Repository URI** empty, commits only exist on the server. This requires a persistent volume and a single instance.

### Sync Direction

| Option | Description |
| :-- | :-- |
| Sync | Changes are sent in both directions. If the same content was modified on both sides, the version from the repository is usually kept. |
| Push only | Changes are only sent from the wiki to the repository. Changes made directly in the repository are overwritten. |
| Pull only | Changes are only sent from the repository to the wiki. Changes made in the wiki are never sent to the repository. |
{.table-leading-col}

> [!WARNING]
> In the **Sync** and **Pull only** modes, anyone who can push to the repository can create, modify and delete content in your wiki. This includes locked pages.

### Git Actions

| Action | Description |
| :-- | :-- |
| Force Sync | Synchronize now, without waiting for the next sync interval. |
| Add Untracked Changes | Add all the content that isn't in the repository yet, then synchronize. |
| Import Everything | Add all the content of the repository, as of the last sync, to the wiki. Content that already exists in the wiki is replaced, unless it has changes that are not synchronized yet. |
| Purge Local Repository | Delete the local copy of the repository. It's downloaded again on the next sync. |
{.table-leading-col}

> [!CAUTION]
> Don't use **Purge Local Repository** if the **Repository URI** is empty. The local copy is then the only one and its history is lost.

## Google Cloud Storage

| Option | Description | Default |
| :-- | :-- | :-- |
| Project ID | The ID of your project. Optional if it's already included in the JSON credentials. | |
| JSON Credentials | The contents of the JSON key file of a service account. It must have the **Storage Object Admin** role on the bucket. | |
| Bucket Name | The bucket to store content in. It must already exist. | |
| Path Prefix | Store content in this folder of the bucket, e.g. `apps/docs`. Leave empty to use the root. | |
| Storage Class | The storage class of new files. | **Standard** |
{.table-leading-col}

## Local File System

| Option | Description | Default |
| :-- | :-- | :-- |
| Path | The folder to store content in. Each site must use a different folder. Relative paths start from the folder where Wiki.js is installed. | `./data/content` |
{.table-leading-col}

> [!IMPORTANT]
> - When using Docker, mount a volume for this folder *(`/wiki/data/content` by default)*. Otherwise, you could lose its content when the container is replaced.
> - If you run multiple instances, all of them must have access to the same folder, such as a network drive.

> [!NOTE]
> Changes made directly to the files are not detected. Use the **Import Everything** actions to add them to the wiki or use [Git](#git) instead.

## S3 Object Storage

| Option | Description | Default |
| :-- | :-- | :-- |
| Endpoint | The address of the service. Leave empty for Amazon S3. | |
| Region | The region of the bucket. Use `auto` for Cloudflare R2. | `us-east-1` |
| Bucket Name | The bucket to store content in. It must already exist. | |
| Path Prefix | Store content in this folder of the bucket, e.g. `apps/docs`. Leave empty to use the root. | |
| Access Key ID | The ID of the access key. | |
| Secret Access Key | The secret of the access key. | |
| Storage Class | The storage class of new files. Leave to **Standard** if you're not using Amazon S3. | **Standard** |
| Force Path Style | Use the name of the bucket in the path instead of the hostname. Required by MinIO and some other self-hosted services. | :x: |
{.table-leading-col}

Examples of endpoints:

| Service | Endpoint |
| :-- | :-- |
| Amazon S3 | *(empty)* |
| Cloudflare R2 | `https://<account>.r2.cloudflarestorage.com` |
| DigitalOcean Spaces | `https://nyc3.digitaloceanspaces.com` |
{.table-leading-col}

> [!CAUTION]
> Don't use the **Glacier Flexible Retrieval** or **Glacier Deep Archive** storage classes if your files are served from this target. Amazon doesn't allow these files to be read until they are restored.

## SFTP

Files can't be served from this target. Use it to keep a copy of your content.

| Option | Description | Default |
| :-- | :-- | :-- |
| Host | The hostname or IP address of the server. | |
| Port | The SSH port of the server. | `22` |
| Authentication Method | Connect using a **Private Key** *(recommended)* or a **Password**. | **Private Key** |
| Username | The user to connect with. | |
| Private Key Contents | The private key, including the `BEGIN` and `END` lines. | |
| Private Key Passphrase | The passphrase of the private key, if it has one. | |
| Password | The password, when using the **Password** method. | |
| Accept Any Host Key | [See below](#ssh-host-keys). | :x: |
| Known Host Keys | [See below](#ssh-host-keys). | |
| Base Directory Path | The folder to store content in. It must already exist and the user must be able to write to it. Each site must use a different folder, unless **Add Site ID Prefix** is on. | `/var/wiki` |
{.table-leading-col}

## SSH Host Keys

Git *(over SSH)* and SFTP servers are identified by their host key. This makes sure that your content and credentials are not sent to another server.

- **By default**, the key presented on the first connection is trusted and remembered. If the server presents a different key later, the connection is refused. If you know that the key was replaced, run the **Forget Host Key** action.
- **Known Host Keys**: Enter the keys yourself, one per line, as displayed by the `ssh-keyscan` command. Only these keys are then accepted.
- **Accept Any Host Key**: Don't check the key at all. This is not recommended and must be allowed in the [Security](/admin/security#storage) page.

