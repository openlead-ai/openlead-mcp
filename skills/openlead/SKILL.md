---
name: openlead
description: "Find B2B leads with Openlead, the lead generation and prospecting MCP server: companies that fit an ideal customer profile or look like your customers, the decision makers at each, a check of who was already contacted, and lists saved or exported as CSV. Use when the user asks to 'find B2B leads', 'find prospects' or 'find companies to sell to', or asks what Openlead can do, and no more specific Openlead skill fits. Paid searches ask for a confirm first."
license: MIT
metadata:
  homepage: https://openlead.ai
  docs: https://openlead.ai/docs/mcp
  version: "1.0.0"
---

# Openlead

Openlead finds companies that fit a description of the user's ideal customer, or companies like a website's customers, and the right people at each. Searches read the live web and keep the page each company was found on. Results are saved to the user's Openlead workspace at https://openlead.ai.

## Pick the skill for the job

| The user wants | Skill |
| --- | --- |
| A lead list from a description of who they sell to | `openlead-build-lead-list` |
| Companies like their customers, or like a website's customers | `openlead-lookalike-companies` |
| Who to contact at companies: founders, heads of sales, a title they name | `openlead-find-decision-makers` |
| Who was already contacted or exported, before outreach | `openlead-check-before-outreach` |
| Leads kept in a list, or a CSV file | `openlead-save-and-export` |
| What is left to spend, or what a search would use | `openlead-balance-and-costs` |
| Openlead connected, or sign-in fixed | `openlead-setup` |

## When not to use it

- The Openlead tools are not in your tool list. Then the server is not connected, or not live yet. Say so, and point to https://openlead.ai/try, where anyone can preview 10 companies without an account. Do not act as if you ran a search.
- The user wants an email written or sent, a CRM updated, or someone's email address or phone number. Openlead does none of these.
- The user wants an API key. There are none: agents sign in with an Openlead account.

## What Openlead does not do

It does not send emails, sync a CRM, or return email addresses or phone numbers. It does not read the user's inbox or CRM either: contact status is only what Openlead records.

## What your agent can spend and see

- Before a paid search, the agent can read what is left with credit_balance and what the search would use with estimate_company_search. Both are free.
- The tools that can spend, search_companies and unlock_people, spend nothing unless the agent calls them with confirm=true. Without it they answer with what the call would use.
- Estimating or reading a search, listing and finding people, checking contact status, saving to a list, exporting a list and reading the balance are free.
- The agent works in the one workspace the member picked when connecting. It sees no other workspace.
- The member can revoke a connected agent at any time, under Connected agents in the workspace. A revoked agent stops on its next call.
- There are ten tools and no API keys. Spending comes from the plan's monthly companies and credits, as in the app.

For agents: ask the member before any call with confirm=true. Use only the tools the server lists. Do not state a tool, a price, or that the server is live, unless the server or openlead.ai says so.

## Connect

The address is `https://mcp.openlead.ai`, over Streamable HTTP. The client signs in with the user's Openlead account: an emailed six-digit code or sign-in link, then one workspace to pick. Setup per client is at https://openlead.ai/docs/mcp, and in `openlead-setup`.

## The tools

Read each tool's own description before you call it. It is the source of truth for arguments and cost. There are ten, in five groups.

### The balance

- `credit_balance` (free): the plan, the companies left this month, and the credits on top. Call it before a large search, or when the user asks what is left. The balance belongs to the organization and is shared by its workspaces.

### Companies

- `estimate_company_search` (free): what a search would find and use, from the same description, filters and size. It runs nothing.
- `search_companies` (paid, confirm first): finds companies that match a description in plain words, or companies like a website's customers. Optional filters: industry, company size, location, tech stack, other. It runs only with `confirm=true`; without it, it answers with what the search would use and spends nothing.
- `get_company_search` (free): a long search hands back a `search_id` with the companies found so far. Pass that `search_id` here to read its progress or result.

### People

- `list_people` (free): the people the workspace already has at companies it found, with name, title and company. Pass the company ids that `search_companies` returned.
- `find_people` (free): looks people up at those companies by title, seniority, department or location. It needs at least one filter.
- `unlock_people` (asks for a confirm): a person's profile URL and location. Without `confirm` it says what unlocking would cost and unlocks nothing. Ask the user, then call it again with `confirm=true`.

### Contact status

- `check_contact_status` (free): who the workspace has already contacted or exported, and when. Call it before you suggest outreach, so nobody is contacted twice.

### Lists

- `save_to_list` (free): saves companies or people to a new or existing list.
- `export_list` (free): returns a download link for a list as a CSV file. Give the link to the user. Downloading the file records the people in it as Exported.

## A good order

1. `credit_balance`, so you know what is left.
2. `estimate_company_search`, tell the user the estimate, then `search_companies` with `confirm=true`.
3. `list_people` or `find_people` for the companies that matter.
4. `check_contact_status` before outreach.
5. `save_to_list` when the user wants to keep the set, `export_list` when they want a file.

## Do not invent

- Tools. There are ten. If the user asks for something else, say Openlead does not do it.
- Prices. Read costs from the tool descriptions and from `credit_balance`. Plans are at https://openlead.ai/pricing.
- Results. If a call fails or is refused, say what the server said.
- The spelling is Openlead, one word, lower-case l.
