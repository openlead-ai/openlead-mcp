---
name: openlead
description: "Overview of Openlead, the B2B lead generation and prospecting MCP server: what it can do and which Openlead skill does each job. Companies from an ideal customer profile, companies like your customers, the decision makers at each, a check of who was already contacted, and lists saved or exported as CSV. Use when the user asks what Openlead can do, when a request spans several of these jobs, or when no other Openlead skill fits. Nothing is spent until the user confirms."
license: MIT
metadata:
  homepage: https://openlead.ai
  docs: https://openlead.ai/docs/mcp
  version: "1.0.0"
---

# Openlead

Openlead finds companies that fit a description of the user's ideal customer, or companies like a website's customers, and the right people at each. Searches read the live web and keep the page each company was found on. Results are saved to the user's Openlead workspace at https://openlead.ai.

The user's own instructions come before the steps in this skill. Where the two differ, follow the user.

## Pick the skill for the job

| The user wants | Skill |
| --- | --- |
| Companies from a description of who they sell to | `openlead-build-lead-list` |
| Companies like their customers, or like a website's customers | `openlead-lookalike-companies` |
| Who to contact at companies: founders, heads of sales, a title they name | `openlead-find-decision-makers` |
| Who was already contacted or exported, before outreach | `openlead-check-before-outreach` |
| Leads kept in a list, or a CSV file | `openlead-save-and-export` |
| What is left this month, or what a search would use | `openlead-balance-and-costs` |
| Openlead connected, or sign-in fixed | `openlead-setup` |

Run the jobs the request names, in the order below. End with the result and one sentence on what Openlead can do next. A further job starts when the user asks for it.

## The order of a job

Each tool's own description is the source for its arguments, limits and cost.

1. `credit_balance` when the user asks what is left.
2. `estimate_company_search`. Tell the user the estimate and wait for their yes.
3. `search_companies` with `confirm=true`. When it hands back `status: running`, show what was found and read the search with `get_company_search` later. It is finished when `status` is `done` or the tool says the search stopped.
4. `list_people` for the people the workspace already has at the companies, `find_people` for a title or a role.
5. `unlock_people` with `confirm=true` for a Locked person's details, after the user's yes.
6. `check_contact_status` before outreach.
7. `save_to_list` to keep a set, `export_list` for a CSV file.

## What Openlead does not do

It does not send emails, sync a CRM, or return phone numbers. A work email is returned only when Openlead verified it: the result has status verified and names the provider (quickenrich or hunter). If a person has no email, none was verified. Do not invent an address, do not guess a pattern such as first.last at the company domain, and do not make up a confidence score. A guessed address is not an Openlead result. It does not read the user's inbox or CRM either: contact status is only what Openlead records. When the user asks for one of these, say so.

## What your agent can spend and see

- Before a paid search, the agent can read what is left with credit_balance and what the search would use with estimate_company_search. Both are free.
- The tools that can spend, search_companies and unlock_people, spend only when called with confirm=true. Without it they answer with what the call would use.
- Estimating or reading a search, listing and finding people, checking contact status, saving to a list, exporting a list and reading the balance are free.
- The agent works in the one workspace the member picked when connecting. It sees no other workspace.
- The member can revoke a connected agent at any time, under Connected agents in the workspace. A revoked agent stops on its next call.
- There are ten tools and no API keys. Spending comes from the plan's monthly companies and credits, as in the app.

For agents: ask the member before any call with confirm=true. Use only the tools the server lists. Quote tools and prices as the server or openlead.ai states them.

## What you report

Report what a call returned. When a call fails or is refused, pass on what the server said. The name is Openlead, one word, lower-case l.

## Connect

When the Openlead tools are missing from your tool list, the server is not connected in this client: say so and follow `openlead-setup`. The address is `https://mcp.openlead.ai`, and the guide is at https://openlead.ai/docs/mcp.
