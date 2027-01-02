---
title: Metrics
description: Manage the Prometheus metrics endpoint
published: true
date: '2027-01-02T00:55:26.041Z'
tags:
  - admin
editor: markdown
dateCreated: '2026-08-20T07:02:41.320Z'
---

# Overview

Wiki.js can expose metrics for [Prometheus](https://prometheus.io), or any other tool that can read the Prometheus format. Use them to monitor the health of your wiki, create dashboards and get alerted when something is wrong.

The metrics endpoint is disabled by default. Only users with the `manage:system` permission can change these settings.

# Enable the Endpoint

::block-steps
1. In the **Administration Area** :la:arrow-right: **Metrics** page, review the [configuration](#configuration).
2. If you made any change, click **Apply**.
3. Click the **Activate** button in the top-right corner of the page.
::

The metrics are now available at the address shown under **Endpoint URL**, e.g. `https://wiki.example.com/metrics`.

All changes take effect immediately, without a server restart. Click **Deactivate** to turn off the endpoint.

# Configuration

| Parameter | Description | Default |
| :-- | :-- | :-- |
| Path | The path of the endpoint. It can't start with an underscore `_`. | `/metrics` |
| Allow unauthenticated access for | Who can read the metrics without credentials. See [Access](#access) below. | **Local** and **Internal / Private IPs** |
| Included metrics | Which groups of metrics to include. At least one is required. See [Available Metrics](#available-metrics) below. | **Runtime** |
{.table-leading-col}

The **Preview** section shows the metrics for the options currently selected, even if the endpoint is disabled.

> [!NOTE]
> While the endpoint is enabled, a wiki page at the same path can't be viewed. Use a different path if you already have a page there.

# Access

Requests from the following addresses don't need any credentials when the option is selected:

| Option | Addresses | Default |
| :-- | :-- | :-- |
| Local | The server the wiki is running on, e.g. `127.0.0.1` and `::1`. | :white_check_mark: |
| Internal / Private IPs | Private networks, e.g. `10.0.0.0/8`, `172.16.0.0/12` and `192.168.0.0/16`. | :white_check_mark: |
| External IPs | Any other address. | :x: |
{.table-leading-col}

All other requests must be [authenticated](#authentication).

> [!WARNING]
> If your wiki is behind a reverse proxy, you **MUST** select the option that matches your setup under **Administration Area** :la:arrow-right: **Security** :la:arrow-right: [**Reverse Proxy**](/admin/security#reverse-proxy) first. Otherwise, all requests appear to come from the proxy. As its address is usually a local or private one, **anyone could read the metrics**.

> [!CAUTION]
> Selecting **External IPs** lets anyone who can reach your wiki read the metrics. Use an API key instead.

## Authentication

Use an API key with the `read:metrics` permission:

::block-steps
1. Create a [group](/admin/groups) with only the `read:metrics` permission.
2. In the **Administration Area** :la:arrow-right: **API Access** page, make sure the API is enabled.
3. [Create an API key](/dev/api#create-api-key) and select the group you just created.
4. Send the key in the `Authorization` header of each request:
::

```yaml
Authorization: Bearer eyJhbGciOi...
```

> [!NOTE]
> - [Personal access tokens](/guide/profile#personal-access-tokens) can't be used for metrics.
> - Users with the `read:metrics` permission can also open the endpoint in their browser while logged in.

# Configure Prometheus

Add your wiki to the `scrape_configs` section of your Prometheus configuration:

```yaml title="prometheus.yml"
scrape_configs:
  - job_name: wikijs
    scheme: https
    metrics_path: /metrics
    scrape_interval: 1m
    authorization:
      credentials: eyJhbGciOi...
    static_configs:
      - targets:
          - wiki.example.com
```

- Remove the `authorization` section if Prometheus connects from an address that doesn't need credentials.
- To connect directly to the wiki instead of through a reverse proxy, set the `scheme` to `http` and include the port in the target, e.g. `10.0.0.5:3000`.

## Multiple Instances

If you run [multiple instances](/admin/instances) of Wiki.js, add each one as a target using its own address. A load balancer would send each request to a different instance, mixing up their metrics.

**Runtime** metrics are specific to each instance. **Wiki** metrics are the same on all instances, except for `wiki_info` and `wiki_start_time_seconds`. Don't add them up across instances.

# Available Metrics

## Runtime

Information about the Node.js process of the instance answering the request.

| Metrics | Description |
| :-- | :-- |
| `process_cpu_*` | CPU time used. |
| `process_resident_memory_bytes` | Memory used by the process. |
| `process_start_time_seconds` | When the process was started. |
| `process_open_fds`, `process_max_fds` | Number of open files and the maximum allowed. |
| `nodejs_heap_*`, `nodejs_external_memory_bytes` | Details about the memory used by Node.js. |
| `nodejs_eventloop_*` | Delay and usage of the event loop. A high delay means the instance is overloaded. |
| `nodejs_gc_duration_seconds` | Time spent on garbage collection. |
| `nodejs_active_*` | Number of active resources, handles and requests. |
| `nodejs_version_info` | The version of Node.js. |
{.table-leading-col}

## Wiki

Information about the content and the activity of your wiki.

> [!IMPORTANT]
> About a dozen database queries are needed each time these metrics are read. Avoid a short scrape interval and leave this group disabled if you don't need it.

| Metric | Description |
| :-- | :-- |
| `wiki_info` | The Wiki.js version and the ID of the instance, as labels. The value is always `1`. |
| `wiki_start_time_seconds` | When the instance finished starting. |
| `wiki_pages_total` | Number of pages, across all sites and locales. |
| `wiki_assets_total` | Number of uploaded files. |
| `wiki_assets_size_bytes` | Total size of uploaded files. |
| `wiki_tags_total` | Number of tags. |
| `wiki_users_total` | Number of users, excluding system accounts. |
| `wiki_users_active_total` | Number of users allowed to log in, excluding system accounts. |
| `wiki_groups_total` | Number of groups. |
| `wiki_sites_total` | Number of sites. |
| `wiki_page_edit_submissions_pending` | Number of edit suggestions waiting for a review. |
| `wiki_jobs_queued` | Number of jobs waiting to run. |
| `wiki_jobs_active` | Number of jobs currently running. |
| `wiki_scheduler_healthy` | `1` if the [scheduler](/admin/scheduler) is working properly, `0` otherwise. |
{.table-leading-col}

> [!TIP]
> Create an alert for when `wiki_scheduler_healthy` is `0`. Scheduled tasks are no longer running when this happens.

