---
title: Mail Configuration
description: Configure the mail server to send emails from Wiki.js
published: true
date: '2027-01-02T02:18:48.493Z'
tags:
  - admin
editor: markdown
dateCreated: '2026-08-11T05:45:43.835Z'
---

You must configure the access to a mail server in order to receive emails from Wiki.js. This is required to send important emails like password resets, account confirmations, welcome emails, notifications, etc.

At a minimum, a **Sender Email** and a **Host** must be set. No email is sent until both are.

> [!TIP]
> To choose which notifications can be emailed and how often, see [Notifications](/admin/notifications).

# Configuration

| Parameter | Description |
| :-- | :-- |
| Sender Name | Name of the sender for all outgoing emails. |
| Sender Email | Email address of the sender for all outgoing emails. |
| Default Base URL | The address that links in emails point to, e.g. `https://wiki.example.com`. When empty, the hostname of the site is used. |
{.table-leading-col}

> [!IMPORTANT]
> A site using the wildcard hostname (`*`) has no address to link to. Unless you set a **Default Base URL**, its password resets, account confirmations, welcome emails and notifications are **not sent**.

> [!NOTE]
> The **Default Base URL** applies to the emails of every site. If you host multiple sites, leave it empty and give each site its own hostname instead.

# SMTP Settings

| Parameter | Description |
| :-- | :-- |
| Host | Hostname or IP address of the SMTP mail server. |
| Port | Port of the SMTP mail server. Usually `465` (recommended), `587` or `25`. |
| Implicit TLS | Encrypt the connection from the start. Should be enabled when using port `465`, otherwise turned off (`587` or `25`). |
| Use STARTTLS when available | Only shown when **Implicit TLS** is off. Upgrade to an encrypted connection when the server offers it. If turned off, emails and credentials are sent unencrypted. |
| Verify SSL Certificate | Some hosts require SSL certificate checking to be disabled. Leave enabled for proper security. |
| Authentication | How Wiki.js signs in to the SMTP server. See [Authentication](#authentication) below. |
| Client Identifying Name | An optional name to send to the SMTP server to identify your mailer. Leave empty to use the server hostname. For Google Workspace customers, this should be your main domain name. |
{.table-leading-col}

> [!WARNING]
> With **Implicit TLS** off, emails are sent unencrypted if the server doesn't offer STARTTLS, even when **Use STARTTLS when available** is on.

# Authentication

Choose how Wiki.js signs in to the SMTP server:

- [Username & Password](#username-password): Works with most mail servers.
- [Microsoft 365 (OAuth2)](#microsoft-365-oauth2): For Exchange Online mailboxes.
- [Google Workspace (OAuth2)](#google-workspace-oauth2): For Gmail mailboxes of a Google Workspace organization.

When you select Microsoft 365 or Google Workspace while the **Host** is empty, the host, port and encryption settings are filled in for you.

## Username & Password

| Parameter | Description |
| :-- | :-- |
| Username | Username used for authenticating to the SMTP server. Leave empty if the server doesn't require authentication. |
| Password | Password used for authenticating to the SMTP server. |
{.table-leading-col}

## Microsoft 365 (OAuth2)

Wiki.js signs in as an application, using an app registration in Microsoft Entra ID. You need to be an administrator of your Microsoft 365 organization to set it up.

::block-steps
1. Sign in to the [**Microsoft Entra admin center**](https://entra.microsoft.com) and go to **App registrations** in the sidebar.
    1. Click **New registration**.
    1. Give it a **Name** (e.g. `My Wiki Mail`) and select **Single tenant** for the **Supported account types**.
    1. Click **Register**.
    1. On the app's **Overview** page, copy the **Application (client) ID** and the **Directory (tenant) ID** values.
1. On the app's **Certificates & secrets** page, click **New client secret**, give it a description and expiry, and click **Add**. Copy the **Value** column (and **NOT** the Secret ID).
1. On the app's **API permissions** page, click **Add a permission**.
    1. Select the **APIs my organization uses** tab and search for **Office 365 Exchange Online**.
    1. Click **Application permissions**, select **SMTP.SendAsApp** and click **Add permissions**.
    1. Click **Grant admin consent**.
1. Go to **Enterprise applications** in the sidebar, open the app and copy its **Object ID**. *This is not the same Object ID as the one shown under App registrations!*
1. Using [Exchange Online PowerShell](https://learn.microsoft.com/en-us/powershell/exchange/connect-to-exchange-online-powershell), register the app, give it access to the mailbox and allow the mailbox to send using SMTP:
    ```powershell title="PowerShell"
    $app = New-ServicePrincipal -AppId <CLIENT_ID> -ObjectId <OBJECT_ID>
    Add-MailboxPermission -Identity "wiki@example.com" -User $app.Identity -AccessRights FullAccess
    Set-CASMailbox -Identity "wiki@example.com" -SmtpClientAuthenticationDisabled $false
    ```
1. In Wiki.js, select **Microsoft 365 (OAuth2)** for the **Authentication**, enter the values you copied and click **Apply**.
::

| Parameter | Description |
| :-- | :-- |
| Mailbox | Email address of the mailbox to sign in as. Leave empty to use the sender email. |
| Tenant ID | The **Directory (tenant) ID** of your organization, or one of its verified domains. |
| Client ID | The **Application (client) ID** of the app registration. |
| Client Secret | The **Value** of the client secret. |
{.table-leading-col}

The host must be `smtp.office365.com` on port `587`, with **Implicit TLS** off and **Use STARTTLS when available** on.

> [!IMPORTANT]
> - Client secrets expire. Create a new one and enter it in Wiki.js before that happens, otherwise emails will stop being sent.
> - Microsoft blocks sending using SMTP when **security defaults** are enabled in your organization.
> - If the **Sender Email** is not the address of the mailbox, the app also needs the permission to send as that address, using the `Add-RecipientPermission` command.

Refer to the [Microsoft documentation](https://learn.microsoft.com/en-us/exchange/client-developer/legacy-protocols/how-to-authenticate-an-imap-pop-smtp-application-by-using-oauth#use-client-credentials-grant-flow-to-authenticate-smtp-imap-and-pop-connections) for more details.

## Google Workspace (OAuth2)

Wiki.js signs in using a Google Cloud service account that is allowed to act for the mailbox. You need to be a super administrator of your Google Workspace organization to set it up. This doesn't work with personal Gmail accounts.

::block-steps
1. In the [**Google Cloud console**](https://console.cloud.google.com), select or create a project and go to **IAM & Admin** :la:arrow-right: **Service Accounts**.
    1. Click **Create service account**, give it a name and finish the creation. It doesn't need any role.
    1. Open the service account and copy its **Client ID** under **Advanced settings**.
    1. Under the **Keys** tab, add a new key of type **JSON**. A file is downloaded to your computer.
1. In the [**Google Admin console**](https://admin.google.com), go to **Security** :la:arrow-right: **Access and data control** :la:arrow-right: **API controls** and click **Manage Domain Wide Delegation**.
    1. Click **Add new**.
    1. Enter the **Client ID** of the service account.
    1. Enter `https://mail.google.com/` for the **OAuth scopes**.
    1. Click **Authorize**.
1. In Wiki.js, select **Google Workspace (OAuth2)** for the **Authentication**, enter the values from the JSON file and click **Apply**.
::

| Parameter | Description |
| :-- | :-- |
| Mailbox | Email address of the mailbox to sign in as. Leave empty to use the sender email. |
| Service Account Email | The `client_email` value from the JSON file. |
| Private Key | The `private_key` value from the JSON file. |
{.table-leading-col}

The host must be `smtp.gmail.com`, either on port `465` with **Implicit TLS** on, or on port `587` with **Implicit TLS** off and **Use STARTTLS when available** on.

> [!CAUTION]
> Domain-wide delegation lets the service account access **every** mailbox of your organization. Keep the JSON file in a safe place, or delete it once the private key is entered in Wiki.js.

> [!NOTE]
> Google can take up to 24 hours to apply the delegation, although it's usually much faster.

# DKIM

DKIM (DomainKeys Identified Mail) provides a layer of security on all emails sent from Wiki.js by providing the means for recipients to validate the domain name and ensure the message authenticity.

> [!TIP]
> Many mail providers already sign the emails they send for you. In that case, leave this option off.

To enable DKIM, enable the toggle for **Use DKIM**. Additional configuration options will appear below.

| Parameter | Description |
| :-- | :-- |
| Domain Name | Domain name used for DKIM validation. |
| Key Selector | Determines which key to use for DKIM in your DNS records. |
| Private Key | Private key for the selector in PEM format. |
{.table-leading-col}

# Send a Test Email

The test email is sent using the **saved** configuration. Make sure to click **Apply** before attempting to send a test email!

Enter the recipient email address and click **Send Email**. If the email could not be sent, the error returned by the mail server is displayed.
