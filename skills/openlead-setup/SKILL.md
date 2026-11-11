---
name: openlead-setup
description: "Connect the Openlead MCP server and explain how it works: the address, setup for Cursor, Claude Code, Claude and VS Code, sign-in by emailed code, what each tool costs, and what Openlead does not do. Use when the Openlead tools are missing, sign-in fails, or the user asks how to add Openlead or what it costs."
license: MIT
metadata:
  homepage: https://openlead.ai
  docs: https://openlead.ai/docs/mcp
  version: "1.0.0"
---

# Set up and explain Openlead

Use this when the Openlead tools are not in your tool list, when sign-in fails, or when the user asks how to add Openlead or what it costs.

## Is it connected?

Look for these five tools: `search_companies`, `find_people`, `check_contact_status`, `save_or_export_list`, `credit_balance`. If they are missing, the server is not connected in this client, or it is not live yet. Say which you can tell. Do not pretend to have searched.

Without the server, the user can still preview 5 companies with no account at https://openlead.ai/try.

## Connect

The address is `https://mcp.openlead.ai`, over Streamable HTTP. There is no key.

- **Cursor**: add `{ "mcpServers": { "openlead": { "url": "https://mcp.openlead.ai" } } }` to `~/.cursor/mcp.json`.
- **Claude Code**: run `claude mcp add --transport http openlead https://mcp.openlead.ai`, then `/mcp` and choose openlead.
- **Claude on the web and the desktop app**: Customize, Connectors, Add custom connector, paste the address.
- **VS Code**: add `{ "servers": { "openlead": { "type": "http", "url": "https://mcp.openlead.ai" } } }` to `.vscode/mcp.json`.

The full guide is at https://openlead.ai/docs/mcp.

## Sign in

The first call opens a page in the user's browser. They sign in with a six-digit code or a sign-in link Openlead emails them, pick one workspace, and choose Allow access. There is no password. A new account works the same way; the Free plan includes 50 companies a month with no card.

If sign-in keeps failing, ask the user to remove Openlead from the client and add it again.

## What it costs

Nothing on top of the plan. Searching uses the month's companies, then credits. Finding people is free. Checking contact status, saving, exporting and reading the balance are free. Plans are at https://openlead.ai/pricing.

## What Openlead does not do

- It does not send email, sync with a CRM, or read an inbox.
- It has no API keys.
- It gives no email addresses or phone numbers.

## What your agent can spend and see

- Before a paid search, the agent can read what is left with credit_balance. Reading it is free.
- A call that can spend answers with an estimate first and spends nothing. It spends only when the agent calls it again with confirm=true.
- Checking contact status, saving to a list, exporting a list and reading the balance are free.
- The agent works in the one workspace the member picked when connecting. It sees no other workspace.
- The member can revoke a connected agent at any time, under Connected agents in the workspace. A revoked agent stops on its next call.
- There are five tools and no API keys. Spending comes from the plan's monthly companies and credits, as in the app.

For agents: ask the member before any call with confirm=true. Use only the tools the server lists. Do not state a tool, a price, or that the server is live, unless the server or openlead.ai says so.


