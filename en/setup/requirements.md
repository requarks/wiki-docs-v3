---
title: Requirements
description: Prerequisites to install Wiki.js
published: true
date: '2027-01-01T20:40:23.956Z'
tags:
  - setup
editor: markdown
dateCreated: '2026-08-10T07:51:02.986Z'
---

# Server

Wiki.js runs on virtually any system where Node.js is supported, whether it's in **Docker** / **Kubernetes** or directly on **Linux**, **macOS** and **Windows**.

> [!TIP]
> It's highly recommended to run Wiki.js using **Docker**. It includes all necessary dependencies *(minus the database)* and provides the easiest upgrade path.

:::block-tabs
::block-tab{label="Recommended Specs" header="2" icon="mdi:server"}

### CPU
Wiki.js runs perfectly fine on a single CPU core. However, **2 cores or more are recommended** to fully make use of the background workers. Workers are responsible for maintenance tasks, updates, webhooks, search index rebuild, final page render, etc.

### Memory
Linux systems should have **at least 1GB of RAM** to run Wiki.js. Windows and macOS systems usually require a bit more RAM.

### Disk
Storage requirements are based on the content you will enter. Wikis that consists almost exclusively of text are not likely to exceed a few megabytes. However, as soon as you upload images, videos or other files, you should plan your storage requirements accordingly.

**At least 1 GB of storage** dedicated to Wiki.js is recommended.

> [!NOTE]
> The Wiki.js docker image image is quite large *(~850MB)* as it includes all extensions. This is on top of the recommendations above.

::

::block-tab{label="Internet Access" header="2" icon="mdi:internet"}

Wiki.js requires internet access to perform certain functions. If you block all connections by default via a firewall, you must ensure the following are allowlisted:

### Inbound Connections

Wiki.js listens over HTTP / WebSockets on the port you defined in the `config.yml` file (`3000` by default).

### Outbound Connections

The following endpoints called by Wiki.js for various functions:

| Endpoint | Port | Reason |
| :-- | :-- | :-- |
| `api.github.com` | `443` (HTTPS) | Check for new versions / updates. |
| `github.com` | `443` (HTTPS) | Fetch locales metadata and strings. |
| `api.iconify.design` | `443` (HTTPS) | Fetch and search icon sets. This can be replaced with your own [self-hosted Iconify instance](/setup/custom-iconify-server) via the `config.yml` file. |

> [!IMPORTANT]
> In addition to the endpoints above, you must also allow the endpoints required for the authentication and storage modules you enable. Refer the each module documentation for the endpoints to allow.

> [!TIP] Privacy Focused
> Wiki.js doesn't send any telemetry nor does it make any secret calls. We hate tracking as much as you do.
::
:::

# Hostname

Wiki.js requires a dedicated sub-domain / domain *(e.g. `wiki.example.com`)*.

> [!WARNING]
> You **CANNOT** install Wiki.js to a sub-folder *(e.g. `/wiki/` )* on an existing hostname. This use case is **NOT** supported and [will not be](/admin/faq#why-are-sub-folder-installations-not-supported).

# Database

Wiki.js requires a [PostgreSQL](https://www.postgresql.org) database. It is not part of Wiki.js and it will not be installed for you. You're expected to provide an empty database for Wiki.js to use, and preferably a unique user / pass to connect to it.

Supported versions:

- **PostgreSQL 19**
- **PostgreSQL 18**
- **PostgreSQL 17**

> [!NOTE]
> The `ltree` and `pg_trgm` extensions must be available in your PostgreSQL installation. These extensions are usually included by default in most installations. The official PostgreSQL docker image already includes them.

# Node.js

The [Node.js](https://nodejs.org/) runtime is required and must be installed on the system *(unless using the Docker container image, in which case it is already included)*.

Supported versions:

- **Node.js 26**

> [!WARNING]
> Earlier versions of Node.js are **NOT** compatible and will **NOT** work. Wiki.js requires various features introduced in Node.js 26.

# Supported Browsers

The following browsers are supported:

- Google Chrome *(including Android version)*
- Mozilla Firefox
- Apple Safari *(including iOS version)*

> [!NOTE]
> Only the latest stable version of these browsers are supported.

# Reverse Proxy

If your wiki is going to be behind a reverse proxy (e.g. nginx, Cloudflare Tunnel, etc.), you **MUST** ensure that:

- The following headers are sent to Wiki.js:
  - `Host` *(the original hostname, as entered by the visitor)*
  - `X-Forwarded-Proto`
  - `X-Forwarded-For`
- WebSockets upgrades are allowed through.
- Once Wiki.js is installed, go to **Administration Area** :la:arrow-right: **Security** :la:arrow-right: **Reverse Proxy** and select the option that matches your setup:

| Option | When to use it |
| :-- | :-- |
| No Proxy | Visitors connect directly to the wiki. This is the default. |
| Proxy on the Same Server | The proxy and the wiki are both installed on the same server, without containers. |
| Docker, Kubernetes or a Load Balancer | There is a single proxy and its address can change, e.g. a proxy in a container, an ingress controller or a cloud load balancer. Also use it if only the wiki runs in a container. |
| Proxy on Another Server | The proxy is on its own server, with an address that doesn't change. |
| Cloudflare | Cloudflare connects directly to the wiki, without a tunnel. |
| Cloudflare and Your Own Proxy | Cloudflare connects to your own proxy, which then connects to the wiki. |
| Something Else | Any other setup, e.g. several proxies or another CDN. |
{.table-leading-col}

This is necessary for authentication, rate limiting, audit log and live collaboration to function correctly.

> [!TIP]
> Look at the **What the Wiki Sees** section on the same page before applying your changes. If it shows your own IP address, you selected the right option.

> [!WARNING]
> With the **Docker, Kubernetes or a Load Balancer** option, make sure the wiki can **only** be reached through your proxy. Otherwise, a visitor connecting to it directly can pretend to come from any address.

> [!NOTE]
> If your proxy can't send the original `Host` header, have it set the `X-Forwarded-Host` header instead and enable the **Trust the Forwarded Hostname** option. Leave it disabled in all other cases.

If you selected the wrong option and nobody can login anymore, use the [`set-proxy-trust`](/admin/cli#set-proxy-trust) command to fix it.

See below for example reverse proxy configurations:

### Cloudflare Tunnel

Cloudflare already forwards the necessary headers.

> [!WARNING]
> **DO NOT** select the **Cloudflare** option when using a tunnel, as it's `cloudflared` that connects to the wiki. Select the option based on where `cloudflared` is running instead, e.g. **Proxy on the Same Server**, or **Docker, Kubernetes or a Load Balancer** if it's running in a container.

### NGINX

Here's an example configuration with the necessary headers set:

```nginx linesHighlight="1-4,28-29,32,35-37"
map $http_upgrade $connection_upgrade {
  default upgrade;
  ''      close;
}

server {
  listen 80;
  server_name wiki.example.com;
  return 301 https://$host$request_uri;
}

server {
  listen 443 ssl;
  http2 on;
  server_name wiki.example.com;

  ssl_certificate     /etc/ssl/wiki.example.com/fullchain.pem;
  ssl_certificate_key /etc/ssl/wiki.example.com/privkey.pem;

  # At least the wiki's uploadMaxFileSize (10 MB by default); nginx's own default is 1 MB
  client_max_body_size 10m;

  location / {
    proxy_pass http://127.0.0.1:3000;
    proxy_http_version 1.1;

    # Auth callback URL is built from these
    proxy_set_header Host              $host;
    proxy_set_header X-Forwarded-Proto $scheme;

    # Client address, for rate limiting, the audit log and metrics access
    proxy_set_header X-Forwarded-For   $remote_addr;

    # Websockets: real-time collaboration (/_collab)
    proxy_set_header Upgrade    $http_upgrade;
    proxy_set_header Connection $connection_upgrade;
    proxy_read_timeout 3600s;
  }
}
```

> [!IMPORTANT] Using Cloudflare in front of NGINX?
> Replace `$remote_addr` with `$proxy_add_x_forwarded_for` on the `X-Forwarded-For` line. Otherwise, the wiki sees the address of Cloudflare instead of the visitor's.

