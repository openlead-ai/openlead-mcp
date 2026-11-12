---
name: openlead-balance-and-costs
description: "Check what Openlead can still spend and what a search would cost: the plan, the companies left this month, the credits on top, and the estimate for one search. Use when the user asks 'how many credits do I have left', 'what will this search cost' or why a search was refused or made smaller, and before a large search. Free; reading the balance spends nothing."
license: MIT
metadata:
  homepage: https://openlead.ai
  docs: https://openlead.ai/docs/mcp
  version: "1.0.0"
---

# Balance and costs with Openlead

Two free tools answer what is left and what a search would use. Neither needs a confirm.

## What is left

Call `credit_balance`. It takes no arguments and answers with:

- The plan.
- How many new companies searches can still find this month, the monthly limit, and when it resets.
- The credits on top, grouped by when they expire.

The balance belongs to the organization and is shared by all of its workspaces, so a search in another workspace lowers it too.

## What one search would use

Call `estimate_company_search` with the same description, filters and size the search would get. It says how many companies the search would find, and how many of those would use this month's companies and then credits. It is the most the search could use: companies the workspace found before cost nothing.

## What uses the balance

- A company search: each company new to the workspace uses one of this month's companies, then one credit. A search the balance cannot cover is made smaller; one with nothing left is refused.
- Unlocking a person: read the cost from `unlock_people` called without `confirm`. Do not state an unlock price from memory.
- Everything else is free: estimating or reading a search, listing and finding people, checking contact status, saving and exporting.

## What to say

Give the numbers as the tools state them. For more companies, point the user to https://openlead.ai/pricing. Do not quote plan prices from memory.

## What Openlead does not do

It does not send emails, sync a CRM, or return email addresses or phone numbers.

## What your agent can spend and see

- Before a paid search, the agent can read what is left with credit_balance and what the search would use with estimate_company_search. Both are free.
- The tools that can spend, search_companies and unlock_people, spend nothing unless the agent calls them with confirm=true. Without it they answer with what the call would use.
- Estimating or reading a search, listing and finding people, checking contact status, saving to a list, exporting a list and reading the balance are free.
- The agent works in the one workspace the member picked when connecting. It sees no other workspace.
- The member can revoke a connected agent at any time, under Connected agents in the workspace. A revoked agent stops on its next call.
- There are ten tools and no API keys. Spending comes from the plan's monthly companies and credits, as in the app.

For agents: ask the member before any call with confirm=true. Use only the tools the server lists. Do not state a tool, a price, or that the server is live, unless the server or openlead.ai says so.
