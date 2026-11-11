---
name: openlead-search-companies
description: "Find lookalike companies with Openlead from a website or a description of the customer: B2B prospects, companies like a site's customers, an ICP search with industry, size, location or tech stack. Use when the user wants new companies to sell to. The search asks for a confirm before it spends."
license: MIT
metadata:
  homepage: https://openlead.ai
  docs: https://openlead.ai/docs/mcp
  version: "1.0.0"
---

# Find companies with Openlead

Use `search_companies` when the user wants new companies to sell to: companies like their customers, companies like a website's customers, or companies that match a sentence.

## Steps

1. Read what is left with `credit_balance` if the user asks for many companies.
2. Call `search_companies` with `description`. A website works too, or "Find customers of example.com". Add `filters` when the user names an industry, a company size, a location or a tech stack. Set `size` when they name a number.
3. Do not pass `confirm` on the first call. The answer is an estimate: how many companies it would find and what it would use. Nothing is spent.
4. Tell the user the estimate and ask whether to run it.
5. Call again with the same arguments and `confirm=true`.

## What comes back

Each company has a one-sentence reason, the page it was found on, and up to 3 people with name, title and company. Give the user the reason and the source, not only the name.

## Long searches

A search still running after about 50 seconds hands back the companies found so far and a `search_id`. Call `search_companies` again with only that `search_id` to read its progress or result. Reading it back is free and needs no confirm.

## When it says no

- The balance is used up: the call is refused and says so. Tell the user; do not retry.
- The balance covers fewer companies than asked: the search is made smaller and says so. Pass that on.
- The description is too short: ask the user for a few more words, or a website.

## Next

`find_people` for the companies that matter, `check_contact_status` before outreach, `save_or_export_list` to keep them.

## What your agent can spend and see

- Before a paid search, the agent can read what is left with credit_balance. Reading it is free.
- A call that can spend answers with an estimate first and spends nothing. It spends only when the agent calls it again with confirm=true.
- Checking contact status, saving to a list, exporting a list and reading the balance are free.
- The agent works in the one workspace the member picked when connecting. It sees no other workspace.
- The member can revoke a connected agent at any time, under Connected agents in the workspace. A revoked agent stops on its next call.
- There are five tools and no API keys. Spending comes from the plan's monthly companies and credits, as in the app.

For agents: ask the member before any call with confirm=true. Use only the tools the server lists. Do not state a tool, a price, or that the server is live, unless the server or openlead.ai says so.


