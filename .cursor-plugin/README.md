# FileRelay for Cursor

## Install from a team marketplace

A Cursor team admin can import this repository:

Team marketplace imports require a Cursor Teams or Enterprise workspace and administrator access.

1. Open **Dashboard > Plugins & MCPs**.
2. In **Team Marketplaces**, select **Add Marketplace**.
3. Select **Import from Repo** and enter `https://github.com/FileRelayAI/filerelay-marketplace`.
4. Review the repository and add the FileRelay plugin to the team marketplace.

The user then opens **Customize**, finds FileRelay, selects **Install**, and chooses a user or project scope.

## Install from a local clone

For a local checkout, clone the repository into Cursor's local plugin directory:

```sh
git clone https://github.com/FileRelayAI/filerelay-marketplace.git ~/.cursor/plugins/local/filerelay
```

Run **Developer: Reload Window**, then install or enable FileRelay from **Customize**. Local plugin loading can be restricted by administrator policy. The local directory must contain the checkout; do not replace it with an external symlink.

The repository's root `plugin.json`, `skills/`, and `mcp.json` are shared with other Agent Plugin clients. Installing the skill does not authenticate or activate the MCP server.

## Connect FileRelay

The plugin installs the FileRelay skill. Its MCP entry has no authentication header. Cursor does not expand environment variables in the plugin's `mcp.json` headers.

Create a key in the FileRelay dashboard under **Settings > API keys**. Set `FILERELAY_API_KEY` in your shell profile if you launch Cursor from a shell, or in the system environment available to the app. Restart Cursor so it can read the variable. Never put the key in this repository.

Add this entry to `~/.cursor/mcp.json` or your project's `.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "filerelay-api-key": {
      "url": "https://www.filerelay.ai/mcp",
      "headers": {
        "Authorization": "Bearer ${env:FILERELAY_API_KEY}"
      }
    }
  }
}
```

Use `filerelay-api-key` in Cursor's MCP settings so it is distinct from the plugin's `filerelay` entry. Ask the agent to call `who_am_i` on `filerelay-api-key` and confirm that it names the intended workspace.

Use Cursor's [plugin documentation](https://cursor.com/docs/plugins), [plugin reference](https://cursor.com/docs/reference/plugins), and [MCP configuration guide](https://cursor.com/docs/context/mcp#config-interpolation) for current client behavior.
