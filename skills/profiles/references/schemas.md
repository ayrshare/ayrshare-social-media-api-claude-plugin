# Profiles — Input Schemas & Examples

These tools run against the Ayrshare MCP server at `https://api.ayrshare.com/mcp` with the user's sign-in or API key. `get_connection_info` takes no inputs and returns `connection` (`sign-in` or `api-key`), `account`, and `defaultProfile`; it never returns a key. `create_profile` and `list_profiles` are account-level: they take no profile argument and ignore the default profile. `generate_jwt_social_linking_url` is profile-scoped: it mints the linking URL for the target sub-profile, supplied as **`profileRefId`** when signed in or **`profileKey`** with an API key (required, unless the user picked a client profile at sign-in or, with an API key, saved a Profile-Key), and needs no signing credentials (nothing is signed, and the server finds the account's linking domain). No `profileKey` is ever used as the auth key. Endpoints below are the underlying Ayrshare REST routes each tool maps to.

## `mcp__ayrshare__create_profile`

`POST /profiles`

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `title` | string | yes | Display name for the profile (e.g. the client or company name). Must be unique. |
| `messagingActive` | boolean | no | Enable messaging (DMs) for this profile. Messaging must first be enabled for the account. |
| `hideTopHeader` | boolean | no | Hide the top header on the white-label linking page. |
| `hideLogo` | boolean | no | Hide the logo on the white-label linking page. |
| `topHeader` | string | no | Custom top-header text on the linking page. |
| `subHeader` | string | no | Custom sub-header text on the linking page. |
| `disableSocial` | array of strings | no | Social networks to disable for this profile. Values: bluesky, facebook, gmb, instagram, linkedin, pinterest, reddit, snapchat, telegram, threads, tiktok, twitter, youtube. |
| `team` | boolean | no | Create a team profile. **If `true`, `email` is required.** |
| `email` | string | no | Team member email. Required when `team` is `true`. |
| `tags` | array of strings | no | Tags to attach to the profile. |

Example call (minimal):

```json
{ "title": "Acme Corp" }
```

Example call (team profile with white-label chrome):

```json
{
  "title": "Acme Corp",
  "team": true,
  "email": "social@acme.com",
  "messagingActive": true,
  "topHeader": "Acme Social",
  "disableSocial": ["telegram", "reddit"],
  "tags": ["agency-client", "enterprise"]
}
```

The response contains the new profile's `refId`. When the user is signed in, use it as `profileRefId` on every later call, `generate_jwt_social_linking_url` included. With an API key, the response also contains the sensitive `profileKey`. **Capture the `profileKey`** — it is shown once and the API cannot return it again (a lost key is recoverable only from the Ayrshare dashboard), and it is what `generate_jwt_social_linking_url` needs. Pass it as the `profileKey` argument, or save as the plugin's Profile-Key setting (sent as the `Profile-Key` header after `/reload-plugins`), to operate as this profile downstream (posting, analytics, history). Treat it like a credential.

## `mcp__ayrshare__list_profiles`

`GET /profiles`

Lists the User Profiles under the caller's Primary Profile (which is not itself included). All inputs are optional filters/pagination.

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `title` | string | no | Return only the profile with this (URL-encoded) title. |
| `refId` | string | no | Return only the profile with this refId. |
| `hasActiveSocialAccounts` | boolean | no | `true` = only profiles with at least one connected social account; `false` = only profiles with none. |
| `includesActiveSocialAccounts` | array of strings | no | Filter to profiles whose active social accounts contain ALL of the listed platforms. |
| `isByokLinked` | boolean | no | Filter by BYOK migration status. `true` = completed; `false` = eligible but not migrated. Omit for all. (Currently applies to X/Twitter BYOK: whether X is linked with your own X app, not which X pair it uses.) |
| `actionLog` | boolean \| number | no | Return the create/delete action log and active-user billing count. `true` = 60 days (default), or a number of days (1-365). |
| `limit` | number | no | Max profiles to return. Default and maximum is 5000. |
| `cursor` | string | no | Pagination cursor. When `hasMore` is true, pass the returned `nextCursor` here for the next page. |
| `include` | string \| array | no | Return extended profile data (requires `refId`). Values: `suspension`, `socialHealth`, `linkingErrors`, `activity`, `quota`, `unlinkHistory`, `actionLog`. |

Returns the profiles under the Business account — each with its `title`, `refId`, and the social platforms currently linked to it. For security the `GET /profiles` call does **not** return `profileKey`, so `list_profiles` cannot recover a lost key — retrieve that from the Ayrshare dashboard. Use `list_profiles` to find a profile or its `refId`, not to work around a misplaced key.

Examples:

```jsonc
// All profiles (default)
{}
```

```jsonc
// Only profiles that already have a linked TikTok and Instagram
{ "includesActiveSocialAccounts": ["tiktok", "instagram"] }
```

```jsonc
// One profile by refId, with extended quota + activity data
{ "refId": "ABCD1234", "include": ["quota", "activity"] }
```

## `mcp__ayrshare__generate_jwt_social_linking_url`

`POST /profiles/generateJWT`

Mints a single sign-on **social-account linking URL** for one User Profile (sub-profile), so a client can connect their own social networks. This is the onboarding step after `create_profile`: hand the returned `url` to the client, who opens it in a browser to OAuth their accounts. The URL works for the lifetime set on your linking domain (5 minutes unless your domain was set up with a different lifetime), or for `expiresIn` minutes on the Max Pack.

**Despite its name, it makes no JWT.** It creates a link session, the same as the REST endpoint `POST /profiles/link-sessions`, which is now the recommended way to create a linking URL. `POST /profiles/generateJWT` is deprecated but fully supported, with no removal date.

**Target profile (required).** When signed in, pass the sub-profile's `refId` as `profileRefId`. With an API key, pass its key (the value `create_profile` returned) as `profileKey`. Without an argument, the tool uses the connection's default client profile. If there is none, it returns a 400 asking for a profile.

**No signing credentials.** You do **not** supply a private key or domain. Nothing is signed, and the server finds your account's linking domain itself, so there are no `X-Ayrshare-*` headers for this tool. It does require the account to have a **provisioned social-linking domain (Business/Enterprise plans)**; otherwise the call fails with error `189` ("Missing or incorrect domain"). A `Profile-Key` for the primary profile or a team member gets error `552`: linking URLs are for User Profiles only. If you link X with your own developer app, the connection's X headers apply: `X-Twitter-OAuth2-Client-Id` / `X-Twitter-OAuth2-Client-Secret` (the plugin's X Client ID and X Client Secret settings), or, for an app created before December 1, 2026, the deprecated `X-Twitter-OAuth1-Api-Key` / `X-Twitter-OAuth1-Api-Secret`. When both pairs are set, the link uses the OAuth 2.0 pair, so X accounts linked through it are on OAuth 2.0.

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `profileRefId` | string | yes\* | Signed in only. The `refId` of the sub-profile whose linking page this URL opens. |
| `profileKey` | string | yes\* | API key only. The key of that sub-profile. \*Pass the one that fits the connection, unless a client profile is already the default. |
| `logout` | boolean | no | Auto-log-out the current profile session when the URL is opened. Not recommended in production. |
| `redirect` | string (URL) | no | Where to send the user after they click "Done" / the logo. |
| `allowedSocial` | array of strings | no | Restrict which networks appear on the linking page (overrides the account's Social Networks config). Values: bluesky, facebook, gmb, instagram, linkedin, pinterest, reddit, snapchat, telegram, threads, tiktok, twitter, youtube. |
| `instagramLinkMethod` | string | no | `instagram` (Instagram Login) or `facebook` (link through a Facebook Page). Overrides the account's default for this link. Only for allowlisted accounts; ignored otherwise. |
| `verify` | boolean | no | Deprecated and ignored: there is no signed token to check. Omit it. |
| `expiresIn` | number | no | Link lifetime in **minutes** (1-2880). Omit it to use your linking domain's lifetime (5 minutes unless your domain was set up with a different lifetime). **Requires the Max Pack.** |
| `email` | object | no | Send a Connect Accounts email with the link directly to the user. **Requires the Max Pack.** Fields: `to` (required), `bcc`, `termsUrl`, `privacyUrl`, `company`, `contactEmail`. |

Apart from the target profile (required), all fields are optional; with only the target profile set, the tool mints a default linking URL for it.

Example call (minimal, signed in; with an API key, send `profileKey` instead of `profileRefId`):

```json
{ "profileRefId": "<target sub-profile's refId>" }
```

Example call (restricted networks, 1-hour link, custom redirect):

```json
{
  "profileRefId": "<target sub-profile's refId>",
  "allowedSocial": ["facebook", "instagram", "linkedin", "tiktok"],
  "expiresIn": 60,
  "redirect": "https://acme.example/onboarding/done"
}
```

The response is roughly `{ status, title?, token, url, emailSent?, emailError?, expiresIn }`. `expiresIn` repeats the value you sent, or `"5m"`, so it may not show the real lifetime when your domain uses another one. `url` is the hosted linking page (`https://profile.ayrshare.com?session=…&domain=…`). `token` is an opaque link-session token that starts with `ayr_ls_`. It is not a JWT, so don't try to decode it. Hand the `url` to the client; the OAuth completes in their browser. No private key is ever sent or echoed back.

**Treat the URL like a password.** It works as many times as needed until it expires or is revoked, so give each URL to one client only, and create a new one for each person.

**Checking or revoking a link needs the REST API.** This tool's response has no `sessionId`, and no MCP tool reads or revokes a link. To see whether a client used a link, or to cancel it before it expires, create it with `POST /profiles/link-sessions` instead, then call `GET` or `DELETE /profiles/link-sessions/{sessionId}`.
