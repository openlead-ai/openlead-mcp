---
name: openlead-find-people
description: "Find the right people at companies with Openlead: founders, heads of sales, buyers by title, seniority, department or location, at companies the workspace already found. Use when the user asks who to talk to at a company or wants contacts for a company list. Unlocking a person's details asks for a confirm."
license: MIT
metadata:
  homepage: https://openlead.ai
  docs: https://openlead.ai/docs/mcp
  version: "1.0.0"
---

# Find people with Openlead

Use `find_people` when the user wants people at companies their workspace has already found: who to talk to, founders, a title they name.

## Steps

1. Pass `company_ids`: the company domains that `search_companies` returned. Up to 25 a call.
2. Add `filters` when the user names a title, a seniority, a department or a location. Without filters you get the people the workspace already has at each company.
3. People come back as Locked people: name, title and company. That is free and needs no confirm.

## Unlocking

A Locked person has no profile URL and no location. To see them, list the person ids in `unlock`.

1. Call without `confirm`. The answer says what unlocking would cost and unlocks nothing.
2. Tell the user and ask.
3. Call again with `confirm=true`.

Read the cost from the tool's answer. Do not state an unlock price from memory.

## What it will not do

- It does not look up a company the workspace has not found. Those come back as unknown. Run `search_companies` first.
- It returns at most 3 people per company.
- It does not give email addresses or phone numbers.

## Next

`check_contact_status` before the user reaches out, `save_or_export_list` to keep the people.

## What your agent can spend and see

- Before a paid search, the agent can read what is left with credit_balance. Reading it is free.
- A call that can spend answers with an estimate first and spends nothing. It spends only when the agent calls it again with confirm=true.
- Checking contact status, saving to a list, exporting a list and reading the balance are free.
- The agent works in the one workspace the member picked when connecting. It sees no other workspace.
- The member can revoke a connected agent at any time, under Connected agents in the workspace. A revoked agent stops on its next call.
- There are five tools and no API keys. Spending comes from the plan's monthly companies and credits, as in the app.

For agents: ask the member before any call with confirm=true. Use only the tools the server lists. Do not state a tool, a price, or that the server is live, unless the server or openlead.ai says so.


