# Ayrshare MCP Server: Installation

Full instructions for installing the Ayrshare MCP server in Claude Code. SKILL.md summarizes these; this file has the exact commands and the gotchas.

The Ayrshare MCP server is an **HTTP MCP server** at `https://api.ayrshare.com/mcp`. It authenticates with the header `Authorization: Bearer <API key>`, where the key is your **account-level Business plan API key** (from [app.ayrshare.com](https://app.ayrshare.com) → Settings → API Key). With the plugin, the key is the plugin's `api_key` setting; it is not a per-call argument.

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

Whatever the scope, the API key and the other settings are saved once per user on this machine and apply in every project where the plugin is enabled. They cannot differ per project. To act as a different client in one project, pass the `profileKey` argument on profile-scoped calls. A project that needs a different Ayrshare account (its own API key) can't get it from the plugin's settings. In that project, disable the plugin (`claude plugin disable ayrshare@ayrshare --scope local`) and add the server directly with that account's key (`claude mcp add ... --scope local`, see Option 2 below). That project then has the raw tools only, without the plugin's skills, agents or confirmation prompt.

### Enter the key

After installing, open the plugin's settings dialog inside Claude Code:

```text
/plugin configure ayrshare@ayrshare
```

If the plugin was added from Claude's plugin directory on claude.ai, Claude Code knows it as `ayrshare@synced`, so the command is `/plugin configure ayrshare@synced`; `claude plugin list` shows the id. Plugins from claude.ai appear in Claude Code 2.1.273 or later; on an older version, update Claude Code or install from this repository's marketplace. With any other id, or if the command doesn't open the dialog, the same dialog is under `/plugin`, on the **Installed** tab: select **ayrshare**, then **Configure options**. In the VS Code extension, type `/plugins` and click the gear icon on the **ayrshare** row. `claude plugin install` run from a shell does not show the dialog.

The dialog asks for the **Ayrshare API key** (required) and five optional settings (see *Optional configuration* below). Claude Code masks each value as it is typed and stores it in the system's secure credential store, not in a settings file. The plugin's bundled `.mcp.json` reads the values from there, so there is nothing else to set. `/ayrshare:setup` explains each field; it never asks for a key in the chat.

After saving, run `/reload-plugins` (or restart Claude Code) so the server connects with the new values. Then run `mcp__ayrshare__get_post_history` (a plan-agnostic read; `list_profiles` needs a Business plan) to confirm.

To rotate the key later, open the same dialog again and run `/reload-plugins` after saving.

Do not also run `claude mcp add`; a separate server is unnecessary and is the
common cause of a `403 / code 102` after setup. The plugin already provides its own
server (listed as `plugin:ayrshare:ayrshare`); a "duplicate" is an *extra*, separately
added `ayrshare` server at the same api URL (typically from a past `claude mcp add`,
shown as `ayrshare` defined in multiple scopes). `/ayrshare:setup` offers to remove only that
extra server, never the plugin's own and never the docs MCP.

### Upgrading from 0.2.2 or earlier

This version needs Claude Code 2.1.119 or later. Earlier plugin versions read the key from the `AYRSHARE_API_KEY` environment variable (and the optional `AYRSHARE_PROFILE_KEY`, `X_TWITTER_OAUTH1_API_KEY` and `X_TWITTER_OAUTH1_API_SECRET`). This version no longer reads them, and its tools do not load until you enter the key. Enter the same values once with `/plugin configure ayrshare@ayrshare` (or `/plugin configure ayrshare@synced` if you added it from Claude's plugin directory), run `/reload-plugins`, then delete the old variables from wherever you put them: the `env` block of `~/.claude/settings.json`, `./.claude/settings.local.json` or `./.claude/settings.json`, or your shell profile. If the key was ever in a committed file such as `./.claude/settings.json`, it stays in git history, so generate a new key at app.ayrshare.com.

## Option 2: MCP only (no plugin)

If you only want the raw MCP tools without commands, agents, or skills:

```bash
claude mcp add ayrshare --transport http \
  https://api.ayrshare.com/mcp \
  --header "Authorization: Bearer YOUR_API_KEY"
```

Add `--scope local` to limit it to the current project. The key is stored permanently in Claude Code's config; run once and you're done. Unlike the plugin's settings, this keeps the key as plain text in Claude Code's config file, and the command itself can show up in shell history.

## Option 3: Install without a dialog (CI / headless)

On Claude Code 2.1.285 or later, install the plugin, then pass the values in a JSON file on standard input, so the key never appears on a command line:

```bash
claude plugin marketplace add ayrshare/ayrshare-social-media-api-claude-plugin
claude plugin install ayrshare@ayrshare
claude plugin configure ayrshare@ayrshare --values-stdin < values.json
```

`values.json` holds a JSON object such as `{"api_key": "<your Ayrshare API key>"}`. Have your CI system write it from its secret store as a file only the job can read, and delete it once the command has run. Saved values stay in that Claude Code configuration between runs, and sending an empty value does not clear one. On a shared or reused runner, export `CLAUDE_CONFIG_DIR` as a fresh folder before the commands above, so a Profile-Key saved by an earlier job is never reused; the job then needs its own Claude Code sign-in. When the job ends, run `claude plugin uninstall ayrshare@ayrshare`, which removes the saved values, then delete the folder.

The keys are `api_key`, `profile_key`, `x_client_id`, `x_client_secret`, and the deprecated `x_api_key` and `x_api_secret`; keys you leave out keep their saved values. Older Claude Code versions only take each setting as `--config KEY=VALUE` on `claude plugin install`. A value on the command line can show up in shell history and in the process list, so use `--config` only on a machine nobody else uses.

## Optional configuration

The plugin's bundled `.mcp.json` sends these optional headers from settings that default to
empty, so you turn each feature on by filling in the setting with
`/plugin configure ayrshare@ayrshare`, then running `/reload-plugins`. Leave a setting empty and its header is sent empty,
which the server treats as "not provided" (no effect; the one exception is half of an X pair, which fails every call with `419`), so there is no manual
`.mcp.json` editing and nothing to undo on `claude plugin update`.

| Setting | Description |
|---|---|
| **Profile-Key** (`profile_key`) | Sets the `Profile-Key` header so the whole connection defaults to a specific client profile. For one-off or runtime profile selection, pass `profileKey` as a tool argument on a profile-scoped call instead; it takes precedence over the header and needs no restart. To go back to the primary profile, uninstall the plugin at every scope `claude plugin list` shows (saved values are deleted only when the last scope goes; the default is `--scope user`), reinstall it at the same scopes, and re-enter the API key and any X credentials. A `--scope project` uninstall edits the committed `.claude/settings.json`, so reinstall before committing. A blank field in the dialog, or an empty value sent with `--values-stdin`, keeps the saved value. See the auth model in SKILL.md. |
| **X Client ID** (`x_client_id`) + **X Client Secret** (`x_client_secret`) | Your X app's OAuth 2.0 pair, required for X/Twitter calls (posting, analytics, messages), unless you still use the deprecated API Key pair, under the BYO-key mandate (effective March 31, 2026). The Client ID is in the X Developer Console under Apps, your app, Keys & Tokens, OAuth 2.0 keys; X shows the full Client Secret only once, when the app's user authentication is set up. These map to the `X-Twitter-OAuth2-Client-Id` / `X-Twitter-OAuth2-Client-Secret` headers, on every X-targeting request, for all sub-profiles. |
| **X API Key** (`x_api_key`) + **X API Secret** (`x_api_secret`), deprecated | The older OAuth 1.0a pair (Consumer Key and Consumer Key Secret in the X Developer Console, under Keys & Tokens, OAuth 1.0 Keys), sent as the `X-Twitter-OAuth1-Api-Key` / `X-Twitter-OAuth1-Api-Secret` headers. Only for an X app created before December 1, 2026, for X accounts linked with this pair, until January 31, 2027, when X turns it off. To move to the Client ID pair without your users linking X again, see `/ayrshare:setup` or the README. |

To use X, fill in both values of at least one X pair: no X values → error `419` (`x_credentials_required`) on any X call; only one value of a pair → error `419` naming the missing value on every Ayrshare call, on any network, even when the other pair is complete. With both pairs filled in, an X account linked with the Client ID uses that pair, and an account still on the API Key pair keeps it and does not move. A linking URL uses the Client ID pair when it is set.

## Notes

- A **Business plan** key is required for the Profiles / multi-profile tools (`mcp__ayrshare__create_profile`, `mcp__ayrshare__list_profiles`, `mcp__ayrshare__generate_jwt_social_linking_url`). `generate_jwt_social_linking_url` mints a client's social-account linking URL for the target profile (set by the `profileKey` argument or the `Profile-Key` header; the argument wins) and additionally requires a provisioned social-linking domain (Business/Enterprise plans). Deleting profiles is done in the Ayrshare dashboard / REST API, not via an MCP tool.
- No account or key yet? Start a 28-day free trial of the Launch plan (see SKILL.md for the attributed signup link). Note the Launch trial does not include Profiles.
- Every change to the settings takes effect only after `/reload-plugins` or a restart. An empty API key shows up as missing Ayrshare tools, not as a 401/403.
