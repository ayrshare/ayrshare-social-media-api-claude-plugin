# Ayrshare MCP Server: Installation

Full instructions for installing the Ayrshare MCP server in Claude Code. SKILL.md summarizes these; this file has the exact commands and the gotchas.

The Ayrshare MCP server is an **HTTP MCP server** at `https://api.ayrshare.com/mcp`. You connect by signing in with your Ayrshare account, or with your account's API key (from [app.ayrshare.com](https://app.ayrshare.com) → Settings → API Key). Both give the same tools.

## Option 1: Claude Code plugin (recommended)

Installs the MCP server plus the `/ayrshare:setup` command, the social-manager and profile-manager agents, and the trigger-based skills.

### Choose an install scope

First register this repo as a marketplace (one time):

```bash
claude plugin marketplace add ayrshare/ayrshare-social-media-api-claude-plugin
```

Then install the `ayrshare` plugin (`plugin@marketplace`) at the scope you want:

| Scope | Command | Where it's available |
|---|---|---|
| Global (default) | `claude plugin install ayrshare@ayrshare` | Every project on this machine |
| This project only | `claude plugin install ayrshare@ayrshare --scope local` | Current project, not committed to git |
| This project (shared) | `claude plugin install ayrshare@ayrshare --scope project` | Current project, committed to git with the team |

Whatever the scope, the sign-in or API key and the other settings apply once per user on this machine, in every project where the plugin is enabled. They cannot differ per project. To act as a different client in one project, pass the `profileRefId` argument on profile-scoped calls. A project that needs a different Ayrshare account (its own API key) can't get it from the plugin's settings. In that project, disable the plugin (`claude plugin disable ayrshare@ayrshare --scope local`) and add the server directly with that account's key (`claude mcp add ... --scope local`, see Option 2 below). That project then has the raw tools only, without the plugin's skills, agents or confirmation prompt.

### Sign in

For X keys or a Profile-Key, save those settings first (next section), then sign in: changing any setting later ends the sign-in.

After installing, inside Claude Code, run `/reload-plugins`, then `/mcp`. Select **plugin:ayrshare:ayrshare** and choose **Authenticate**. (From a shell, on Claude Code 2.1.186 or later: `claude mcp login plugin:ayrshare:ayrshare`.) The browser opens Ayrshare: sign in with the main account, pick a **Default profile** if the account has User Profiles, and choose **Approve**. The tools load right away. Run `mcp__ayrshare__get_connection_info` to confirm the account and default profile.

- To change the account or the default profile, choose **Re-authenticate**.
- To sign out, choose **Clear authentication** there (from a shell: `claude mcp logout plugin:ayrshare:ayrshare`), or choose **Disconnect** on the **Connected Apps** card at https://app.ayrshare.com/account. Resetting the API key also signs out every connected app.
- If an API key is saved too, the sign-in is used. After signing out, the plugin goes back to the saved key and stays connected. To disconnect fully, sign out and then uninstall the plugin at every scope `claude plugin list` shows, which deletes the saved key.

### Enter an API key or other settings

Needed only for an API key, a Profile-Key, or X/Twitter (X needs its keys with a sign-in too). Open the plugin's settings dialog inside Claude Code:

```text
/plugin configure ayrshare@ayrshare
```

If the plugin was added from Claude's plugin directory on claude.ai, Claude Code knows it as `ayrshare@synced`, so the command is `/plugin configure ayrshare@synced`; `claude plugin list` shows the id. Plugins from claude.ai appear in Claude Code 2.1.273 or later; on an older version, update Claude Code or install from this repository's marketplace. With any other id, or if the command doesn't open the dialog, the same dialog is under `/plugin`, on the **Installed** tab: select **ayrshare**, then **Configure options**. In the VS Code extension, type `/plugins` and click the gear icon on the **ayrshare** row. `claude plugin install` run from a shell does not show the dialog.

The dialog has six optional settings: the **Ayrshare API key** and five others (see *Optional configuration* below). Claude Code masks each value as it is typed and stores it in the system's secure credential store, not in a settings file. The plugin's bundled `.mcp.json` reads the values from there, so there is nothing else to set. `/ayrshare:setup` explains each field; it never asks for a key in the chat.

After saving, run `/reload-plugins` (or restart Claude Code) so the server connects with the new values. Then run `mcp__ayrshare__get_connection_info` to confirm.

**Changing any of these settings ends the sign-in**, so sign in again after the reload. Without a saved API key, `/mcp` shows **needs sign-in**. With a saved key, the plugin still shows as connected but uses that key, which may belong to a different account.

To rotate the key later, open the same dialog again and run `/reload-plugins` after saving.

Do not also run `claude mcp add`; a separate server is unnecessary and is the
common cause of a `403 / code 102` after setup. The plugin already provides its own
server (listed as `plugin:ayrshare:ayrshare`); a "duplicate" is an *extra*, separately
added `ayrshare` server at the same api URL (typically from a past `claude mcp add`,
shown as `ayrshare` defined in multiple scopes). `/ayrshare:setup` offers to remove only that
extra server, never the plugin's own and never the docs MCP.

### Upgrading

From 0.3.0 or 0.4.0, a saved API key and the other settings keep working. There is nothing to enter again.

From 0.2.2 or earlier: this version needs Claude Code 2.1.119 or later. It does not use environment variables. Sign in as above, or enter the same values once with `/plugin configure ayrshare@ayrshare` (or `/plugin configure ayrshare@synced` if you added it from Claude's plugin directory) and run `/reload-plugins`. X values always need to be entered. Then delete the old Ayrshare variables (listed in the [Claude Code Plugin docs](https://docs.ayrshare.com/additional/mcp-claude-code-plugin#credentials)) from wherever you put them: the `env` block of `~/.claude/settings.json`, `./.claude/settings.local.json` or `./.claude/settings.json`, or your shell profile. If the key was ever in a committed file such as `./.claude/settings.json`, it stays in git history, so generate a new key at app.ayrshare.com.

## Option 2: MCP only (no plugin)

If you only want the raw MCP tools without commands, agents, or skills:

```bash
claude mcp add ayrshare --transport http https://api.ayrshare.com/mcp
```

Then run `/mcp`, select **ayrshare** and choose **Authenticate**. Or connect with an API key:

```bash
claude mcp add ayrshare --transport http \
  https://api.ayrshare.com/mcp \
  --header "Authorization: Bearer YOUR_API_KEY"
```

Add `--scope local` to limit it to the current project. Unlike the plugin's settings, the second form keeps the key as plain text in Claude Code's config file, and the command itself can show up in shell history.

## Option 3: Install without a dialog (CI / headless)

A CI machine can't sign in, so it needs an API key. On Claude Code 2.1.285 or later, install the plugin, then pass the values in a JSON file on standard input, so the key never appears on a command line:

```bash
claude plugin marketplace add ayrshare/ayrshare-social-media-api-claude-plugin
claude plugin install ayrshare@ayrshare
claude plugin configure ayrshare@ayrshare --values-stdin < values.json
```

`values.json` holds a JSON object such as `{"api_key": "YOUR_API_KEY"}`. Have your CI system write it from its secret store as a file only the job can read. Saved values stay in that Claude Code configuration between runs, and sending an empty value does not clear one. On a shared or reused runner, export `CLAUDE_CONFIG_DIR` as a fresh folder before the commands above, so a Profile-Key saved by an earlier job is never reused; the job then needs its own Claude Code sign-in. In a step that always runs, even when the job fails, run `claude plugin uninstall ayrshare@ayrshare`, which removes the saved values, then delete the folder and `values.json`.

The keys are `api_key`, `profile_key`, `x_client_id`, `x_client_secret`, and the deprecated `x_api_key` and `x_api_secret`; keys you leave out keep their saved values. Older Claude Code versions only take each setting as `--config KEY=VALUE` on `claude plugin install`. A value on the command line can show up in shell history and in the process list, so use `--config` only on a machine nobody else uses.

## Optional configuration

The plugin's bundled `.mcp.json` sends these optional headers from settings that default to
empty, so you turn each feature on by filling in the setting with
`/plugin configure ayrshare@ayrshare`, then running `/reload-plugins`. Leave a setting empty and its header is sent empty,
which the server treats as "not provided" (no effect; the one exception is half of an X pair, which fails every call with `419`), so there is no manual
`.mcp.json` editing and nothing to undo on `claude plugin update`.

| Setting | Description |
|---|---|
| **Profile-Key** (`profile_key`) | Sets the `Profile-Key` header so the whole connection defaults to a specific client profile. When you sign in and pick a client profile as the default, that choice is used instead. For one-off or runtime profile selection, pass `profileRefId` as a tool argument on a profile-scoped call instead; it takes precedence over the default and needs no restart. To go back to the primary profile, uninstall the plugin at every scope `claude plugin list` shows (saved values are deleted only when the last scope goes; the default is `--scope user`), reinstall it at the same scopes, and re-enter the API key if you use one and any X credentials. If you sign in, do that last. A `--scope project` uninstall edits the committed `.claude/settings.json`, so reinstall before committing. A blank field in the dialog, or an empty value sent with `--values-stdin`, keeps the saved value. See the auth model in SKILL.md. |
| **X Client ID** (`x_client_id`) + **X Client Secret** (`x_client_secret`) | Your X app's OAuth 2.0 pair, required for X/Twitter calls (posting, analytics, messages), even when you sign in, unless you still use the deprecated API Key pair, under the BYO-key mandate (effective March 31, 2026). The Client ID is in the X Developer Console under Apps, your app, Keys & Tokens, OAuth 2.0 keys; X shows the full Client Secret only once, when the app's user authentication is set up. These map to the `X-Twitter-OAuth2-Client-Id` / `X-Twitter-OAuth2-Client-Secret` headers, on every X-targeting request, for all sub-profiles. |
| **X API Key** (`x_api_key`) + **X API Secret** (`x_api_secret`), deprecated | The older OAuth 1.0a pair (Consumer Key and Consumer Key Secret in the X Developer Console, under Keys & Tokens, OAuth 1.0 Keys), sent as the `X-Twitter-OAuth1-Api-Key` / `X-Twitter-OAuth1-Api-Secret` headers. Only for an X app created before December 1, 2026, for X accounts linked with this pair, until March 31, 2027, when X turns it off. To move to the Client ID pair without your users linking X again, see `/ayrshare:setup` or the README. |

To use X, fill in both values of at least one X pair: no X values → error `419` (`x_credentials_required`) on any X call; only one value of a pair → error `419` naming the missing value on every Ayrshare call, on any network, even when the other pair is complete. With both pairs filled in, an X account linked with the Client ID uses that pair, and an account still on the API Key pair keeps it and does not move. A linking URL uses the Client ID pair when it is set.

## Notes

- A **Business plan** is required for the Profiles / multi-profile tools (`mcp__ayrshare__create_profile`, `mcp__ayrshare__list_profiles`, `mcp__ayrshare__generate_jwt_social_linking_url`). `generate_jwt_social_linking_url` mints a client's social-account linking URL for the target profile (`profileRefId` when signed in, `profileKey` with an API key) and additionally requires a provisioned social-linking domain (Business/Enterprise plans). Deleting profiles is done in the Ayrshare dashboard / REST API, not via an MCP tool.
- No account yet? Start a 28-day free trial of the Launch plan (see SKILL.md for the attributed signup link). Note the Launch trial does not include Profiles.
- Every change to the settings takes effect only after `/reload-plugins` or a restart. A sign-in needs no reload, but any change to the settings ends it, so sign in again afterwards. With no sign-in and no API key, the Ayrshare tools are missing and `/mcp` shows **needs sign-in**; there is no 401/403.
