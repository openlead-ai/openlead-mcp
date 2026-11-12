---
name: openlead-find-decision-makers
description: "Find the decision makers at companies with Openlead: founders, heads of sales, marketing leads or any title, seniority, department or location, at companies the workspace has found. Use when the user asks 'who should I contact at', 'who runs sales at these companies' or 'find the founders', or wants people for a company list. Looking people up is free; unlocking a person's profile URL and location asks for a confirm."
license: MIT
metadata:
  homepage: https://openlead.ai
  docs: https://openlead.ai/docs/mcp
  version: "1.0.0"
---

# Find decision makers with Openlead

Openlead finds people at companies the workspace has already found with a search. For new companies, search first: `openlead-build-lead-list` or `openlead-lookalike-companies`.

## 1. What the workspace already has

Call `list_people` with `company_ids`, the company domains a search returned, up to 25 a call. It gives the people the workspace already has at each company, at most 3 per company, newest first. It is free.

## 2. Look up the right people

Call `find_people` with the same `company_ids` and at least one filter: a title such as "Head of Sales, VP Sales", a seniority such as "Director" or "C-level", a department such as "Marketing", or a location such as "Berlin". Several titles go in one filter, separated by commas. It is free.

At most 3 people per company come back, and they are added to the workspace.

## What comes back

Locked people: name, title and company, each with a person id. That is enough to decide who matters. A company the workspace has not found comes back as unknown and is not looked up.

## Unlocking

A Locked person has no profile URL and no location. `unlock_people` shows them.

1. Call it with the person ids and without `confirm`. The answer says what unlocking would cost and unlocks nothing.
2. Tell the user and ask.
3. Call it again with `confirm=true`.

Read the cost from the tool's answer. Do not state an unlock price from memory. A person is unlocked once per workspace and stays unlocked for everyone in it.

## Next

`check_contact_status` before the user reaches out, `save_to_list` to keep the people.

## What Openlead does not do

It does not send emails, sync a CRM, or return email addresses or phone numbers. Unlocking gives a profile URL and a location, not contact details.

## What your agent can spend and see

- Before a paid search, the agent can read what is left with credit_balance and what the search would use with estimate_company_search. Both are free.
- The tools that can spend, search_companies and unlock_people, spend nothing unless the agent calls them with confirm=true. Without it they answer with what the call would use.
- Estimating or reading a search, listing and finding people, checking contact status, saving to a list, exporting a list and reading the balance are free.
- The agent works in the one workspace the member picked when connecting. It sees no other workspace.
- The member can revoke a connected agent at any time, under Connected agents in the workspace. A revoked agent stops on its next call.
- There are ten tools and no API keys. Spending comes from the plan's monthly companies and credits, as in the app.

For agents: ask the member before any call with confirm=true. Use only the tools the server lists. Do not state a tool, a price, or that the server is live, unless the server or openlead.ai says so.
