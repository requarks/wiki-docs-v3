---
title: 'Group managers: let non-admin users manage the members of a specific group'
description: >-
  Today only administrators (write:groups / manage:groups) can add or remove
  users from a group. In larger wikis every "please add X to the Docs team"
  becomes a ticket for an admin. Proposal: an admini…
published: true
date: '2026-12-10T06:17:36.518Z'
tags:
  - admin
editor: markdown
dateCreated: '2026-12-10T00:25:37.397Z'
---

Today only administrators (write:groups / manage:groups) can add or remove users from a group. In larger wikis every "please add X to the Docs team" becomes a ticket for an admin.

Proposal: an administrator can name one or more "managers" for a group. A manager can add and remove that group's members from Profile → Groups, without holding any admin permission. They cannot rename the group, change its rules or permissions, name other managers, or remove another manager.

Safety:

Groups that carry elevated permissions (write/manage users, write/manage groups, manage:system) and the Guests group can never be delegated. This is checked on every request, so a group that later gains an elevated permission suspends its managers immediately.
Managers see members as name, handle and avatar, never emails.
Manager actions are session-only (no personal access tokens) and are recorded in the audit log.
No new global permission: the delegation is stored per group.
I have already implemented this for 3.x and tested it end to end (PostgreSQL 17; typecheck, lint, build and a 40-step API scenario all pass). Pull requests are currently limited to collaborators, so the code is on my fork, ready to submit if you're interested:

Diff: https://github.com/requarks/wiki/compare/scarlett...giuliolibrando:wiki:feat/group-managers

Screenshots:

Admin, Managers tab: 
https://raw.githubusercontent.com/giuliolibrando/wiki/da053fc297c8fd2d96db3f82b8dd240a190d035c/01-admin-group-managers-tab.png
Manager, Profile → Groups: https://raw.githubusercontent.com/giuliolibrando/wiki/da053fc297c8fd2d96db3f82b8dd240a190d035c/04-profile-groups-you-manage.png
Manager, members dialog: https://raw.githubusercontent.com/giuliolibrando/wiki/da053fc297c8fd2d96db3f82b8dd240a190d035c/05-manager-members-dialog.png
I'm happy to adapt the approach (for example, a global permission instead of a per-group delegation) if you would prefer.


