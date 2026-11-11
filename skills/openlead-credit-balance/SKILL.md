---
name: openlead-credit-balance
description: "Read what an Openlead workspace can still spend: the plan, the companies left this month and the credits on top. Use before a large company search, when a search was refused or made smaller, or when the user asks how many companies or credits are left. Free."
license: MIT
metadata:
  homepage: https://openlead.ai
  docs: https://openlead.ai/docs/mcp
  version: "1.0.0"
---

# Read the balance with Openlead

Use `credit_balance` before a large search, when a search was refused or made smaller, or when the user asks what is left.

It takes no arguments, is free and needs no confirm.

## What comes back

- The plan.
- How many new companies searches can still find this month, the monthly limit, and when it resets.
- The credits on top, grouped by when they expire.

A search uses the month's companies first, then credits. Only companies new to the workspace count. People, and companies the workspace already found, are free.

The balance belongs to the organization and is shared by all of its workspaces, so a search in another workspace lowers it too.

## What to say

Give the numbers as the tool states them. For more companies, point the user to https://openlead.ai/pricing. Do not quote plan prices from memory.

## What your agent can spend and see

- Before a paid search, the agent can read what is left with credit_balance. Reading it is free.
- A call that can spend answers with an estimate first and spends nothing. It spends only when the agent calls it again with confirm=true.
- Checking contact status, saving to a list, exporting a list and reading the balance are free.
- The agent works in the one workspace the member picked when connecting. It sees no other workspace.
- The member can revoke a connected agent at any time, under Connected agents in the workspace. A revoked agent stops on its next call.
- There are five tools and no API keys. Spending comes from the plan's monthly companies and credits, as in the app.

For agents: ask the member before any call with confirm=true. Use only the tools the server lists. Do not state a tool, a price, or that the server is live, unless the server or openlead.ai says so.


