---
title: Header Based Authentication
description: >-
  it uses the session / cookie that is established with the secure gateway but
  we want it to use the session via header-based auth. not the cookie. It’s a
  reasonable feature request if Envoy already au…
published: true
date: '2026-12-06T00:43:03.632Z'
tags:
  - auth
editor: markdown
dateCreated: '2026-12-03T13:23:17.191Z'
---

it uses the session / cookie that is established with the secure gateway but we want it to use the session via header-based auth. not the cookie. It’s a reasonable feature request if Envoy already authenticates users and is intended to be the single identity gateway for Wiki.js. The case is mainly simpler operations and consistent access control—not necessarily a better sign-in experience: OIDC often already gives users SSO through their Keycloak session.

Why it could help
One authentication boundary: Envoy/Keycloak handles sign-in and identity checks; Wiki.js consumes the identity Envoy has established. That avoids configuring a separate OIDC client and callback flow in Wiki.js.
More consistent across applications: Wiki.js could use the same proxy-auth pattern as other services, even if those services use different identity providers behind the proxy.
Clearer identity mapping: The assertion could identify users by a stable claim such as sub or your immutable UPN, while carrying email and display name as changeable profile attributes.
Potentially simpler operations: Fewer application-specific secrets and callback settings to maintain in Wiki.js.
