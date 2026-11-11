# Openlead MCP

B2B prospecting and lead generation in your agent.

[Openlead](https://openlead.ai) finds your next customers from a description in plain words. Describe your ideal customer or paste a website and get matching companies, each with a one-sentence reason and the page it was found on, plus the right people at each. Check who was already contacted, save lists and export them as CSV. Results land in your Openlead workspace.

This repo is the install surface for AI agents: the address of the remote MCP server, configs for common clients, agent skills, and the registry manifest. The Openlead app itself is not in this repo.

> **Status: live.** Add the address below to your MCP client and sign in with your Openlead account. Service status: [status.openlead.ai](https://status.openlead.ai)

## The address

```text
https://mcp.openlead.ai
```

One remote server over Streamable HTTP. There is no key to paste: your client signs in with your Openlead account (OAuth) the first time it connects.

## What it does

Five tools, working in one of your workspaces the way you do in the app:

| Tool | What it does | Cost |
| --- | --- | --- |
| `search_companies` | Finds companies that match a description in plain words, or companies like a website's customers. Optional filters: industry, company size, location, tech stack. Each company comes with a one-sentence reason, its source page and up to 3 people. | Each company new to the workspace uses one of the month's companies, then one credit. Asks for a confirm first. |
| `find_people` | Finds people at companies the workspace has found, by title, seniority, department or location. People come back with name, title and company. | Free. Unlocking a person's profile URL and location asks for a confirm and is free for now. |
| `check_contact_status` | Says who the workspace has already contacted or exported, and when. | Free |
| `save_or_export_list` | Saves companies or people to a list, or gives a download link for a list as a CSV file. | Free |
| `credit_balance` | Reads the plan, the companies left this month and the credits on top. | Free |

A search finds 25 companies unless the agent asks for more, up to 500 or what the balance covers, whichever is less.

## What your agent can spend and see

- Before a paid search, the agent can read what is left with credit_balance. Reading it is free.
- A call that can spend answers with an estimate first and spends nothing. It spends only when the agent calls it again with confirm=true.
- Checking contact status, saving to a list, exporting a list and reading the balance are free.
- The agent works in the one workspace the member picked when connecting. It sees no other workspace.
- The member can revoke a connected agent at any time, under Connected agents in the workspace. A revoked agent stops on its next call.
- There are five tools and no API keys. Spending comes from the plan's monthly companies and credits, as in the app.

For agents: ask the member before any call with confirm=true. Use only the tools the server lists. Do not state a tool or a price unless the server or openlead.ai says so.

## Set it up

### Claude Code

```bash
claude mcp add --transport http openlead https://mcp.openlead.ai
```

Then type `/mcp` in Claude Code and choose openlead to sign in.

### Claude on the web and the desktop app

1. Open Customize, then Connectors.
2. Choose Add custom connector.
3. Paste https://mcp.openlead.ai and choose Add.

On a Team or Enterprise plan, an owner adds the connector under Organization settings first.

### Cursor

Put this in `~/.cursor/mcp.json`, or use the Add to Cursor button on [openlead.ai/mcp](https://openlead.ai/mcp):

```json
{
  "mcpServers": {
    "openlead": { "url": "https://mcp.openlead.ai" }
  }
}
```

### VS Code

Put this in `.vscode/mcp.json`, or use the Add to VS Code button on [openlead.ai/mcp](https://openlead.ai/mcp):

```json
{
  "servers": {
    "openlead": { "type": "http", "url": "https://mcp.openlead.ai" }
  }
}
```

### Codex

The Codex CLI, the IDE extension and the ChatGPT desktop app share one config. Add the server and sign in:

```bash
codex mcp add openlead --url https://mcp.openlead.ai
codex mcp login openlead
```

Or put this in `~/.codex/config.toml` and run `codex mcp login openlead`:

```toml
[mcp_servers.openlead]
url = "https://mcp.openlead.ai"
```

### Other clients

Any client that speaks Streamable HTTP and signs in with OAuth can connect. Clients that read a JSON config take this one:

```json
{
  "mcpServers": {
    "openlead": { "type": "http", "url": "https://mcp.openlead.ai" }
  }
}
```

The same configs are in [`examples/`](./examples).

## Sign in

The first time your client calls Openlead, it opens a page in your browser:

1. Sign in with the six-digit code or the sign-in link Openlead emails you. There is no password.
2. Pick the one workspace this agent may use.
3. Choose Allow access. Your client finishes connecting by itself.

No account yet? Creating one is the same emailed code. The Free plan includes 50 companies a month with no card.

## What it costs

Nothing on top of your plan. Your agent spends the same monthly companies and credits as the app. The balance belongs to your organization and is shared by all of its workspaces.

| Plan | Companies a month | Paid monthly |
| --- | --- | --- |
| Free | 50 | $0 |
| Solo Founder | 300 | $35 |
| Early Stage | 1,500 | $149 |
| Large Scale Outreach | 10,000 | $699 |

Yearly prices and credit packs are on the [pricing page](https://openlead.ai/pricing).

## Limits

Each connected agent can make 30 calls a minute, with one search or people lookup running at a time. A search still running after about 50 seconds hands back the companies found so far and a `search_id`; reading it back is free.

## Agent skills

The skills tell an agent when to use Openlead, which tool to call for what, and what not to invent.

| Skill | Use it for |
| --- | --- |
| [`openlead`](./skills/openlead/SKILL.md) | The whole flow, from balance to saved list |
| [`openlead-search-companies`](./skills/openlead-search-companies/SKILL.md) | Lookalike companies from a website or a description |
| [`openlead-find-people`](./skills/openlead-find-people/SKILL.md) | The right people at companies you found |
| [`openlead-check-contact-status`](./skills/openlead-check-contact-status/SKILL.md) | Who was already contacted or exported |
| [`openlead-save-or-export`](./skills/openlead-save-or-export/SKILL.md) | Saving to a list, or a CSV file of a list |
| [`openlead-credit-balance`](./skills/openlead-credit-balance/SKILL.md) | What is left to spend |
| [`openlead-setup`](./skills/openlead-setup/SKILL.md) | Connecting, sign-in, costs, and what Openlead does not do |

```bash
npx skills add openlead-ai/openlead-mcp
```

## As a plugin

This repo is also a plugin: the server and the skills in one install.

- **Cursor** reads [`.cursor-plugin/plugin.json`](./.cursor-plugin/plugin.json), [`mcp.json`](./mcp.json) and `skills/`.
- **Claude Code** reads [`.claude-plugin/plugin.json`](./.claude-plugin/plugin.json), [`.mcp.json`](./.mcp.json) and `skills/`.
- Clients that follow the same layout read [`.mcp.json`](./.mcp.json) and `skills/`.

## MCP Registry

[`server.json`](./server.json) is the entry for the official MCP Registry, under the name `ai.openlead/openlead`.

## Example asks

- "Find 10 companies like the customers of timly.com in Germany. Tell me what it would cost before you run it."
- "Find B2B SaaS companies in Berlin that sell to small businesses, then the founders at each."
- "Which of these people has my workspace already contacted? Save the rest to a list called Berlin SaaS."
- "How many companies do we have left this month?"

## Not in the MCP server

- API keys. Agents sign in with an Openlead account.
- Sending email, CRM sync, or reading your inbox. Contact status is what Openlead records: people a member marked contacted, and people exported in a CSV file.

## Links

- Product: https://openlead.ai
- Try it without an account: https://openlead.ai/try
- Setup guide: https://openlead.ai/mcp
- Docs: https://openlead.ai/docs
- Pricing: https://openlead.ai/pricing
- Status: https://status.openlead.ai
- Privacy: https://openlead.ai/privacy
- Terms: https://openlead.ai/terms
- Contact: hello@openlead.ai

## License

MIT for what is in this repo: the README, the configs, the manifests and the skills. The Openlead product and its code are not part of it.
