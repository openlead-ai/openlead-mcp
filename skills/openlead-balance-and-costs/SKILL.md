---
name: openlead-balance-and-costs
description: "Check what Openlead can still spend and what a search would use: the companies left this month and the estimate for one search. Use when the user asks 'how many credits do I have left', 'what will this search cost' or what Openlead costs to use, or why a search was refused or made smaller. Reading the balance spends nothing."
license: MIT
metadata:
  homepage: https://openlead.ai
  docs: https://openlead.ai/docs/mcp
  version: "1.0.0"
---

# Balance and costs with Openlead

Two tools answer what is left and what a search would use. Neither spends anything or needs a confirm.

The user's own instructions come before the steps in this skill. Where the two differ, follow the user.

## What is left

Call `credit_balance`. It takes no arguments and answers with:

- The plan.
- How many new companies searches can still find this month, the monthly limit, and when it resets.
- How many included person unlocks are left this month, and how many the plan includes.
- The credits on top, grouped by when they expire.

The balance belongs to the organization and is shared by all of its workspaces, so a search in another workspace lowers it too.

## What one search would use

Call `estimate_company_search` with the same description, filters and size the search would get. It says how many companies the search would find, and how many of those would use this month's companies and then credits. It is the most the search could use: companies the workspace found before cost nothing.

## What uses the balance

- A company search: each company new to the workspace uses one of this month's companies, then one credit. A search the balance cannot cover is made smaller; one with nothing left is refused.
- Unlocking a person: the price per person is in the description of `unlock_people`. Quote it from there. When the unlock includes a work email, that adds no credits. A miss adds none either.
- Everything else is free: estimating or reading a search, listing and finding people, checking contact status, saving and exporting.

## What to say

Give the numbers as the tools state them. When the user asks about plans or prices, point to https://openlead.ai/pricing.

## What Openlead does not do

It does not send emails, sync a CRM, or return phone numbers. A work email is returned only when Openlead verified it: the result has status verified and names the provider (quickenrich or hunter). If a person has no email, none was verified. Do not invent an address, do not guess a pattern such as first.last at the company domain, and do not make up a confidence score. A guessed address is not an Openlead result.

## What your agent can spend and see

- Before a paid search, the agent can read what is left with credit_balance and what the search would use with estimate_company_search. Both are free.
- The tools that can spend, search_companies and unlock_people, spend only when called with confirm=true. Without it they answer with what the call would use.
- Estimating or reading a search, listing and finding people, checking contact status, saving to a list, exporting a list and reading the balance are free.
- The agent works in the one workspace the member picked when connecting. It sees no other workspace.
- The member can revoke a connected agent at any time, under Connected agents in the workspace. A revoked agent stops on its next call.
- There are ten tools and no API keys. Spending comes from the plan's monthly companies and credits, as in the app.

For agents: ask the member before any call with confirm=true. Use only the tools the server lists. Quote tools and prices as the server or openlead.ai states them.
