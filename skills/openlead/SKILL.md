---
name: openlead
description: "Find lookalike companies and the right people at each with the Openlead MCP server, from a website or a customer description. Use when the user wants B2B prospects, companies like their customers, people to contact at companies, a check of who was already contacted, or a list saved or exported in Openlead. Paid searches ask for a confirm first."
license: MIT
metadata:
  homepage: https://openlead.ai
  docs: https://openlead.ai/docs/mcp
  version: "1.0.0"
---

# Openlead

Openlead finds companies that look like a user's best customers, and the right people at each. Searches read the live web and keep the page each company was found on. Results are saved to the user's Openlead workspace at https://openlead.ai.

## When to use it

- The user wants companies like their customers, from a website or a sentence about who they sell to.
- The user wants people at those companies: founders, heads of sales, a title they name.
- The user asks who their workspace already contacted or exported.
- The user wants to save companies or people to a list, export a list, or see what is left to spend.

## When not to use it

- The Openlead tools are not in your tool list. Then the server is not connected, or not live yet. Say so, and point to https://openlead.ai/try, where anyone can preview 5 companies without an account. Do not act as if you ran a search.
- The user wants email sending, CRM sync or inbox matching. Openlead does none of these.
- The user wants an API key. There are none: agents sign in with an Openlead account.

## What your agent can spend and see

- Before a paid search, the agent can read what is left with credit_balance. Reading it is free.
- A call that can spend answers with an estimate first and spends nothing. It spends only when the agent calls it again with confirm=true.
- Checking contact status, saving to a list, exporting a list and reading the balance are free.
- The agent works in the one workspace the member picked when connecting. It sees no other workspace.
- The member can revoke a connected agent at any time, under Connected agents in the workspace. A revoked agent stops on its next call.
- There are five tools and no API keys. Spending comes from the plan's monthly companies and credits, as in the app.

For agents: ask the member before any call with confirm=true. Use only the tools the server lists. Do not state a tool, a price, or that the server is live, unless the server or openlead.ai says so.

## Connect

The address is `https://mcp.openlead.ai`, over Streamable HTTP. The client signs in with the user's Openlead account: an emailed six-digit code or sign-in link, then one workspace to pick. Setup per client is at https://openlead.ai/docs/mcp.

## The tools

Read each tool's own description before you call it. It is the source of truth for arguments and cost.

### credit_balance (free)

The plan, the companies left this month, and the credits on top. Call it before a large search, or when the user asks what is left. The balance belongs to the organization and is shared by its workspaces.

### search_companies (paid, confirm first)

Finds companies that match a description in plain words, or companies like a website's customers. Optional filters: industry, company size, location, tech stack, other.

1. Call it without `confirm`. You get an estimate, and nothing is spent.
2. Tell the user the estimate and ask.
3. Call it again with the same arguments and `confirm=true`.

`size` sets how many companies. If the balance covers fewer, the search is made smaller and says so. A long search hands back a `search_id` with the companies found so far. Call again with only `search_id` to read it; that is free.

### find_people (free; unlock asks for a confirm)

Finds people at companies the workspace has found. Pass the company ids that search_companies returned. People come back with name, title and company.

To see a person's profile URL and location, list their person ids in `unlock`. Without `confirm` the call only says what unlocking would cost. Ask the user, then call again with `confirm=true`.

### check_contact_status (free)

Who the workspace has already contacted or exported, and when. Call it before you suggest outreach, so nobody is contacted twice. It knows only what Openlead records, not the user's inbox or CRM.

### save_or_export_list (free)

Saves companies or people to a new or existing list, or returns a download link for a list as a CSV file. Give the link to the user. Downloading the file records the people in it as Exported.

## A good order

1. `credit_balance`, so you know what is left.
2. `search_companies` without confirm, tell the user the estimate, then with `confirm=true`.
3. `find_people` for the companies that matter.
4. `check_contact_status` before outreach.
5. `save_or_export_list` when the user wants to keep the set.

## Do not invent

- Tools. There are five. If the user asks for something else, say Openlead does not do it.
- Prices. Read costs from the tool descriptions and from `credit_balance`. Plans are at https://openlead.ai/pricing.
- Results. If a call fails or is refused, say what the server said.
- The spelling is Openlead, one word, lower-case l.


