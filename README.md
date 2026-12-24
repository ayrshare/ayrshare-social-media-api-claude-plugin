# Ayrshare for Claude Code

The unified social media API for AI agents. Publish, schedule, and analyze across 14+ networks directly from Claude Code, with post history for brand voice and validation against each platform's rules before every post. Powered by the [Ayrshare](https://www.ayrshare.com) API.

## Install

```bash
claude plugin marketplace add ayrshare/ayrshare-social-media-api-claude-plugin
claude plugin install ayrshare@ayrshare
```

Requires Claude Code 2.1.119 or later. Then connect your Ayrshare account inside Claude Code:

1. Run `/reload-plugins` (or restart Claude Code).
2. Run `/mcp`, select **plugin:ayrshare:ayrshare**, and choose **Authenticate**.
3. Your browser opens Ayrshare. Sign in, pick a default profile if your account has User Profiles, and choose **Approve**.

There is no key to copy. If you'd rather use an API key, or you post to X/Twitter, open the plugin's settings with `/plugin configure ayrshare@ayrshare`; see [Connect your account](#connect-your-account). `/ayrshare:setup` walks you through all of it.

Then use the plugin by **asking in plain English** (e.g. "show my recent Instagram posts", "post this to LinkedIn tomorrow at 9am"); the tools fire on intent, and the trigger-skills route them. `/ayrshare:setup` is the only slash command, so there is no `/ayrshare:post` or `/ayrshare:get_post_history` to type.

## Overview

The plugin lets an agent run the full social workflow without leaving Claude Code. Before publishing, the agent validates each post against the target network's rules and asks you to confirm, so avoidable rejections are caught before anything goes live. A single request publishes to Facebook, Instagram, LinkedIn, X, TikTok, YouTube, Pinterest, Reddit, Telegram, Threads, Bluesky, and others. Post history is available for matching a brand's voice, and analytics can be read back to inform the next post. Platform integrations are maintained by Ayrshare, so upstream API changes are handled outside your code. The API currently handles 30M+ calls per day.

## The loop

- **Learn**. Retrieve a profile's post history for brand-voice context and review how past posts performed.
- **Act**. Publish and schedule across 13+ networks in a single call.
- **Observe**. Read live analytics to inform the next post.
- **Stay safe**. Validate each post against platform rules, then confirm before publishing.

---
## Why use the API instead of a custom integration?

An LLM can generate an OAuth flow, but it does not cover Meta Tech Provider approval, X's pay-per-use API changes, or ongoing maintenance when a network changes its rules. The plugin handles:

- **Pre-publish validation**. `validate_post` dry-runs content against each network's rules (length, format, media requirements) before you publish, and `validate_media` checks that a media URL is reachable before you attach it in `mediaUrls`. X BYOK is supported for the 2026 mandate, and platform integrations are maintained so an upstream API change does not break your integration.
- **One call, 13+ networks**. A single request publishes to all connected platforms, each validated against its own rules.
- **Multi-tenant**. Post on behalf of many user profiles rather than a single brand.
- **History API**. Retrieve a profile's past posts for brand-voice context, and use historical performance data to inform future posts.

### Safety

By default the plugin validates a post and requests confirmation before publishing. The agent prepares the draft; the user approves it.

A `PreToolUse` hook (`hooks/hooks.json`) also makes Claude Code ask you before it runs any tool with a live side effect. If you decline, the tool does not run and no request reaches Ayrshare. The hook covers these tools:

| Tool | Why it asks |
|---|---|
| `create_post`, `update_post`, `retry_post` | Publishes, schedules, or changes a post on real social accounts. |
| `add_comment`, `reply_comment` | Posts a comment in public. |
| `send_message` | Sends a direct message. |
| `set_auto_response` | Turns the DM auto-responder on or off, or changes its reply. |
| `create_profile` | Creates a client profile, which uses profile quota and cannot be deleted through MCP. |
| `update_ad` | Pauses, resumes, deletes, or archives a boosted ad, which changes real ad spend. The same status is also set on the ad's ad set and campaign, so other ads there change too. |
| `boost_post` | Boosts a published post as a paid ad, which spends real money from the ad account. |
| `register_webhook`, `unregister_webhook` | Changes where Ayrshare sends your account's events, including message and comment content. |

The hook matches each tool under both names Claude Code can give it: `mcp__plugin_ayrshare_ayrshare__<tool>` when the server comes from this plugin, and `mcp__ayrshare__<tool>` when you registered the server yourself under the name `ayrshare`.

Versions before 0.2.2 never showed this prompt for plugin installs, because the hook only listed the `mcp__ayrshare__<tool>` names. To update, see [Updating](#updating).

---

## Prerequisites

- [Claude Code](https://claude.ai/code) installed
- An Ayrshare account. Sign in with it, or use its API key from [app.ayrshare.com](https://app.ayrshare.com) under **Settings → API Key**. No account yet? Get a [28 day free trial here](https://billing.ayrshare.com/b/9B6bJ15Oidr9fz615u1Nu0h?utm_source=github)

---

## Installation

### Plugin installation scopes

The plugin scope controls where commands, agents, and skills are available. First register this repo as a marketplace (one time):

```bash
claude plugin marketplace add ayrshare/ayrshare-social-media-api-claude-plugin
```

Then install the `ayrshare` plugin (`plugin@marketplace`) at the scope you want:

| Scope | Command | Where it's available |
|---|---|---|
| Global (default) | `claude plugin install ayrshare@ayrshare` | Every project on this machine |
| This project only | `claude plugin install ayrshare@ayrshare --scope local` | Current project, not committed to git |
| This project (shared) | `claude plugin install ayrshare@ayrshare --scope project` | Current project, committed to git with the team |

Whatever scope you install at, your sign-in or API key and the other settings apply once per user on this machine, in every project where the plugin is enabled. To act as a different client in one project, name the client in your request (see [Optional Configuration](#optional-configuration)). A project that needs a different Ayrshare account (its own API key) can't get it from the plugin's settings. In that project, disable the plugin (`claude plugin disable ayrshare@ayrshare --scope local`) and add the server directly with that account's key (`claude mcp add ... --scope local`, see [MCP only](#mcp-only-no-plugin)). That project then has the raw tools only, without the plugin's skills, agents or confirmation prompt.

### Connect your account

#### Sign in (recommended)

If you use X or want a Profile-Key, save those [settings](#settings-api-key-profile-key-and-x-keys) first, then sign in: changing any setting later ends your sign-in.

Inside Claude Code, run `/mcp`, select **plugin:ayrshare:ayrshare**, and choose **Authenticate**. From a shell, `claude mcp login plugin:ayrshare:ayrshare` does the same (Claude Code 2.1.186 or later). Your browser opens Ayrshare. Sign in with your main account, pick a **Default profile** if your account has User Profiles, and choose **Approve**. The tools load right away.

- Calls act on the default profile unless you ask for another one. Ask "which Ayrshare account am I connected to?" to check.
- To change the account or the default profile, choose **Re-authenticate**. Choosing your primary profile there does not turn off a saved **Profile-Key**: calls still act as that client until you remove it (see [Optional Configuration](#optional-configuration)).
- To sign out, choose **Clear authentication** there (from a shell: `claude mcp logout plugin:ayrshare:ayrshare`), or choose **Disconnect** on the **Connected Apps** card of your [Account page](https://app.ayrshare.com/account). Resetting your API key also signs out every connected app.
- If you sign in while an API key is saved, the sign-in is used. After you sign out, the plugin goes back to the saved key and stays connected. To disconnect fully, sign out and then uninstall the plugin at every scope `claude plugin list` shows, which deletes the saved key.

#### Settings: API key, Profile-Key and X keys

```text
/plugin configure ayrshare@ayrshare
```

Every field is optional: an **Ayrshare API key** if you don't sign in, a **Profile-Key**, your **X Client ID** and **X Client Secret** (needed for X/Twitter even when you sign in), and the deprecated **X API Key** and **X API Secret** (see [Optional Configuration](#optional-configuration)). Claude Code masks each value as you type it and keeps it in your system's secure credential store, not in a settings file or the chat. `claude plugin install` run from a shell does not show this dialog, so open it from a session afterwards. After saving, and after any later change to these settings, run `/reload-plugins` (or restart Claude Code) so the server reconnects with the new values.

**Changing any of these settings ends your sign-in**, so sign in again after you save and reload. Without a saved API key, `/mcp` shows that the plugin needs you to sign in. With a saved key, the plugin still shows as connected but uses that key, which may belong to a different account. Ask "which Ayrshare account am I connected to?" before you post.

If the command doesn't open the settings, run `/plugin`, open the **Installed** tab, select **ayrshare**, then **Configure options**. In the VS Code extension, type `/plugins` and click the gear icon on the **ayrshare** row.

The command needs the plugin's full id. It is `ayrshare@ayrshare` when you installed from this repository's marketplace, as above, and `ayrshare@synced` when you added Ayrshare from Claude's plugin directory on claude.ai (which needs Claude Code 2.1.273 or later). `claude plugin list` shows which one you have.

#### If you also have the Ayrshare connector in Claude

Claude Code uses either this plugin's connection or the Ayrshare connector you added in Claude, never both:

- **In a terminal**, it uses the plugin.
- **In VS Code, `claude -p` and Agent SDK sessions**, it uses the connector. The connector doesn't send the settings you saved in the plugin, so X/Twitter calls return error `419` even with your X keys filled in.

To use the plugin in those sessions too, add this to `~/.claude/settings.json` and start a new session. Your other connectors stay on:

```json
{
  "deniedMcpServers": [{ "serverName": "claude.ai Ayrshare" }]
}
```

If you gave the connector another name, use that name after `claude.ai `. If you don't use the connector in Claude at all, you can disconnect it there instead.

### Updating

Installed from this repository's marketplace (`ayrshare@ayrshare`): run `claude plugin marketplace update ayrshare`, then `claude plugin update ayrshare@ayrshare`, and restart Claude Code. Added from Claude's plugin directory (`ayrshare@synced`): Claude Code picks up the new version the next time it starts.

**From 0.3.0 or 0.4.0:** your saved API key and other settings keep working. There is nothing to enter again. To stop using the key, sign in as above.

#### Upgrading from 0.2.2 or earlier

Later versions don't use environment variables. After updating, sign in (see [Connect your account](#connect-your-account)), or enter the same values once with `/plugin configure ayrshare@ayrshare` (`ayrshare@synced` if you added it from Claude's plugin directory) and run `/reload-plugins`. X values always need to be entered. You can then delete the old Ayrshare variables (listed in the [Claude Code Plugin docs](https://docs.ayrshare.com/additional/mcp-claude-code-plugin#credentials)) from wherever you put them: the `env` block of `~/.claude/settings.json`, `./.claude/settings.local.json` or `./.claude/settings.json`, or your shell profile. If the key was ever in a committed file such as `./.claude/settings.json`, it stays in git history, so generate a new key at [app.ayrshare.com](https://app.ayrshare.com).

---

### Detailed walkthroughs

#### Global: available in all your projects

```bash
# 1. Register the marketplace (one time)
claude plugin marketplace add ayrshare/ayrshare-social-media-api-claude-plugin

# 2. Install the plugin globally (user is the default scope)
claude plugin install ayrshare@ayrshare

# 3. Load it, then sign in. Run inside Claude Code:
/reload-plugins
/mcp
```

Commands, agents, and skills are available in every project. No project files are modified.

---

#### This project only: local, not committed

```bash
# 1. Register the marketplace (one time)
claude plugin marketplace add ayrshare/ayrshare-social-media-api-claude-plugin

# 2. Install scoped to the current project (not committed to git)
claude plugin install ayrshare@ayrshare --scope local

# 3. Load it, then sign in. Run inside Claude Code:
/reload-plugins
/mcp
```

Commands, agents, and skills only appear in this project.

---

#### This project: committed with the team

```bash
# 1. Register the marketplace (one time)
claude plugin marketplace add ayrshare/ayrshare-social-media-api-claude-plugin

# 2. Install scoped to the project (committed to git)
claude plugin install ayrshare@ayrshare --scope project

# 3. Each developer loads it, then signs in. Run inside Claude Code:
/reload-plugins
/mcp
```

The plugin is committed to the repo so the whole team gets it automatically. The repo holds no key: each developer signs in, or enters their own key, on their own machine.

---

### MCP only (no plugin)

If you only want the raw MCP tools without commands, agents, or skills:

```bash
claude mcp add ayrshare --transport http \
  https://api.ayrshare.com/mcp \
  --header "Authorization: Bearer YOUR_API_KEY"
```

Add `--scope local` to limit it to the current project. The key is stored permanently in Claude Code's config — run once and you are done. Unlike the plugin's settings, this keeps the key as plain text in Claude Code's config file, and the command itself can show up in shell history.

---

### Installing without a dialog (CI / headless)

A CI machine can't sign in, so it needs an API key. On Claude Code 2.1.285 or later, install the plugin, then pass the values in a JSON file on standard input, so the key never appears on a command line:

```bash
claude plugin marketplace add ayrshare/ayrshare-social-media-api-claude-plugin
claude plugin install ayrshare@ayrshare
claude plugin configure ayrshare@ayrshare --values-stdin < values.json
```

`values.json` holds a JSON object such as `{"api_key": "YOUR_API_KEY"}`. Have your CI system write it from its secret store as a file only the job can read. Saved values stay in that Claude Code configuration between runs, and sending an empty value does not clear one. On a shared or reused runner, export `CLAUDE_CONFIG_DIR` as a fresh folder before the commands above, so a Profile-Key saved by an earlier job is never reused; the job then needs its own Claude Code sign-in. In a step that always runs, even when the job fails, run `claude plugin uninstall ayrshare@ayrshare`, which removes the saved values, then delete the folder and `values.json`.

The keys are `api_key`, `profile_key`, `x_client_id`, `x_client_secret`, and the deprecated `x_api_key` and `x_api_secret`; keys you leave out keep their saved values. Older Claude Code versions only take each setting as `--config KEY=VALUE` on `claude plugin install`. A value on the command line can show up in shell history and in the process list, so use `--config` only on a machine nobody else uses.

---

## Credentials by surface

Every plugin setting is optional: `api_key`, `profile_key`, `x_client_id`, `x_client_secret`, and the deprecated `x_api_key` and `x_api_secret`. How you connect depends on the surface:

| Surface | How you connect | Default client profile | X keys |
|---|---|---|---|
| **Claude Code** (CLI / IDE / desktop "Code" tab) | Sign in with `/mcp`, or enter an API key with `/plugin configure ayrshare@ayrshare` | Picked when you sign in, or the `profile_key` setting | `x_client_id` + `x_client_secret` settings (or the deprecated `x_api_key` + `x_api_secret`) |
| **Cowork, claude.ai and the Claude desktop app** | Sign in to the Ayrshare connector | Picked when you sign in | Not available yet |
| **CI / headless** | API key: `claude plugin configure --values-stdin` (2.1.285+), or `--config` on `claude plugin install` | `profile_key` | `x_client_id` + `x_client_secret` (or the deprecated `x_api_key` + `x_api_secret`) |

## Cowork, claude.ai and the desktop app

These apps don't show a plugin's settings, so you connect by signing in:

1. In Claude, open **Plugins** and select the Ayrshare plugin.
2. Under **Connectors**, choose **Connect** next to Ayrshare. If it already says **Connected**, you're done.
3. Sign in to Ayrshare and choose **Approve**.

To check, ask "which Ayrshare account am I connected to?" in a new conversation. The steps are the same whether your Claude shows Cowork as its own option or combines it with chat.

To connect without the plugin, add Ayrshare as a custom connector. See [Sign in from Claude](https://docs.ayrshare.com/additional/mcp-action-connect#sign-in-from-claude) for each step, including Team and Enterprise organizations.

X/Twitter tools don't work there yet. X calls need your X app's keys in request headers, and these apps don't accept those headers for Ayrshare today, so X calls return error `419`. Use Claude Code for X.

A Claude Code **`managed-mcp.json`** (see the [managed MCP docs](https://code.claude.com/docs/en/managed-mcp.md)) does not apply to Cowork, and it turns off this plugin's own server in Claude Code.

---

## Commands

| Command | Description |
|---|---|
| `/ayrshare:setup` | Sign in, or set up an API key, Profile-Key and X keys |

The former `/ayrshare:post`, `/ayrshare:analytics`, and `/ayrshare:profiles` commands were consolidated into the **social-manager** and **profile-manager** agents and the trigger-based skills below.

---

## Skills

Trigger-based skills activate automatically on intent (even when you don't name Ayrshare) and teach Claude how to drive the MCP tools correctly: the auth model (sign-in or API key, plus optional profile selection by `Profile-Key` header or a per-call argument), retry safety, and platform quirks. They cover 28 of the server's 35 tools. The seven ads tools (`list_ad_accounts`, `list_ads`, `get_ad_history`, `search_ad_targeting`, `create_audience`, `update_ad`, `boost_post`) do not have a skill yet. **Start with `getting-started`**; every group skill cross-links to it.

| Skill | Tools | Use when |
|---|---|---|
| `getting-started` | (cross-cutting) | Installing/configuring the plugin, any 401/403, "which credential do I use", onboarding a client, or a missing sign-in or API key. Home of the auth model (sign-in or API key, plus `Profile-Key` header or per-call argument), onboarding sequence, retry/`explain_error` rules, and the free-trial link. |
| `post` | `create_post`, `validate_post`, `get_post`, `update_post`, `retry_post` | Validating, posting, scheduling, editing, fetching, or retrying social content. |
| `history` | `get_post_history`, `get_platform_history` | Listing posts sent via Ayrshare, or native posts (incl. ones not made via Ayrshare) and finding native Social Post IDs. |
| `analytics` | `get_post_analytics`, `get_post_analytics_by_social_id`, `get_social_network_analytics` | Per-post analytics (by Ayrshare or native Social Post ID) or account/network analytics (followers, reach, impressions). |
| `comments` | `get_comments`, `add_comment`, `reply_comment` | Reading, adding, or replying to comments on a post. |
| `messages` | `get_messages`, `send_message`, `get_auto_response`, `set_auto_response` | Reading/sending direct messages (Facebook, Instagram, X) or configuring the DM auto-responder. |
| `profiles` | `get_connection_info`, `list_profiles`, `create_profile`, `generate_jwt_social_linking_url` | Checking which account and profile you are acting as, creating or listing client profiles (account-level), or minting a client's social-account linking URL for the target profile (Business/Enterprise plan). |
| `media` | `validate_media` | Checking a media URL is reachable before posting (media is referenced by URL; there is no upload/library/resize tool). |
| `generate` | `generate_post`, `recommend_hashtags` | Drafting AI post copy (never publishes) or suggesting hashtags for a keyword (TikTok-sourced; uses the targeted profile's linked TikTok account). |
| `webhooks` | `register_webhook`, `unregister_webhook`, `list_webhooks` | Subscribing to push notifications (e.g. when a scheduled post publishes) instead of polling. |
| `errors` | `explain_error` | Decoding an Ayrshare error code into a plain-English cause + fix. |
| `draft-in-brand-voice` | (workflow: `get_platform_history`/`get_post_history` → `get_post_analytics` → `generate_post` → `validate_post`) | Writing on-brand content by matching a profile's established voice from its post history; drafts only. |
| `plan-and-schedule-campaign` | (workflow: `validate_post` → `create_post` per post, with `scheduleDate`) | Planning and scheduling a multi-post, multi-platform campaign or content calendar, validating each post first. |

The last two are multi-step **workflow** skills: they orchestrate the tools above rather than adding new ones. Skills and agents refer to tools by their short `mcp__ayrshare__<action>` name (e.g. `mcp__ayrshare__create_post`). When the server comes from this plugin, Claude Code names the same tool `mcp__plugin_ayrshare_ayrshare__<action>`.

---

## Optional Configuration

If you use an API key, it is the plugin's `api_key` setting, which the `ayrshare` server's `.mcp.json` sends in the `Ayrshare-Api-Key` header. When you sign in, Claude Code sends the sign-in with each call instead, and it is used even if a key is saved. A default profile comes from the `Profile-Key` connection header or from the profile you pick when you sign in. A `profileRefId` tool argument on a profile-scoped call, or `profileKey` with an API key, picks another profile for that call (the argument wins; a few utility/AI tools such as `generate_post` and `recommend_hashtags` are excluded, see `getting-started`). The per-call argument lets an agent act as a client it learns at runtime without changing settings or restarting.

The optional `Profile-Key` and X BYOK headers come from settings that default to empty, so you turn each one on by filling it in with `/plugin configure ayrshare@ayrshare` and running `/reload-plugins`. Leave a setting empty and its header goes out empty, which the server treats as not provided. No `.mcp.json` editing, and nothing to redo after `claude plugin update`.

### Act as a specific client profile (`profile_key` setting or a tool argument)

Fill in the **Profile-Key** setting to default the whole connection to one client; the bundled `Profile-Key: ${user_config.profile_key}` header carries it. With it empty, calls act on the account's primary profile. If you sign in and pick a client profile as the default, that choice is used instead of this setting; to change it, choose **Re-authenticate** in `/mcp`.

To go back to the primary profile, remove the plugin and add it again. Clearing the field doesn't work: a blank field in the settings dialog keeps the saved value, and so does an empty value sent with `--values-stdin`. Claude Code deletes saved values only when it removes the plugin's last installed scope, so uninstall it at every scope `claude plugin list` shows, for example `claude plugin uninstall ayrshare@ayrshare --scope project` (the default is `--scope user`). Then install it again at the same scopes and re-enter your API key if you use one, plus your X keys if you use X. If you sign in, do that last. Uninstalling and reinstalling at `--scope project` edits the project's committed `.claude/settings.json`; reinstall before you commit, so teammates keep the plugin. For a plugin added from Claude's plugin directory, remove it on claude.ai, add it again, and re-enter your settings. To act as a client for a single call instead, name the client in your request, or pass `profileRefId` (the `refId` that `list_profiles` returns) as a tool argument on a profile-scoped call. With an API key, `profileKey` works too. It takes precedence over the default, with no restart. The `generate_jwt_social_linking_url` tool needs the client's `profileRefId` when you are signed in, or its `profileKey` with an API key. You do not pass a private key or domain, but the account must still have a **provisioned social-linking domain (Business/Enterprise)**; without one the call returns error `189` ("Missing or incorrect domain").

### Bring-your-own X/Twitter app (BYOK)

Any X/Twitter call (posting, analytics, messages) requires your own X Developer App (the [X BYO-key mandate](https://www.ayrshare.com/docs/apis/overview#x/twitter-byo-credentials), effective March 31, 2026). This is the same whether you sign in or use an API key: signing in doesn't add X keys. To create and set up the app, follow [Ayrshare's X app setup guide](https://docs.ayrshare.com/x-api-setup). Then fill in your app's OAuth 2.0 pair with `/plugin configure ayrshare@ayrshare`:

- **X Client ID** (`x_client_id`): from the X Developer Console under **Apps**, your app, **Keys & Tokens**, then **OAuth 2.0 keys**; sent as the `X-Twitter-OAuth2-Client-Id` header.
- **X Client Secret** (`x_client_secret`): X shows it in full only once, when you set up the app's user authentication; sent as the `X-Twitter-OAuth2-Client-Secret` header.

X apps created on or after December 1, 2026 can post only with this pair, and X turns OAuth 1.0a off for every app on March 31, 2027. Until then, an app created before December 1, 2026 can keep using its API Key pair, for the X accounts linked with it, in two deprecated settings. After that date, X accounts still on the API Key pair must link X again, so move before then (see below):

- **X API Key** (`x_api_key`), called Consumer Key in the X Developer Console (Keys & Tokens, OAuth 1.0 Keys); sent as the `X-Twitter-OAuth1-Api-Key` header.
- **X API Secret** (`x_api_secret`), called Consumer Key Secret; sent as the `X-Twitter-OAuth1-Api-Secret` header.

How the two pairs work:

- The same X keys are sent on every X request, for all sub-profiles.
- Fill in both values of a pair. With no X values, an X/Twitter request returns error `419` (`x_credentials_required`). With only one value of a pair, every Ayrshare call, on any network, returns error `419` naming the missing value, even when the other pair is complete. So filling in only the X Client ID, for example, stops all calls until you fill in the X Client Secret.
- If both pairs are filled in, an X account linked with the X Client ID uses that pair. An account still on the X API Key pair keeps using that pair and does not move.
- A linking URL from `generate_jwt_social_linking_url` uses the X Client ID pair when it is set.

#### Move from the X API Key pair to the X Client ID pair

Filling in the two new fields is not enough: while your X API Key pair is still saved, your X accounts stay on it. When the plugin sends only the X Client ID pair of the same X app, Ayrshare moves the X accounts linked with that app, starting with the next X call, and your users don't link X again. A Client ID from a different X app gets error `419` (or a `556` that keeps coming back) and moves no accounts; X calls fail until you follow the `419` step below.

Removing the plugin deletes every saved value, and the settings dialog never shows them. Before you start, have your Ayrshare API key (unless you sign in), any Profile-Key, and your X API Key and X API Secret ready.

1. Get your app's Client ID and Client Secret. If your app has no Client ID yet, set up its user authentication with OAuth 2.0, as the [setup guide](https://docs.ayrshare.com/x-api-setup) shows. If you never saved the Client Secret, or lost it, you can rotate it in the X Developer Console (**Keys & Tokens**, **Rotate** next to **Client Secret**), but only if no X account is linked with the Client ID yet. Rotating ends those links, and each of those accounts would have to link X again. They are, for example, if you typed the Client ID into the old X Consumer Key field in version 0.3.0, made a linking URL while the X Client ID was saved, or ever sent this Client ID to Ayrshare another way (the dashboard, the REST API or your own linking URLs). If you're not sure, don't rotate. For the same reason, never rotate it after you move.
2. Uninstall the plugin at every scope `claude plugin list` shows and add it again, as described for the Profile-Key above. A saved value can't be cleared any other way. Then open `/plugin configure ayrshare@ayrshare`, enter your Ayrshare API key if you use one, any Profile-Key, and only the X Client ID and X Client Secret, and run `/reload-plugins`. If you sign in, do that last.
3. Make one read-only X call for a profile with X linked, for example ask for its X analytics. If it works, that account has moved. Ayrshare then moves your other X accounts linked with the same app in the background, without a call of their own. If one of them later gets error `419`, follow the steps below for it.
   - **Error `556`:** X is briefly unavailable. Wait a few minutes and try again. If it keeps coming back, the Client Secret may be wrong, so treat it like a `419`.
   - **Error `419`:** the account didn't move. X refused the new pair, or the account can't move yet. Enter your X API Key and X API Secret again so X keeps working (accounts that already moved keep using the X Client ID pair), run `/reload-plugins`, sign in again if you use sign-in, make one X call with them, and check that both pairs come from the same X app. Then repeat steps 2 and 3. Before you retry the same Client ID and Client Secret, wait about 15 minutes. Different values are checked right away.
   - **Still `419` after a call with the API Key pair works:** that X account can't move. Link X again for it with the X Client ID pair (for a client profile, through `generate_jwt_social_linking_url`).

If you typed your Client ID and Client Secret into the fields that version 0.3.0 called X Consumer Key and X Consumer Secret, X keeps working. Enter the same two values in the new X Client ID and X Client Secret fields too. You can leave the old fields as they are. If you no longer have the Client Secret, leave everything as it is: X keeps working, and rotating the secret would end your X links. Not sure which pair you typed? Follow the move steps above, but don't rotate the Client Secret.

---

## Supported Platforms

Facebook, Instagram, LinkedIn, X (Twitter), TikTok, YouTube, Pinterest, Reddit, Telegram, Threads, Bluesky, Snapchat, and Google Business Profile — depending on your Ayrshare plan and connected profiles.

---

## Privacy

The plugin sends your requests, your sign-in or API key, and the optional settings above, only to the Ayrshare API at `https://api.ayrshare.com/mcp`. See the [Ayrshare privacy policy](https://www.ayrshare.com/privacy/).

---

## Resources

- [Ayrshare API Docs](https://docs.ayrshare.com)
- [Ayrshare Dashboard](https://app.ayrshare.com)
- [Claude Code Docs](https://docs.anthropic.com/claude-code)
