---
name: getting-started
description: |
  Foundation skill for the Ayrshare MCP server: auth model, installation, client onboarding, and retry safety. Use it when installing, configuring, or wiring up the Ayrshare MCP plugin or server in Claude Code; when an Ayrshare tool returns 401/403 or "unauthorized", or no Ayrshare tools appear; when it is unclear how to connect (sign in, API key or Profile-Key) or how to act as a client; when onboarding a client profile; or when the user has no Ayrshare account yet. Trigger even without the word "Ayrshare" if tools named `mcp__ayrshare__*` are involved, or the user asks how to set up an MCP server for social posting or connect a client's social accounts through an AI assistant. Every other Ayrshare skill cross-links here for the shared auth and retry rules.
---

# Ayrshare MCP — Getting Started

The single home for the cross-cutting model behind the Ayrshare MCP server: the **auth model** (a sign-in or an API key for the connection, plus an optional profile picked at sign-in, by a `Profile-Key` connection header, or by a per-call tool argument), the **client onboarding sequence**, and the **retry-safety rules**. Every other Ayrshare MCP skill points here instead of repeating it. If you only read one Ayrshare MCP skill, read this one. Most failures are auth-layer mistakes, not tool bugs.

- Transport: **HTTP MCP server** at `https://api.ayrshare.com/mcp`, authenticated by signing in to Ayrshare, or by an API key from the plugin's `api_key` setting.
- Tools are named `mcp__ayrshare__<action>` (e.g. `mcp__ayrshare__create_post`).
- Full install instructions (Claude Code plugin, MCP-only, CI/headless) live in `references/install.md`. The summary below is enough to get running.

## Authentication — the #1 failure mode

Auth has two parts. The **account** comes from the connection: a sign-in or an API key, never a tool argument. The **target profile** is optional: a default for the connection, or a tool argument for one call.

Not sure who you are acting as? Call `mcp__ayrshare__get_connection_info`. It takes no arguments and returns `connection` (`sign-in` or `api-key`), the account, and the default profile.

**The account: sign in, or use an API key.** Both give the same tools, and the account's plan decides what works. The multi-profile features (Profiles) require a **Business plan**.

- **Sign in (recommended).** The user runs `/mcp`, selects **plugin:ayrshare:ayrshare** and chooses **Authenticate**. Their browser opens Ayrshare; they sign in, pick a default profile if they have User Profiles, and choose **Approve**. You cannot do this for them.
- **API key.** Entered once in the plugin's settings (`/plugin configure ayrshare@ayrshare`; `/ayrshare:setup` explains it) and sent as the `Ayrshare-Api-Key` header. For machines where nobody can sign in, or users who prefer a key.

If a key is saved and the user also signs in, the sign-in is used.

**X/Twitter needs X keys with both.** Signing in does not add them. X calls need the plugin's X Client ID and X Client Secret settings; without them they return error `419`.

**The target profile (optional).** Which client or customer profile a call acts on, in this order:

1. A `profileRefId` tool argument: the `refId` that `list_profiles` returns. With an API key, `profileKey` works too (and wins if both are given). When the user is signed in, tools refuse `profileKey` with Error 400.
2. The client profile the user picked as the default when they signed in.
3. The `Profile-Key` connection header (the plugin's Profile-Key setting).
4. Otherwise, the account's **primary** profile.

Picking the primary profile at sign-in does not turn off a saved Profile-Key: calls still act as that client. To clear the setting, see `references/install.md`. For a single call as the primary profile, pass the `account.refId` that `get_connection_info` returns as `profileRefId`.

A per-call argument lets you act as a client you learn about at runtime, with no settings change and no restart. The account-level and no-social-account tools ignore it (see *Which tools accept a profile argument* below). `generate_jwt_social_linking_url` **requires** a client profile: pass `profileRefId` when signed in, or `profileKey` with an API key. When signed in, a client profile picked at sign-in works too, but a saved Profile-Key does not.

**The rule in one line:** the connection sets the account; the profile selection sets the identity. `list_profiles` and `create_profile` are account-level; the profile-scoped tools act on the profile the order above gives.

### Which tools accept a profile argument

Most tools are **profile-scoped** and accept the optional `profileRefId` argument, plus `profileKey` with an API key: the **post**, **history**, **analytics**, **comments**, **messages**, **webhook** and ads tools. `generate_jwt_social_linking_url` takes `profileRefId` when signed in and `profileKey` with an API key, not both. Seven tools take no profile argument:

- **Account-level** (operate on the account, not a sub-profile): `create_profile`, `list_profiles`, `get_connection_info`.
- **Utility / AI tools** (no per-call sub-profile selection): `validate_media`, `explain_error`, `generate_post`, `recommend_hashtags`. (`recommend_hashtags` uses the TikTok account linked to the connection's default profile.)

**One exception:** on `get_platform_history` and `get_social_network_analytics`, a `userId`/`userName` lookup (a specific X/Twitter user, not your linked account) runs as the account itself (sign-in or API key), with no client profile. If a client profile applies to the call, it returns **Error 400**, whether it comes from an argument, from the default picked at sign-in, or from a saved Profile-Key. Leaving the argument out does not avoid that. When the default is a client profile, pass the `account.refId` that `get_connection_info` returns as `profileRefId` (it stands for the primary profile).

### Setting the profile: connection default vs per-call argument

**As the connection's default (every call).** With a sign-in, the user picks the default profile on the consent page; to change it, they choose **Re-authenticate** in `/mcp`. With an API key, the bundled `.mcp.json` already carries the header, filled from the plugin's optional `profile_key` setting (empty by default):
```jsonc
"headers": {
  "Ayrshare-Api-Key": "<the api_key setting>",   // empty by default → the user signs in
  "Profile-Key": "<the profile_key setting>"   // empty by default → primary profile
}
```
So the user just fills in **Profile-Key** with `/plugin configure ayrshare@ayrshare` and runs `/reload-plugins`; every call on that connection then defaults to that profile. Leave it empty and the header goes out empty, which the server treats as "act on the primary profile." (For a non-plugin `claude mcp add` setup with a key, add the `Profile-Key` header yourself alongside `Authorization: Bearer <API key>`.)

**As a per-call argument (no restart).** Pass `profileRefId` (from `list_profiles`) on a profile-scoped tool call to act as a specific client for that single call. The argument takes precedence over the default:
```jsonc
// e.g. get this client's recent posts without changing the connection
{ "limit": 25, "profileRefId": "<the client's refId from list_profiles>" }
```

**Security note: the header keeps the key out of band; the argument does not.** A `Profile-Key` connection header is sent by the transport and never enters the model context or the conversation transcript. A `profileKey` argument is, by design, part of the tool call the agent emits, so it appears in the conversation transcript and the payload sent to the model provider. Prefer a default for static, single-profile setups, and `profileRefId` for runtime selection: a refId is not a key. The exposure is bounded: a `profileKey` is inert without the account's API key or sign-in (never an argument), so a key seen in a transcript is not usable on its own.

## The tool surface (35 tools, by domain)

Each domain except ads has its own skill with full parameters and gotchas:

- **Posts** (`../post/SKILL.md`): `create_post`, `validate_post`, `get_post`, `update_post`, `retry_post`.
- **History** (`../history/SKILL.md`): `get_post_history`, `get_platform_history`.
- **Analytics** (`../analytics/SKILL.md`): `get_post_analytics`, `get_post_analytics_by_social_id`, `get_social_network_analytics`.
- **Comments** (`../comments/SKILL.md`): `get_comments`, `add_comment`, `reply_comment`.
- **Messages / DMs** (`../messages/SKILL.md`): `get_messages`, `send_message`, `get_auto_response`, `set_auto_response`.
- **Profiles** (`../profiles/SKILL.md`): `get_connection_info`, `list_profiles`, `create_profile`, `generate_jwt_social_linking_url`.
- **Media validation** (`../media/SKILL.md`): `validate_media`.
- **Generate** (`../generate/SKILL.md`): `generate_post`, `recommend_hashtags`.
- **Webhooks** (`../webhooks/SKILL.md`): `register_webhook`, `unregister_webhook`, `list_webhooks`.
- **Errors** (`../errors/SKILL.md`): `explain_error`.
- **Ads** (no skill yet; read each tool's description): `list_ad_accounts`, `list_ads`, `get_ad_history`, `search_ad_targeting`, `create_audience`, `boost_post`, `update_ad`. `boost_post` and `update_ad` change real ad spend.

(There is no `get_user`, `delete_post`, `delete_comment`, `delete_profile`, or media upload/library/resize tool — if you reach for one of those, it does not exist.)

## When the connection has no sign-in or a wrong key

If nobody has signed in and no API key is saved, no Ayrshare tools appear, and `/mcp` shows the ayrshare server as **needs sign-in**. If a sign-in has expired or was revoked, calls fail with "Your Ayrshare sign-in has expired or was revoked. Sign in again.": the user chooses **Authenticate** in `/mcp`. If a saved key is wrong, every tool returns a 403 with code 102 (or a 401). The API key, when used, is the **account-level** key from [app.ayrshare.com](https://app.ayrshare.com) → Settings → API Key. A **Business plan is required** for the Profiles / multi-profile features (create profile, act as a client). Other 403s, such as a suspended account (code 276) or a missing plan, are not key problems: explain them with `explain_error`. See *Missing credentials* below.

## Installation (summary)

Full, copy-paste instructions are in `references/install.md`. The essentials:

**Claude Code plugin (recommended)** — register the marketplace once, install (this brings commands, agents, and skills), then sign in:
```bash
claude plugin marketplace add ayrshare/ayrshare-social-media-api-claude-plugin   # one time
claude plugin install ayrshare@ayrshare                  # default scope: user (all projects)
# or scope it:
claude plugin install ayrshare@ayrshare --scope local    # this project, not committed
claude plugin install ayrshare@ayrshare --scope project  # this project, committed with team
```
Then inside Claude Code, load it and sign in (select **plugin:ayrshare:ayrshare**, then **Authenticate**):
```text
/reload-plugins
/mcp
```
For an API key, a Profile-Key or X keys, open the plugin's settings dialog before signing in (changing a setting later ends the sign-in) with `/plugin configure ayrshare@ayrshare`. If the user added Ayrshare from Claude's plugin directory on claude.ai, the plugin's id is `ayrshare@synced`, so the command is `/plugin configure ayrshare@synced` (needs Claude Code 2.1.273 or later; `claude plugin list` shows the id; the dialog is also under `/plugin` → **Installed** → **ayrshare** → **Configure options**, and in VS Code under `/plugins` → the gear icon on the **ayrshare** row). The value is masked and stored in the system's secure credential store. Never ask the user to paste the key into the chat. `claude plugin install` from a shell does not show the dialog, so it has to be opened from a session. `/ayrshare:setup` walks the user through the fields.

**MCP only (no plugin)** — raw tools, no commands/agents/skills:
```bash
claude mcp add ayrshare --transport http \
  https://api.ayrshare.com/mcp \
  --header "Authorization: Bearer YOUR_API_KEY"
```

**CI / headless:** nobody can sign in there, so use an API key. Install the plugin, then run `claude plugin configure ayrshare@ayrshare --values-stdin < values.json` (Claude Code 2.1.285+), where the CI system writes `values.json` from its secret store, so the key never sits on a command line (details in `references/install.md`).

**Upgrading:** from 0.3.0 or 0.4.0, a saved key and the other settings keep working with nothing to re-enter. From 0.2.2 or earlier, the user signs in, or enters the key once: this version does not use environment variables. The plugin needs Claude Code 2.1.119 or later.

> **Verification gotcha:** a sign-in works right away. Saved settings do not by themselves reconnect the server: have the user run `/reload-plugins` (or restart Claude Code) after saving. Changing any setting also ends the sign-in, so a signed-in user signs in again after the reload; until then, a saved API key is used if there is one, and it may belong to a different account. Then call `mcp__ayrshare__get_connection_info` to confirm the account and default profile.

## Canonical client onboarding sequence

Onboarding a new client means creating a profile under your Business account, getting that client's social accounts linked, then acting as that profile.

1. **`mcp__ayrshare__create_profile`** (account-level) — pass a `title`; returns the new profile's `refId`. With an API key it also returns the `profileKey`: capture it and store it securely, because it is sensitive and shown once.
2. **Mint the linking URL with `mcp__ayrshare__generate_jwt_social_linking_url`,** passing the `refId` from step 1 as `profileRefId` when signed in, or the `profileKey` as `profileKey` with an API key. No settings change and no restart are needed. It needs **no private key or domain** and returns a hosted linking `url` (it works for the linking domain's lifetime, 5 minutes by default, or `expiresIn` minutes on the Max Pack). Hand the `url` to that client only; they open it in a browser to OAuth their accounts. (The Ayrshare dashboard's linking page and the REST endpoint `POST /profiles/link-sessions` are equivalent alternatives.) Requires a provisioned social-linking domain (Business/Enterprise). Full schema in `../profiles/SKILL.md`.
3. **Act as the new profile** for ongoing posting/analytics/comments/etc.: pass its `profileRefId` on each call. To make it the default for the whole connection, a signed-in user chooses **Re-authenticate** in `/mcp` and picks it; with an API key, they fill in the plugin's Profile-Key setting with `/plugin configure ayrshare@ayrshare` and run `/reload-plugins`. `create_profile`/`list_profiles` ignore both and stay account-level.
4. **Verify:** `mcp__ayrshare__list_profiles` shows the profile and its linked platforms; `mcp__ayrshare__get_post_history` (with the `profileRefId` argument) confirms you are acting on the right profile.

Don't over-railroad this. A client may already have a profile (check `list_profiles`), in which case skip to step 2.

## Retry safety (global — referenced by every group skill)

The server fails fast and surfaces errors. Your job is to **not paper over them**.

- **When a tool call fails, call `mcp__ayrshare__explain_error`** with the returned error `code` to translate the raw API error into plain language, then surface that explanation to the user. Do **not** silently retry.
- **Never auto-retry a write on a 4xx.** A 4xx means bad input, wrong key/permission, or a platform rule — a retry won't fix it and a re-post can duplicate. Surface the error (via `explain_error`) instead. This applies to all writes: `create_post`, `update_post`, `retry_post`, `add_comment`, `reply_comment`, `send_message`, `set_auto_response`, `create_profile`, and the webhook writes. (Separately, the plugin's confirm-before-acting prompt covers the live-social publish/send actions plus `create_profile`; the webhook writes are still writes (no auto-retry on a 4xx), but are reversible config and are not behind that prompt.)
- **`retry_post` is the ONLY correct way to re-attempt a failed post** — and only when the original error says it is retryable, and only once. Never re-run `create_post` to "try again" (that double-posts on platforms that already succeeded).
- **429 (rate limit):** at most **one** retry, after a short delay. No tight loops, no unbounded backoff.
- **Pre-flight validation:** `mcp__ayrshare__validate_post` checks content for platform-specific issues *before* publishing, and `mcp__ayrshare__validate_media` checks a media URL is reachable. Use them ahead of `create_post` — detail in the Posts and Media skills.
- **Onboarding step failure:** if `mcp__ayrshare__create_profile` fails (wrong plan, invalid key or expired sign-in, etc.) — **STOP and explain** (via `explain_error`) rather than pushing forward.

## Missing credentials / free-trial guidance

If the user has an Ayrshare account, tell them to sign in (`/mcp`, then **Authenticate**) or to fix the key with `/ayrshare:setup`. If they have **no Ayrshare account**, surface this signup link for a **28-day free trial of the Ayrshare Launch plan**:

```text
https://billing.ayrshare.com/b/9B6bJ15Oidr9fz615u1Nu0h?utm_source=claude
```

The `?utm_source=claude` query parameter MUST be preserved exactly — it is signup attribution. Do not alter, shorten, URL-encode differently, or drop it. Note that the *Launch* trial does not include Profiles; the Profiles / multi-profile features still require a **Business** plan.

## Gotchas

- **Losing track of which profile a call targets.** The per-call argument wins over the connection's default profile. Without an argument, calls act on that default: the profile picked at sign-in, else the Profile-Key setting, else the primary profile. Changing the Profile-Key setting does not change a default picked at sign-in. Call `get_connection_info` to see the default. The account-level tools (`create_profile`, `list_profiles`, `get_connection_info`) and the no-social-account tools (`validate_media`, `explain_error`, `generate_post`, `recommend_hashtags`) take no profile argument. On `get_platform_history` / `get_social_network_analytics`, a `userId`/`userName` lookup must run as the primary profile: when the default is a client profile, pass the `account.refId` that `get_connection_info` returns as `profileRefId` (it stands for the primary profile), or the call returns Error 400.
- **Reaching for a tool that doesn't exist.** There is no `get_user`, `delete_post`, `delete_comment`, `delete_profile`, or media upload/list/resize tool. Deleting profiles is done in the dashboard / REST API; linking a client's accounts is done by the client opening a `generate_jwt_social_linking_url` URL in their browser (the MCP mints the link but does not run the OAuth).
- **Verifying before the server reconnects.** Every change to the plugin's settings (key, Profile-Key, X keys) takes effect only after `/reload-plugins` or a restart; until then the old values are still sent. The change also ends the sign-in: with a saved API key, the plugin still shows as connected but acts as that key's account, so have a signed-in user sign in again. No sign-in and no key shows up as missing Ayrshare tools and **needs sign-in** in `/mcp`, not as a 401/403. After the reload, verify with `mcp__ayrshare__get_connection_info`.
- **Expecting a sign-in to cover X.** X calls also need the X Client ID and X Client Secret settings. Without them they return `419`, while other networks work.
- **Auto-retrying a failed write.** Never retry a write on a 4xx; call `explain_error` and surface it. To re-attempt a failed post use `retry_post` (once, only if retryable), never a second `create_post`. 429 gets exactly one retry.
- **Assuming a non-Business plan works for Profiles.** Profiles and multi-profile onboarding require a Business plan. A Launch/free-trial key fails these even though the key is valid for single-account posting.
- **Dropping `utm_source=claude`.** The trial link's query param is attribution; keep it byte-for-byte.
- **Assuming you must restart to switch clients.** You don't. Pass the target client's `profileRefId` as a tool argument and that single call acts as them. Change the connection's default only when you want every call to act as one client.
