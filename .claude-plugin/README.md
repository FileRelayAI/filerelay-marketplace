# FileRelay for Claude Code

## Install

In Claude Code, add the marketplace and install the plugin:

```text
/plugin marketplace add FileRelayAI/filerelay-marketplace
/plugin install filerelay@filerelay-marketplace
```

## Connect FileRelay

Create a key in the FileRelay dashboard under **Settings > API keys** in the workspace you want to use. In Bash or Zsh, run the following in the shell that launches Claude Code. Paste the key when `read` waits for input and press Enter. The key will not appear on screen.

```sh
read -r -s FILERELAY_API_KEY
export FILERELAY_API_KEY
```

To keep the variable set for new shells, configure your shell profile to load the key from your secret manager and export `FILERELAY_API_KEY`. Never put the key in this repository.

The plugin provides the skill and sends `Authorization: Bearer ${FILERELAY_API_KEY}` with the variable expanded. Restart Claude Code from the shell with the exported variable. If Claude Code already inherited the variable, run `/reload-plugins` instead.

Open `/mcp` and check that `plugin:filerelay:filerelay` is connected. Ask Claude to call `who_am_i` and confirm that it names the intended workspace.

If `FILERELAY_API_KEY` is unset and no default is configured, Claude Code warns in `claude mcp list` and `/mcp`, naming the variable, but still loads the server with the literal `${FILERELAY_API_KEY}` text. FileRelay returns `401`, and Claude Code reports a failed connection.

FileRelay uses upload and download links for handoffs. It does not import chat attachments directly. See the [Claude Code plugin documentation](https://code.claude.com/docs/en/plugins) and [marketplace documentation](https://code.claude.com/docs/en/plugin-marketplaces).
