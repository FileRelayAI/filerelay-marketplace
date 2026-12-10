# FileRelay for Claude Code

## Install

In Claude Code, add the marketplace and install the plugin:

```text
/plugin marketplace add FileRelayAI/filerelay-marketplace
/plugin install filerelay@filerelay-marketplace
```

## Update an existing install

Run `claude plugin marketplace update filerelay-marketplace` to refresh the listing. In a running session, use `/plugin marketplace update filerelay-marketplace` instead.

Run `claude plugin update filerelay@filerelay-marketplace`. In a running session, open `/plugin`, select the **Installed** tab, open FileRelay, and select **Update now**.

The new version loads in the next session. Export `FILERELAY_API_KEY` before launching Claude Code. If the running session already has the variable, run `/reload-plugins`. If a change to the plugin's MCP servers triggers a prompt-cache warning and leaves the reload pending, run `/reload-plugins --force`.

## Connect FileRelay

Create a key in the FileRelay dashboard under **Settings > API keys** in the workspace you want to use. In Bash or Zsh, run the following in the shell that launches Claude Code. Paste the key when `read` waits for input and press Enter. The key will not appear on screen.

```sh
read -r -s FILERELAY_API_KEY
export FILERELAY_API_KEY
```

To keep the variable set for new shells, configure your shell profile to load the key from your secret manager and export `FILERELAY_API_KEY`. Never put the key in this repository.

The plugin provides the skill and sends `Authorization: Bearer ${FILERELAY_API_KEY}` with the variable expanded. Restart Claude Code from the shell with the exported variable. If Claude Code already inherited the variable, run `/reload-plugins` instead.

Open `/mcp` and check that `plugin:filerelay:filerelay` is connected. Ask Claude to call `who_am_i` and confirm that it names the intended workspace.

If `FILERELAY_API_KEY` is unset, Claude Code sends the literal `${FILERELAY_API_KEY}` placeholder. `claude mcp list` and `claude mcp get` show `Server rejected the configured Authorization header (HTTP 401)` without naming the variable. In the shell that launches Claude Code, run `test -n "$FILERELAY_API_KEY" && echo set` to check it without printing the key.

FileRelay uses upload and download links for handoffs. It does not import chat attachments directly. See the [Claude Code plugin documentation](https://code.claude.com/docs/en/plugins) and [marketplace documentation](https://code.claude.com/docs/en/plugin-marketplaces).
