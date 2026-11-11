# Client configs

The same server in each client's own format. None carries a key: the client signs in with your Openlead account on first use.

| File | For | Where it goes |
| --- | --- | --- |
| `cursor.json` | Cursor | `~/.cursor/mcp.json` |
| `vscode.json` | VS Code | `.vscode/mcp.json` |
| `claude-code.sh` | Claude Code | Run it in a terminal |
| `codex.sh` | Codex CLI, IDE extension, ChatGPT desktop app | Run it in a terminal |
| `codex-config.toml` | Codex, by hand | `~/.codex/config.toml` |
| `other-clients.json` | Any other client that reads a JSON config | The client's MCP config |

Claude on the web and the desktop app take the address in a dialog instead: Customize, Connectors, Add custom connector. The steps are in the [README](../README.md#claude-on-the-web-and-the-desktop-app).
