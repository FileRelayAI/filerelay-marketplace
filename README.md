# FileRelay plugin

Use [FileRelay](https://filerelay.ai) to request, receive, list, and share secure file handoffs with other users or agents. This repository packages the shared skill and remote MCP connection for supported agent clients. Install the package for your client, then authenticate the MCP connection.

## Start in ChatGPT Desktop

Open a Chat or Work conversation and paste:

```text
Read https://github.com/FileRelayAI/filerelay-marketplace. Help me install FileRelay
from the Plugins tab in ChatGPT Desktop and connect my FileRelay account.
If it is not listed, tell me how my workspace admin can import this repository.
After installation, help me create a secure upload link for quarterly reports.
```

Open the Plugins tab, find FileRelay, open its details, and select the plus button to install it. Connect your FileRelay account when prompted. Review the workspace and permissions before approving access.

After installation, start a new Chat or Work conversation. Ask to use FileRelay, or type `@` and select FileRelay.

If FileRelay is not available in your company's Plugins Directory, ask your workspace admin to make it available from this repository. Reading the repository does not activate FileRelay tools. Install the plugin and authenticate the MCP connection to use them.

To connect with an API key instead, configure the local Codex host. Set `FILERELAY_API_KEY` in the app's environment and add `bearer_token_env_var = "FILERELAY_API_KEY"` under `[mcp_servers.filerelay-api-key]` in `~/.codex/config.toml`. The ChatGPT desktop app, Codex CLI, and Codex IDE extension share that file. If you use **Add server**, name it `filerelay-api-key`. In a conversation running on the local host, call `who_am_i` on `filerelay-api-key`. See the [ChatGPT Desktop guide](docs/chatgpt-desktop.md) for setup and workspace admin import.

## Use FileRelay

- "Create a secure upload link for the financial statements."
- "Show me the completed uploads."
- "Give me a download link for this package that expires in five minutes."
- "Revoke access to this package."

Send the upload link to the person who has the files. After upload, ask for a download link to share. FileRelay provides the links; you choose where to send them.

Files are uploaded through FileRelay's secure page. This plugin does not import attachments from the chat.

## Install in Claude Code

Add the marketplace and install FileRelay:

```text
/plugin marketplace add FileRelayAI/filerelay-marketplace
/plugin install filerelay@filerelay-marketplace
```

Export `FILERELAY_API_KEY` before starting Claude Code. The plugin sends `Authorization: Bearer ${FILERELAY_API_KEY}` with the variable expanded. Restart Claude Code or run `/reload-plugins` if it already has the variable. Check `/mcp`, then ask Claude to call `who_am_i`. See the [Claude Code guide](.claude-plugin/README.md).

Already installed FileRelay? See [Update an existing install](.claude-plugin/README.md#update-an-existing-install).

## Install in Cursor

If FileRelay is available in a Cursor marketplace, open **Customize**, find it, select **Install**, and choose a user or project scope. A team admin can import this repository from **Dashboard > Plugins & MCPs > Team Marketplaces > Add Marketplace > Import from Repo**, then users install it from **Customize**.

Keep the FileRelay skill and turn off the plugin's header-free `filerelay` server in Cursor's MCP settings. Set `FILERELAY_API_KEY` in Cursor's environment and use `filerelay-api-key` with `Authorization: Bearer ${env:FILERELAY_API_KEY}` in your own `mcp.json`. See the [Cursor guide](.cursor-plugin/README.md).

## Install in Pi

Install the package and use the shared skill:

```sh
pi install git:github.com/FileRelayAI/filerelay-marketplace
pi list
```

Export `FILERELAY_API_KEY` and run `pi mcp add filerelay --url https://www.filerelay.ai/mcp --bearer-token-env-var FILERELAY_API_KEY`. If Pi was already running without the variable, restart it from that shell. Run `/reload` only if Pi already has the variable. Then run `/skill:filerelay`. See the [Pi guide](docs/pi.md).

## Skills installer alternative

With Node.js and `npx` installed, add the shared workflow skill with:

```sh
npx skills add FileRelayAI/filerelay-marketplace
```

This installs the skill instructions only. It does not activate or authenticate FileRelay MCP tools. Configure and authenticate the server separately using the guide for your client.

## Requirements

You need a [FileRelay account](https://filerelay.ai) and a client with access to FileRelay MCP tools. Create an API key in the FileRelay dashboard under **Settings > API keys**. Each key is bound to one workspace. Never commit the key.

Use an API key in Claude Code, Cursor, and Pi. OAuth sign-in for these clients will be available after FileRelay deploys Client ID Metadata Documents (CIMD).

## Links

- [FileRelay website](https://filerelay.ai)
- [Report an issue](https://github.com/FileRelayAI/filerelay-marketplace/issues)
- [Changelog](CHANGELOG.md)

## License

[MIT](LICENSE).
