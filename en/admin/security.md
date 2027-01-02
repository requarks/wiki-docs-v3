---
title: Security
description: Configure security settings
published: true
date: '2027-01-02T00:41:20.632Z'
tags:
  - admin
editor: markdown
dateCreated: '2026-08-20T07:04:19.546Z'
---

# Overview

The **Security** page controls how the wiki protects itself and its visitors. The settings apply to every site and can only be changed by users with the `manage:system` permission.

The default values are safe for most installations. If your wiki is behind a reverse proxy, the [Reverse Proxy](#reverse-proxy) tab is the one setting you **MUST** look at.

> [!WARNING]
> Make sure to understand the implications before turning on / off a security feature.

Changes apply as soon as you click **Apply**, except for the settings marked with :la:redo-alt: below. These only take effect after a server restart. If you run multiple instances, restart all of them.

# General

## Security

| Parameter | Description | Default |
| :-- | :-- | :-- |
| Enforce Same-Origin Referrer Policy :la:redo-alt: | When enabled, browsers only send the address of the current page along with requests to the wiki itself, never to other websites. When disabled, it's not sent at all. | :white_check_mark: |
| Block Open Redirect | Reserved for future use. This option currently has no effect. | :white_check_mark: |
| Force Asset Download for Unsafe Extensions | Files that are not images are downloaded instead of being opened in the browser. This prevents malicious files from running in the browser of your visitors. | :white_check_mark: |
| Refuse Unknown Hostnames | Only answer API requests sent to the hostname of one of your sites. This prevents a malicious website from reading your wiki through the browser of a visitor. Requests using an API key or a personal access token are always accepted. | :white_check_mark: |
{.table-leading-col}

> [!NOTE]
> - **Refuse Unknown Hostnames** has no effect if one of your sites uses the wildcard hostname (`*`), as it accepts any hostname.
> - Behind a reverse proxy, the original `Host` header must be passed to the wiki for this option to work.
> - This option is disabled on installations upgraded from a version that didn't have it. Enabling it is recommended.

## Embedding

Choose which websites can display your wiki inside a frame. Keeping this narrow protects your visitors from clickjacking, where a malicious website tricks them into clicking on something they can't see.

| Option | Description |
| :-- | :-- |
| Nobody | The wiki can't be displayed inside a frame. This is the default. |
| This wiki only | Only the wiki itself can display its pages inside a frame. |
| This wiki and these origins | The wiki itself and the websites you enter under **Allowed Origins**. |
{.table-leading-col}

Enter one origin per line, including `https://` but without a path. Use a wildcard to allow every subdomain:

```text title="Allowed Origins"
https://intranet.example.com
https://*.example.org
```

## Uploads

| Parameter | Description | Default |
| :-- | :-- | :-- |
| Max Upload Size :la:redo-alt: | The maximum size of a single file, e.g. `50 MB`. | `10 MB` |
| Max Files per Upload | Reserved for future use. This option currently has no effect. | `20` |
| Scan and Sanitize SVG Uploads | Remove scripts and any other unsafe content from SVG files when they are uploaded. Files uploaded before enabling this option are not changed. | :white_check_mark: |
{.table-leading-col}

> [!IMPORTANT]
> These settings only affect Wiki.js. If you're using a reverse proxy, you must also increase its own upload limit to match *(e.g. `client_max_body_size` for NGINX)*.

## CORS

CORS (Cross-Origin Resource Sharing) lets the scripts of other websites call the API of your wiki from the browser. Leave it off unless you're building a web application that needs it. It's not required for applications that call the API from a server.

| CORS Mode :la:redo-alt: | Description |
| :-- | :-- |
| Off / Same-Origin | Only the wiki itself can call the API from the browser. This is the default. |
| Reflect Request Origin | Any website can call the API from the browser. |
| Hostnames Whitelist | Only the websites you enter can call the API from the browser, one per line. |
| Regex Pattern Match | Only the websites matching a regular expression can call the API from the browser. |
{.table-leading-col}

> [!IMPORTANT]
> - For **Hostnames Whitelist**, enter a hostname, e.g. `app.example.com`. Only HTTPS is allowed, unless you start the entry with `http://`, e.g. `http://localhost:8080`. Include the port if it's not the default one. Subdomains must be entered separately, as paths and wildcards are not supported.
> - For **Regex Pattern Match**, the pattern is compared to the full origin, e.g. `https://app.example.com`. Always start it with `^` and end it with `$`, e.g. `^https://[a-z]+\.example\.com$`. Otherwise, a website such as `https://app.example.com.malicious.site` could match as well.

## HSTS

HSTS (HTTP Strict Transport Security) tells browsers to always use HTTPS to connect to your wiki, even if the visitor enters an `http://` address.

| Parameter | Description | Default |
| :-- | :-- | :-- |
| Enforce HSTS :la:redo-alt: | Whether to enable HSTS. Your wiki must already be available over HTTPS. | :x: |
| HSTS Max Age :la:redo-alt: | How long browsers must remember to only use HTTPS, from 5 minutes to 2 years. | |
{.table-leading-col}

> [!CAUTION]
> - HSTS also applies to **all the subdomains** of your wiki's hostname. Make sure they are all available over HTTPS. For example, if your wiki is at `example.com`, then `shop.example.com` is affected as well.
> - Browsers remember this setting for its full duration, even if you turn it off. Start with a short duration and increase it once you know that everything works.

# Reverse Proxy

When the wiki is behind a reverse proxy, all visitors appear to come from the address of the proxy. Select the option that matches your setup under **How Do Visitors Reach This Wiki?** so that the wiki knows their real address. This is necessary for rate limiting, the audit log and authentication to function correctly.

| Option | When to use it |
| :-- | :-- |
| No Proxy | Visitors connect directly to the wiki. This is the default. |
| Proxy on the Same Server | The proxy and the wiki are both installed on the same server, without containers. |
| Docker, Kubernetes or a Load Balancer | There is a single proxy and its address can change, e.g. a proxy in a container, an ingress controller or a cloud load balancer. |
| Proxy on Another Server | The proxy is on its own server, with an address that doesn't change. Enter it under **Proxy Addresses**. |
| Cloudflare | Cloudflare connects directly to the wiki, without a tunnel. |
| Cloudflare and Your Own Proxy | Cloudflare connects to your own proxy, which then connects to the wiki. Enter the address of your proxy under **Proxy Addresses**. |
| Something Else | Any other setup. Choose to trust proxies by address or by number. |
{.table-leading-col}

An option is marked with **Matches your connection** when it fits the way you're currently connected to the wiki.

Refer to the [Reverse Proxy](/setup/requirements#reverse-proxy) section of the requirements for the headers your proxy must send and example configurations.

> [!WARNING]
> With the **Docker, Kubernetes or a Load Balancer** option, make sure the wiki can **only** be reached through your proxy. Otherwise, a visitor connecting to it directly can pretend to come from any address.

## Trust the Forwarded Hostname

Use the hostname from the `X-Forwarded-Host` header instead of the `Host` header. Only enable this option if your proxy can't send the original `Host` header **and** sets the `X-Forwarded-Host` header itself. Many proxies pass on the value sent by the visitor, who could then use any hostname.

## What the Wiki Sees

This section shows your own request, using the option currently selected. Make sure that **Your address** is your own IP address and not the one of your proxy **before** clicking **Apply**.

> [!TIP]
> If nobody can login anymore because the wrong option was selected, use the [`set-proxy-trust`](/admin/cli#set-proxy-trust) command to fix it.

# Outbound Access

These settings limit what the wiki can connect to. They prevent someone who is allowed to configure a storage target or a webhook from using the wiki to reach your internal network.

They are all disabled by default. Only enable the ones you need.

> [!NOTE]
> The metadata service of cloud providers *(e.g. `169.254.169.254`)* can never be reached by storage targets and webhooks, regardless of these settings.

## Storage

| Parameter | Description |
| :-- | :-- |
| Allow Use of Local Credentials / Environment Variables | Let storage targets with no credentials use the ones of the server, e.g. an IAM role, a managed identity, environment variables or the SSH keys of the server. |
| Allow Private IPs as Targets | Let storage targets connect to your private network, e.g. a MinIO, Git or SFTP server. |
| Allow Loopback IPs as Targets | Let storage targets connect to the server the wiki is running on. |
| Allow Local Paths Outside the Data Directory | Let storage targets write to any folder on the server, instead of only inside the data directory of the wiki. The installation folder of the wiki can never be used. |
| Allow Accepting Any SSH Host Key | Let Git and SFTP targets connect without verifying the identity of the server. Someone able to impersonate that server could then receive your content and credentials. |
{.table-leading-col}

## Webhooks

| Parameter | Description |
| :-- | :-- |
| Allow Private IPs as Webhook Destinations | Let [webhooks](/admin/webhooks) call an endpoint on your private network. |
| Allow Loopback IPs as Webhook Destinations | Let [webhooks](/admin/webhooks) call an endpoint on the server the wiki is running on. |
{.table-leading-col}

## Outbound Requests

The wiki sometimes downloads a file from an address it was given by someone else, e.g. a profile picture from an identity provider or an image during an import. Only public addresses are allowed by default.

To allow private addresses, enter them under **Allow Fetching from Private IPs**, one per line. Both single addresses and CIDR ranges are accepted:

```text title="Allow Fetching from Private IPs"
10.0.0.5
10.20.0.0/16
```

# Content Security Policy

A Content Security Policy (CSP) tells browsers where the pages of your wiki can load scripts, styles, images and other resources from. It limits what an attacker can do if they manage to insert malicious code in a page.

| Policy Mode | Description |
| :-- | :-- |
| Off | No policy is sent. This is the default. |
| Report Only | Nothing is blocked. What would have been blocked is listed under **Violation Reports**. |
| Enforce | Anything not allowed by the policy is blocked. |
{.table-leading-col}

What the wiki needs to function is added automatically to the policy, as well as the sources used by the analytics, comments and content blocks enabled on each site. You only need to enter what **else** should be allowed.

## Enable a Policy

::block-steps
1. Click **Use Recommended Policy**. It only allows resources from the wiki itself, as well as images, audio and video from any website using HTTPS.
2. Set the **Policy Mode** to **Report Only** and click **Apply**.
3. Use the wiki normally for a few days. Make sure to visit the pages that embed content from other websites.
4. Look at the **Violation Reports** and add the sources that you recognize and want to allow.
5. Set the **Policy Mode** to **Enforce** and click **Apply**.
::

> [!TIP]
> If the policy prevents the wiki from loading, use the [`reset-security`](/admin/cli#reset-security) command to turn it off.

## Policies

Use the **Simple** view to choose the sources allowed for each type of resource, or the **Advanced** view to write the policy yourself, one directive per line.

| Resource | Directive | What it controls |
| :-- | :-- | :-- |
| Default Sources | `default-src` | Every type of resource that isn't restricted on its own. |
| Scripts | `script-src` | Where scripts can be loaded from. |
| Styles | `style-src` | Where stylesheets can be loaded from. |
| Images | `img-src` | Where images can be loaded from. |
| Fonts | `font-src` | Where web fonts can be loaded from. |
| Connections | `connect-src` | Which servers scripts can connect to. |
| Embedded Frames | `frame-src` | Which websites can be embedded in a page, e.g. a form or a map. |
| Audio and Video | `media-src` | Where audio and video can be played from. |
| Plugins | `object-src` | Where `<object>` and `<embed>` content can be loaded from. `'none'` is recommended. |
| Base URL | `base-uri` | Which addresses can be used as the base for the relative links of a page. |
| Form Targets | `form-action` | Where forms can be submitted to. |
| Upgrade Insecure Requests | `upgrade-insecure-requests` | Load every `http://` resource using HTTPS instead. Only enable it if everything embedded in your wiki is available over HTTPS. |
{.table-leading-col}

> [!WARNING]
> Avoid allowing `'unsafe-inline'` for scripts. It removes most of the protection offered by the policy.

> [!NOTE]
> The `frame-ancestors` directive can't be entered here. Use the [Embedding](#embedding) setting instead.

## Headers

The **Headers** section shows the exact policy that each site will send, including what was added automatically and why. It's updated as you make changes, before you apply them.

## Violation Reports

This section lists what browsers reported as blocked, or what would have been blocked in **Report Only** mode. Reports are kept for up to 30 days. Click **Clear Reports** to delete them all.

> [!IMPORTANT]
> Anyone can send a report. Never allow a source only because it's listed here. Make sure you know what it is first.

# Rate Limiting

Rate limits prevent someone from repeating the same action too many times, e.g. to guess a password. Anyone who goes over the **Maximum** within the **Time Window** is blocked for the **Ban Duration**. Trying again while blocked doesn't make the ban longer.

Durations are written as a number followed by `s` (seconds), `m` (minutes), `h` (hours) or `d` (days), e.g. `30s`, `5m`, `2h` or `1d`.

| Limit | Counted per | Maximum | Time Window | Ban Duration |
| :-- | :-- | :-- | :-- | :-- |
| **Authentication** |||||
| Limit Authentication Attempts | IP address | `10` | `2m` | `15m` |
| Limit 2FA Codes per Account | Account | `10` | `1h` | `1h` |
| **Pages** |||||
| Limit Page Render Requests | User | `10` | `5m` | `5m` |
| Limit Edit Suggestions | User, or IP address for guests | `1` | `30s` | `30s` |
| **Data Rooms** |||||
| Limit Password Attempts per Link | Link | `60` | `15m` | `15m` |
| Limit Changes | Member, or link for external people | `600` | `1m` | `1m` |
| Limit Renames and Restores | Member, or link for external people | `30` | `1m` | `1m` |
| **MCP** |||||
| Limit Pages Written by AI Assistants | User | `60` | `5m` | `5m` |
| Limit OAuth Client Registrations | IP address | `20` | `1h` | `1h` |
{.table-leading-col}

- **Limit Authentication Attempts** includes logins, 2FA codes, passkeys, password changes from the login screen, unlocking a page and entering a data room. Successful attempts are counted as well.
- Users with the `manage:system` permission are not limited by **Limit Page Render Requests** and **Limit Pages Written by AI Assistants**.
- Users who can review a page are not limited by **Limit Edit Suggestions**.

> [!WARNING]
> - Keep both **Authentication** limits enabled. Without them, passwords and 2FA codes can be guessed as fast as the server can answer.
> - If your wiki is behind a reverse proxy, make sure the [Reverse Proxy](#reverse-proxy) tab is configured correctly. Otherwise, all visitors share the same limit and can be blocked all at once.

## Set on Other Screens

Some limits are set along with the feature they belong to:

| Administration Area | Limit |
| :-- | :-- |
| MCP | How many calls AI assistants can make. |
| SCIM | How many requests an identity provider can make. |
| Comments | How long to wait between two comments. Set for each site. |
| Editors | How long to wait between two ideas submitted to a feedback board, in the settings of the **Feedback** editor. Set for each site. |
{.table-leading-col}
