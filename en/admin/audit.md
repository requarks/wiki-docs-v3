---
title: Audit Log
description: A log of all events by users across the wiki for auditing purposes
published: true
date: '2027-01-01T20:41:53.584Z'
tags:
  - admin
editor: markdown
dateCreated: '2026-09-06T06:54:57.404Z'
---

# Overview

The audit log records all events initiated by a user.

Click the <kbd>:la:search-plus: Details</kbd> button next to the desired row to view the context metadata *(e.g. which setting was changed, asset filename and path, etc.)*.

> [!NOTE]
> The goal of the audit log is not to store the exact state but to keep a log of which actions a user has taken.
> The following are **NOT** stored in the logs:
> - Page contents, as this is already stored by the page versioning. The page version ID is instead stored in the audit log, which can be referenced.
> - Admin settings values *(e.g. auth and storage configs)*
> - User authentication values *(e.g. passwords, keys, etc.)*

> [!IMPORTANT]
> If your wiki installation is behind a reverse-proxy, ensure the option matching your setup is selected under **Admin :la:arrow-right: Security :la:arrow-right: Reverse Proxy**. Otherwise the recorded IP address will be the proxy IP instead of the client IP. See [Reverse Proxy](/setup/requirements#reverse-proxy) for more details.

## Filters

Logs can be filtered by:
- Users
- Area
- Action
- Date Range

## Export

Logs can be exported to NDJSON format *(Newline delimited JSON)* by clicking the **Export** button in the top-right corner of the Audit Log page. The currently active filters are respected.

## Retention

By default, all events up to **90 days** are kept. A scheduled job runs once a day to purge older entries.

The retention period can be changed by clicking the **Retention** button in the top-right corner of the Audit Log page. Select a range between **30 days** and **forever**.

> [!IMPORTANT]
> - For security reasons, it's **NOT** possible to set a value lower than **30 days**.
> - Note that keeping logs forever or years can cause the database size to balloon dramatically over time on an active wiki. Be mindful of the logs volume and consider exporting logs for offline safe-keeping instead.

## Action Reference

| Action | Area | Description |
| :-- | :-- | :-- |
| `abandonImport` | `admin` | Abandoned a failed import |
| `acknowledgeAlert` | `admin` | Acknowledged an admin alert |
| `addIconSet` | `admin` | Added an icon set |
| `addLiveNoteImage` | `page` | Added an image to a live note |
| `applySiteTocDepth` | `admin` | Applied a ToC depth to all pages of a site |
| `approvePageEdit` | `page` | Approved an edit suggestion |
| `assignUserToGroup` | `admin` | Added a user to a group |
| `cancelJob` | `admin` | Cancelled a pending job |
| `changeLiveNoteAccess` | `page` | Changed who can use a live note |
| `changePassword` | `profile` | Changed their own password |
| `checkForUpdate` | `admin` | Checked for an update |
| `clearCspReports` | `admin` | Cleared the Content-Security-Policy violation reports |
| `convertPage` | `page` | Converted a page to another editor |
| `createAccessToken` | `profile` | Created a personal access token |
| `createApiKey` | `admin` | Created an API key |
| `createApprovalRule` | `admin` | Created an approval rule |
| `createAuthStrategy` | `admin` | Added an authentication strategy |
| `createBanner` | `admin` | Created a banner |
| `createComment` | `comment` | Posted a comment |
| `createDataRoom` | `page` | Created a data room |
| `createFolder` | `page` | Created a folder |
| `createGlossaryTerm` | `glossary` | Created a glossary term |
| `createGroup` | `admin` | Created a group |
| `createHook` | `admin` | Created a webhook |
| `createLiveNote` | `page` | Created a live note |
| `createPage` | `page` | Created a page |
| `createSite` | `admin` | Created a site |
| `createUser` | `admin` | Created a user |
| `deleteAccessToken` | `profile` | Deleted a personal access token |
| `deleteAnnotation` | `comment` | Deleted an annotation |
| `deleteApprovalRule` | `admin` | Deleted an approval rule |
| `deleteAsset` | `asset` | Deleted a file |
| `deleteAuthStrategy` | `admin` | Deleted an authentication strategy |
| `deleteAvatar` | `profile` | Removed their avatar |
| `deleteBanner` | `admin` | Deleted a banner |
| `deleteBlock` | `admin` | Deleted a custom block |
| `deleteComment` | `comment` | Deleted a comment |
| `deleteDataRoom` | `page` | Deleted a data room |
| `deleteFolder` | `page` | Deleted a folder |
| `deleteGlossaryTerm` | `glossary` | Deleted a glossary term |
| `deleteGroup` | `admin` | Deleted a group |
| `deleteHook` | `admin` | Deleted a webhook |
| `deleteIconSet` | `admin` | Deleted an icon set |
| `deleteLiveNote` | `page` | Deleted a live note |
| `deleteNavigation` | `admin` | Deleted a navigation menu |
| `deleteOAuthClient` | `admin` | Deleted an OAuth client |
| `deletePage` | `page` | Deleted a page |
| `deletePasskey` | `profile` | Removed a passkey |
| `deleteSite` | `admin` | Deleted a site |
| `deleteSiteImage` | `admin` | Removed a site image |
| `deleteTag` | `admin` | Deleted a tag |
| `deleteUnboundUsers` | `admin` | Deleted the unbound users |
| `deleteUser` | `admin` | Deleted a user |
| `deleteUserAccessToken` | `admin` | Deleted a user's personal access token |
| `disableTfa` | `profile` | Turned 2FA off |
| `disconnectWebsockets` | `admin` | Closed the websocket connections |
| `duplicateFolder` | `page` | Duplicated a folder |
| `editAsset` | `asset` | Edited an image |
| `enableTfa` | `profile` | Turned 2FA on |
| `exportAuditLog` | `admin` | Exported the audit log |
| `fetchLocales` | `admin` | Fetched the locale list |
| `finishImport` | `admin` | Finished an import |
| `fixContent` | `admin` | Ran Check and Fix Content |
| `flushCache` | `admin` | Flushed the caches |
| `flushIconCache` | `admin` | Purged the icon cache |
| `forcedPasswordChange` | `auth` | Changed a password when required to at sign-in |
| `generateSampleComments` | `admin` | Wrote the sample discussion |
| `grantOAuthAccess` | `profile` | Connected an AI assistant through OAuth |
| `importBlock` | `admin` | Imported a custom block |
| `importHedgedoc` | `admin` | Imported from HedgeDoc |
| `installExtension` | `admin` | Installed an extension |
| `installLocale` | `admin` | Installed a locale |
| `invalidateSessions` | `admin` | Ended every session |
| `lockBaseStructure` | `page` | Locked the structure of a base |
| `lockPageEdits` | `page` | Locked a page against edits |
| `login` | `auth` | Signed in |
| `logout` | `auth` | Signed out |
| `markPageReviewed` | `page` | Marked a page as reviewed |
| `materializeIcons` | `admin` | Stored icons for offline use |
| `moveFolder` | `page` | Moved a folder |
| `movePage` | `page` | Moved or renamed a page |
| `normalizeTag` | `admin` | Normalized a tag |
| `providerLinkClearedAccess` | `auth` | Signed in through an identity provider for the first time, which removed the other ways into the account |
| `purgeApiKeys` | `admin` | Purged the revoked API keys |
| `purgeEmptyFolders` | `admin` | Deleted the empty folders |
| `purgeLiveNoteSpam` | `admin` | Purged live notes marked as spam |
| `purgePageHistory` | `admin` | Purged page history |
| `purgeSampleContent` | `admin` | Purged the sample content |
| `ratePage` | `page` | Rated a page |
| `rebuildPageLinks` | `admin` | Rebuilt the page link index |
| `rebuildPageRatings` | `admin` | Recounted the page ratings |
| `rebuildSearchIndex` | `admin` | Rebuilt the search index |
| `refreshCloudflareRanges` | `admin` | Refreshed the Cloudflare IP ranges |
| `refreshIconSets` | `admin` | Refreshed the icon sets |
| `regenerateCertificates` | `admin` | Regenerated the API key certificates |
| `regenerateThumbnails` | `admin` | Regenerated the asset thumbnails |
| `register` | `auth` | Registered an account |
| `registerPasskey` | `profile` | Registered a passkey |
| `rejectPageEdit` | `page` | Declined an edit suggestion |
| `renameTag` | `admin` | Renamed a tag |
| `renderPage` | `page` | Queued a page for rendering |
| `reopenAnnotation` | `comment` | Reopened an annotation |
| `requestPasswordReset` | `auth` | Requested a password reset |
| `rerenderPages` | `admin` | Re-rendered every page |
| `resetPassword` | `auth` | Reset a password from an emailed link |
| `resetUserPassword` | `admin` | Set a user's password |
| `resetUserTfa` | `admin` | Reset a user's 2FA |
| `resizeAsset` | `asset` | Resized an image |
| `resolveAnnotation` | `comment` | Resolved an annotation |
| `restorePage` | `page` | Restored a deleted page |
| `retryJob` | `admin` | Retried a job |
| `revokeApiKey` | `admin` | Revoked an API key |
| `rotateDataRoomsKey` | `admin` | Changed the encryption key of data rooms |
| `runScheduledTask` | `admin` | Ran a scheduled task |
| `runStorageAction` | `admin` | Ran a storage action |
| `sendTestEmail` | `admin` | Sent a test email |
| `sendWelcomeEmail` | `admin` | Sent a welcome email |
| `setFeedbackStatus` | `page` | Changed the status of a feedback idea |
| `setFolderColor` | `page` | Changed a folder colour |
| `shareDataRoom` | `page` | Changed who can enter a data room |
| `startImport` | `admin` | Started an import |
| `submitPageEdit` | `page` | Suggested an edit |
| `testSiem` | `admin` | Sent a test event to a SIEM platform |
| `togglePasswordLogin` | `profile` | Turned password sign-in on or off |
| `unacknowledgeAlert` | `admin` | Put an admin alert back on the dashboard |
| `unassignUserFromGroup` | `admin` | Removed a user from a group |
| `uninstallLocale` | `admin` | Deleted a locale |
| `unlockBaseStructure` | `page` | Unlocked the structure of a base |
| `unlockPage` | `page` | Unlocked a password-protected page |
| `unlockPageEdits` | `page` | Unlocked a page for edits |
| `unratePage` | `page` | Withdrew a page rating |
| `unsubscribeNotifications` | `profile` | Unsubscribed from notification email |
| `unwatchPage` | `page` | Stopped watching a page |
| `updateAnalytics` | `admin` | Changed the analytics configuration |
| `updateAnnotation` | `comment` | Edited an annotation |
| `updateApiState` | `admin` | Turned the API on or off |
| `updateApprovalRule` | `admin` | Updated an approval rule |
| `updateAsset` | `asset` | Renamed or moved a file |
| `updateAuditConfig` | `admin` | Changed the audit log retention |
| `updateAuthConfig` | `admin` | Changed the authentication configuration |
| `updateAuthStrategy` | `admin` | Updated an authentication strategy |
| `updateAvatar` | `profile` | Changed their avatar |
| `updateBanner` | `admin` | Updated a banner |
| `updateBlock` | `admin` | Changed the blocks of a site |
| `updateComment` | `comment` | Edited a comment |
| `updateComments` | `admin` | Changed the comments configuration |
| `updateEditorSettings` | `profile` | Changed their editor settings |
| `updateFlags` | `admin` | Changed the system flags |
| `updateFolder` | `page` | Renamed a folder |
| `updateGlossaryTerm` | `glossary` | Edited a glossary term |
| `updateGroup` | `admin` | Updated a group |
| `updateHook` | `admin` | Updated a webhook |
| `updateIconSet` | `admin` | Enabled or disabled an icon set |
| `updateLifecycleRules` | `page` | Changed the lifecycle rules of a page |
| `updateLocale` | `admin` | Changed a locale alias |
| `updateMailConfig` | `admin` | Updated the mail configuration |
| `updateMcp` | `admin` | Changed the MCP server configuration |
| `updateMetricsState` | `admin` | Turned the metrics endpoint on or off |
| `updateNavigation` | `admin` | Changed a navigation menu |
| `updateNotificationPrefs` | `profile` | Changed their notification settings |
| `updateNotificationSettings` | `admin` | Changed the notification settings |
| `updatePage` | `page` | Edited a page |
| `updatePageNavigation` | `admin` | Changed the navigation of a page |
| `updatePageOwnership` | `page` | Changed the owners of a page |
| `updateProfile` | `profile` | Updated their profile |
| `updateScimState` | `admin` | Changed the SCIM provisioning configuration |
| `updateSearchConfig` | `admin` | Changed the search configuration |
| `updateSecurity` | `admin` | Changed the security configuration |
| `updateSiemConfig` | `admin` | Changed the SIEM forwarding settings |
| `updateSite` | `admin` | Updated a site |
| `updateSiteImage` | `admin` | Uploaded a site image |
| `updateSiteTheme` | `admin` | Updated a site theme |
| `updateStorage` | `admin` | Updated the storage configuration |
| `updateUser` | `admin` | Updated a user |
| `updateUserDefaults` | `admin` | Changed the user defaults |
| `uploadAsset` | `asset` | Uploaded a file |
| `uploadLocale` | `admin` | Installed a locale from a file |
| `verifyEmail` | `auth` | Confirmed an email address |
| `watchPage` | `page` | Started watching a page |
{.table-leading-col}
