# Install Openlead in Cline

Openlead is a hosted remote MCP server. Do not clone, build or run a local server. No dependencies, API keys or environment variables are needed.

1. Open the Cline panel, choose the MCP Servers icon, open the Configure tab, and choose Configure MCP Servers.
2. Add the following openlead entry to the existing mcpServers object. Keep all other servers.

```json
{
  "mcpServers": {
    "openlead": {
      "type": "streamableHttp",
      "url": "https://mcp.openlead.ai",
      "disabled": false,
      "autoApprove": []
    }
  }
}
```

The settings file is ~/.cline/data/settings/cline_mcp_settings.json for Cline CLI. In the IDE, open it through Configure MCP Servers rather than guessing its location.

Alternatively, open MCP Servers, choose Remote Servers, enter openlead as the name and https://mcp.openlead.ai as the URL, and choose Streamable HTTP.

3. Ask the user to sign in to Openlead in the browser, choose one workspace, and allow access. Never ask the user for a password or token in chat. In Cline CLI, the user can run "cline mcp" and choose Authorize OAuth.
4. Check that Openlead is connected and its tools are listed. To verify the account without spending anything, ask the user for permission and call credit_balance.
5. Always ask the user before calling search_companies or unlock_people with confirm=true.

Setup guide: https://openlead.ai/docs/mcp
