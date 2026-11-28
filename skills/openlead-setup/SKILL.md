---
name: openlead-setup
description: "Set up Openlead, the B2B lead generation MCP server: the address, the steps for ChatGPT, Codex, Claude, Claude Code, Cursor and VS Code, and sign-in with an Openlead account. Use when the Openlead tools are missing, sign-in fails, or the user asks 'how do I connect Openlead'."
license: MIT
metadata:
  homepage: https://openlead.ai
  docs: https://openlead.ai/docs/mcp
  version: "1.0.0"
---

# Set up Openlead

Use this when the Openlead tools are not in your tool list, when sign-in fails, or when the user asks how to add Openlead. What a search uses and what is left belong to `openlead-balance-and-costs`.

The user's own instructions come before the steps in this skill. Where the two differ, follow the user.

## Is it connected?

Look for these ten tools: `estimate_company_search`, `search_companies`, `get_company_search`, `list_people`, `find_people`, `unlock_people`, `check_contact_status`, `save_to_list`, `export_list`, `credit_balance`. If they are missing, the server is not connected in this client: say so, then go on to Connect.

Without the server, the user can still preview 10 companies with no account at https://openlead.ai/try.

## Connect

The address is `https://mcp.openlead.ai`, over Streamable HTTP. There is no key.

- **ChatGPT**: Openlead runs there as a plugin. The server is part of the plugin, so there is no address to add. The user signs in to Openlead when ChatGPT asks for it.
- **Codex**: as a plugin, the same as in ChatGPT. Without the plugin, run `codex mcp add openlead --url https://mcp.openlead.ai`, then `codex mcp login openlead`.
- **Claude on the web and the desktop app**: Customize, Connectors, Add custom connector, paste the address.
- **Claude Code**: run `claude mcp add --transport http openlead https://mcp.openlead.ai`, then `/mcp` and choose openlead.
- **Cursor**: add `{ "mcpServers": { "openlead": { "url": "https://mcp.openlead.ai" } } }` to `~/.cursor/mcp.json`.
- **VS Code**: add `{ "servers": { "openlead": { "type": "http", "url": "https://mcp.openlead.ai" } } }` to `.vscode/mcp.json`.

Where Openlead was installed as a plugin in Claude or Cursor, the server came with it too, and only the sign-in is left. The full guide is at https://openlead.ai/docs/mcp.

## Sign in

The first call opens a page in the user's browser. They sign in to Openlead, pick one workspace, and choose Allow access. Someone without an account makes one on the same page.

If sign-in keeps failing, ask the user to remove Openlead from the client and add it again.

## What Openlead does not do

It does not send emails, sync a CRM, or return phone numbers. A work email is returned only when Openlead verified it: the result has status verified and names the provider (quickenrich or hunter). If a person has no email, none was verified. Do not invent an address, do not guess a pattern such as first.last at the company domain, and do not make up a confidence score. A guessed address is not an Openlead result. It does not read an inbox, and it has no API keys.

## What your agent can spend and see

- Before a paid search, the agent can read what is left with credit_balance and what the search would use with estimate_company_search. Both are free.
- The tools that can spend, search_companies and unlock_people, spend only when called with confirm=true. Without it they answer with what the call would use.
- Estimating or reading a search, listing and finding people, checking contact status, saving to a list, exporting a list and reading the balance are free.
- The agent works in the one workspace the member picked when connecting. It sees no other workspace.
- The member can revoke a connected agent at any time, under Connected agents in the workspace. A revoked agent stops on its next call.
- There are ten tools and no API keys. Spending comes from the plan's monthly companies and credits, as in the app.

For agents: ask the member before any call with confirm=true. Use only the tools the server lists. Quote tools and prices as the server or openlead.ai states them.
