---
name: profiles
description: |
  Profile management for the Ayrshare MCP server: check which account and profile you act as, create profiles, list profiles, and generate social-account linking URLs for client/customer profiles under a Business account. Use whenever someone wants to onboard a new client, set up a customer's social accounts, "add a profile", "create a workspace for a client", list existing profiles, recover a lost `profileKey`, or get a link a client opens to connect their own social networks. Trigger when calling `mcp__ayrshare__get_connection_info`, `mcp__ayrshare__create_profile`, `mcp__ayrshare__list_profiles`, or `mcp__ayrshare__generate_jwt_social_linking_url`, and even when the user does not say "Ayrshare": agency or white-label social setup, managing multiple clients' accounts through an AI assistant, or "send my client a link to link their socials". `generate_jwt_social_linking_url` mints the URL the client opens to connect their networks.
---

# Ayrshare MCP — Profiles

Profile management is the **agency / multi-client layer** of Ayrshare. A *profile* is one client (or customer workspace) under your Business account; each owns its own set of connected social networks and its own `refId`. These tools show which account and profile you act as, create profiles, list them, and mint the social-account linking URL a client opens to connect their networks. Together they cover client onboarding — see the onboarding sequence in `../getting-started/SKILL.md`.

## Functions

| Tool | Purpose | Method + Endpoint | Profile-scoped | Required inputs | Optional inputs |
|------|---------|-------------------|----------------|-----------------|-----------------|
| `mcp__ayrshare__get_connection_info` | Show the account this connection belongs to and the profile calls act on by default | `GET /user` | No (reports the connection) | — | — |
| `mcp__ayrshare__create_profile` | Create a new client profile; returns its `refId`, and with an API key also its `profileKey` | `POST /profiles` | No (account-level) | `title` | `messagingActive`, `hideTopHeader`, `hideLogo`, `topHeader`, `subHeader`, `disableSocial`, `team` (requires `email`), `email`, `tags` |
| `mcp__ayrshare__list_profiles` | List all profiles under the Business account and their linked platforms | `GET /profiles` | No (account-level) | — | `title`, `refId`, `hasActiveSocialAccounts`, `includesActiveSocialAccounts`, `isByokLinked`, `actionLog`, `limit`, `cursor`, `include` |
| `mcp__ayrshare__generate_jwt_social_linking_url` | Mint a single sign-on social-account **linking URL** for one sub-profile, the link a client opens to connect their own networks | `POST /profiles/generateJWT` | **Yes**, targets one sub-profile (required) | `profileRefId` when signed in, `profileKey` with an API key (or a client profile picked at sign-in) | `logout`, `redirect`, `allowedSocial`, `instagramLinkMethod` (allowlisted accounts), `expiresIn` (Max Pack), `email` (object, `to` required, optional `bcc`/`termsUrl`/`privacyUrl`/`company`/`contactEmail`; Max Pack) |

Full input schemas and example payloads/responses are in [`references/schemas.md`](references/schemas.md).

> `mcp__ayrshare__generate_jwt_social_linking_url` mints the single sign-on linking URL a client opens to connect their social accounts; it does **not** run the OAuth flow itself (the client completes that in their browser) and it does **not** link anything on its own. There is still **no MCP tool to delete a profile**. See *Linking a client's social accounts* below.

## Auth

`create_profile` and `list_profiles` are **account-level**: they run as the account itself, from the user's sign-in or the plugin's `api_key` setting. Neither takes a profile argument, and both ignore the default profile. (`generate_jwt_social_linking_url` is **profile-scoped** instead. See below.)

**How profile scoping actually works.** To *act as* a specific client profile (post, fetch analytics, pull history, or mint that client's linking URL), pass its `refId` from `list_profiles` as the **`profileRefId` tool argument**. With an API key, `profileKey` works too, and the linking tool takes only `profileKey`. When the user is signed in, every tool refuses `profileKey` with Error 400. Without an argument, calls act on the connection's default: the client profile the user picked when they signed in, or else the **`Profile-Key` connection header** (the plugin's Profile-Key setting, entered with `/plugin configure ayrshare@ayrshare` and loaded with `/reload-plugins`), or else the account's primary profile. `get_connection_info` shows the default. Full model: `../getting-started/SKILL.md`.

**`generate_jwt_social_linking_url` is profile-scoped.** It mints the linking URL for the target sub-profile, which is **required** for this tool: pass `profileRefId` when signed in, or `profileKey` with an API key. When signed in, you can leave out `profileRefId` only if the user picked a client profile at sign-in; a saved Profile-Key does not count, and the call returns Error 400. With an API key, a saved Profile-Key works. You do **not** supply any signing credentials: nothing is signed, and the server finds the account's linking domain itself, so no `X-Ayrshare-*` headers are needed. It does require the account to have a **provisioned social-linking domain (Business/Enterprise plans)**; without one it returns error `189` ("Missing or incorrect domain"). If you link X with your own developer app, the connection's X headers apply: the OAuth 2.0 `X-Twitter-OAuth2-Client-Id` / `X-Twitter-OAuth2-Client-Secret` pair, or, for an app created before December 1, 2026, the deprecated `X-Twitter-OAuth1-Api-Key` / `X-Twitter-OAuth1-Api-Secret` pair. When both pairs are set, the link uses the OAuth 2.0 pair.

`create_profile` / `list_profiles` require a **Business plan**. They fail on a Launch or free-trial account, even with a valid sign-in or key.

## Linking a client's social accounts

Creating a profile does **not** link any social networks to it — a fresh profile has zero connected platforms. To connect a client's accounts you generate a **single sign-on linking URL** and the client opens it to OAuth their own networks.

- **`mcp__ayrshare__generate_jwt_social_linking_url` (in-MCP).** Pass the client's `profileRefId` when signed in, or its `profileKey` with an API key, to get back a hosted `url` (it works for your linking domain's lifetime, 5 minutes unless your domain was set up with a different lifetime, or `expiresIn` minutes on the Max Pack). Hand that URL to one client only; they open it in a browser and link their accounts. Despite the tool's name, it creates a link session, not a JWT. No private key or domain needed (requires a provisioned social-linking domain, Business/Enterprise). It only *mints* the link; the OAuth happens in the client's browser, not via any MCP tool.
- **Ayrshare dashboard** (Social Accounts → link), or the **REST API** directly: `POST /profiles/link-sessions` is the recommended endpoint, and `POST /profiles/generateJWT` is deprecated but still works. To check whether a link was used, or revoke it early, create it with `POST /profiles/link-sessions` and then call `GET` / `DELETE /profiles/link-sessions/{sessionId}`; no MCP tool does that.

After the client's accounts are linked, act as that profile by passing its `profileRefId` and verify with the History tools (`mcp__ayrshare__get_post_history` / `mcp__ayrshare__get_platform_history`).

## Usage guidance

- **Onboarding a client** runs in order: `create_profile` (account-level) → note the returned `refId` (and, with an API key, the `profileKey`) → `generate_jwt_social_linking_url` to mint the linking URL for that profile (`profileRefId` when signed in, `profileKey` with an API key; no restart needed) → hand the URL to the client to OAuth their accounts → act as that profile (via `profileRefId`) and verify with the History tools. See the full sequence in `../getting-started/SKILL.md`.
- **With an API key, capture the `profileKey`** from `create_profile` immediately. It is sensitive and shown once (the API cannot return it again). The linking tool needs it, and so does the Profile-Key setting. Treat it like a credential. A signed-in connection returns no `profileKey`: use the `refId`.
- **Lost a `profileKey`?** For most work you don't need it: pass `profileRefId` instead. It cannot be recovered through the API — `list_profiles` does **not** return profile keys (the `GET /profiles` call omits them for security). Retrieve a lost key from the **Ayrshare dashboard**; don't create a duplicate profile just because a key was misplaced.
- **`team` profiles** require an `email`: set `team: true` only together with the team member's `email`, or the call fails.
- **`disableSocial`** takes an array of network names to disable for that profile; `topHeader`/`subHeader`/`hideTopHeader`/`hideLogo` control the white-label linking-page chrome.

## Gotchas

- **Check who you are acting as.** Before posting for a client, or when results look like the wrong account, call `get_connection_info`. A signed-in user may have picked a client profile as the default.
- **`profileKey` is for API key connections only.** When the user is signed in, a call that sends `profileKey` returns Error 400. Pass `profileRefId` instead. No tool ever uses a `profileKey` as the *auth* key.
- **`generate_jwt_social_linking_url` mints the link; it does not link accounts itself.** A new profile starts empty. It returns the URL a client opens to OAuth their networks — the actual linking happens in the client's browser, not via any MCP tool. (The dashboard and REST `POST /profiles/link-sessions` are equivalent alternatives.) It needs **no** signing headers but requires a provisioned social-linking domain (Business/Enterprise).
- **No delete tool.** The MCP cannot delete or offboard a profile. If a user asks to remove a profile, tell them it must be done in the Ayrshare dashboard or via the REST API — do not claim an MCP tool can do it.
- **`team` without `email` fails.** If `team: true`, `email` is required.
- **`profileKey` is sensitive.** With an API key, `create_profile` returns it once and the API never returns it again. Capture it, store it like a secret, and never echo it back in plain logs. A lost key is recoverable only from the Ayrshare dashboard.
- **`list_profiles` returns `title`/`refId`/linked platforms — not `profileKey`.** The `GET /profiles` call omits keys for security, so `list_profiles` cannot recover a lost key (use the dashboard for that). Use it to find a profile or its `refId`, not as a reason to re-create a profile.
- **Requires a Business plan.** Profiles and multi-client management are Business-only. A Launch or trial account still fails here.
- **Never auto-retry `create_profile` on a 4xx.** Call `mcp__ayrshare__explain_error`, surface it, and stop. (Mirrors the global retry-safety rule in `../getting-started/SKILL.md`; 429 gets at most one retry.)
