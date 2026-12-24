# Changelog

## 0.5.0

- You can now connect by signing in with your Ayrshare account, so there is no API key to copy. After you install the plugin, run `/mcp`, select **plugin:ayrshare:ayrshare** and choose **Authenticate**.
- The API key is now optional. Use one where nobody can sign in, such as a CI machine.
- When you sign in, you pick the client profile that calls act on by default. You can still ask for another profile at any time, without its Profile-Key.
- Ask "which Ayrshare account am I connected to?" to see your account and default profile.
- `/ayrshare:setup`, the skills and the agents now cover signing in.

**Check this if** you use version 0.3.0 or 0.4.0 with an API key: your saved key and settings keep working, and there is nothing to enter again. If you sign in as well, the sign-in is used instead of the key.

**Check this if** you are updating from version 0.2.2 or earlier, including from Claude's plugin directory: sign in once after the update, or enter your API key in the plugin's settings. Until you do, the Ayrshare tools don't load. If you use X, enter your X values too. This version needs Claude Code 2.1.119 or later.

**Check this if** you use X/Twitter: signing in doesn't add your X app's keys. Keep your **X Client ID** and **X Client Secret** filled in with `/plugin configure ayrshare@ayrshare`. Save them before you sign in: changing any of the plugin's settings later ends your sign-in, so you sign in again.

To update, run `claude plugin marketplace update ayrshare`, then `claude plugin update ayrshare@ayrshare`, and restart Claude Code. If you added the plugin from Claude's plugin directory (`ayrshare@synced`), Claude Code picks up the new version the next time it starts.

## 0.4.0

- The plugin's settings now ask for your X app's OAuth 2.0 pair, the **X Client ID** and **X Client Secret**. The plugin sends them in the `X-Twitter-OAuth2-Client-Id` and `X-Twitter-OAuth2-Client-Secret` headers. X apps created on or after December 1, 2026 can post only with this pair.
- The settings called X Consumer Key and X Consumer Secret are now **X API Key** and **X API Secret**, marked deprecated. Values you saved there keep working: X accepts this pair until March 31, 2027, for X accounts linked with it.
- `/ayrshare:setup` and the README explain both pairs, and how to move from the API Key pair to the Client ID pair without your users linking X again.
- The profiles skill and the profile-manager agent now describe linking URLs as they work today: the token is an opaque link session, not a JWT, and `POST /profiles/link-sessions` is the recommended REST endpoint (`POST /profiles/generateJWT` is deprecated but still works).

**Check this if** you use X with the old pair (formerly X Consumer Key and X Consumer Secret): it stops working on March 31, 2027, and filling in the new fields alone doesn't move your X accounts off it. Follow *Move from the X API Key pair to the X Client ID pair* in the README, or run `/ayrshare:setup`. If you typed your Client ID into the old fields, read that section first, and don't rotate the Client Secret.

To update, run `claude plugin marketplace update ayrshare`, then `claude plugin update ayrshare@ayrshare`, and restart Claude Code.

## 0.3.0

- You now enter your Ayrshare API key in the plugin's own settings dialog, where Claude Code masks it and keeps it in your system's secure credential store. The optional Profile-Key and X Consumer Key and Secret are settings in the same dialog.
- The plugin no longer uses environment variables.
- `/ayrshare:setup` now walks you through the settings dialog and no longer asks you to paste a key into the chat.
- The plugin now has an icon and links to the Ayrshare privacy policy, terms, documentation and support pages.

**Check this if** you set up the plugin with version 0.2.2 or earlier: after updating, run `/plugin configure ayrshare@ayrshare` in Claude Code (or `/plugin configure ayrshare@synced` if you added the plugin from Claude's plugin directory on claude.ai) and enter your API key (and any optional values you used), then run `/reload-plugins` or restart Claude Code. Until you do, the Ayrshare tools do not load. This version needs Claude Code 2.1.119 or later. You can then delete the old variables from your `settings.json` or shell profile. The settings are one set per user, shared by every project: a project that used its own API key now needs the plugin disabled there and the server added directly (see *MCP only* in the README).

To update, run `claude plugin marketplace update ayrshare`, then `claude plugin update ayrshare@ayrshare`, and restart Claude Code.

## 0.2.2

- The confirmation prompt now appears when the server comes from this plugin. Earlier versions did not show it. It now also covers `update_ad`, `boost_post`, `register_webhook`, and `unregister_webhook`.
- The `insights-analyst` agent now starts when the server comes from this plugin.

To update, run `claude plugin marketplace update ayrshare`, then `claude plugin update ayrshare@ayrshare`, and restart Claude Code.
