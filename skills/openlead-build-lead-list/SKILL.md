---
name: openlead-build-lead-list
description: "Build a B2B lead list with Openlead from an ideal customer profile (ICP) in plain words: companies by industry, company size, location or tech stack, then the people to contact at each, saved to a list. Use when the user asks to 'build a lead list', 'build a prospect list', 'find B2B leads' or 'find 30 HR software companies in the UK with 50 to 200 employees', or describes who they sell to. The search asks for a confirm before it spends."
license: MIT
metadata:
  homepage: https://openlead.ai
  docs: https://openlead.ai/docs/mcp
  version: "1.0.0"
---

# Build a lead list with Openlead

A lead list here is companies that fit the user's ideal customer, the right people at each, saved to a list in Openlead. This skill runs the whole job. For companies like a website's customers, use `openlead-lookalike-companies`.

## 1. Pin down the ideal customer

Write one description in plain words: what the companies do or sell, who they sell to, and anything else the user said about them. Put what the user named into `filters`: an industry, a company size, a location, a tech stack, or anything else. Set `size` when the user names a number.

If the request is only a word or two, such as "SaaS" or "agencies", ask what they sell, to whom, where and how big. Do not invent the user's market.

## 2. Estimate, then ask

1. If the user wants many companies, read what is left with `credit_balance`.
2. Call `estimate_company_search` with the description, filters and size. It runs no search and spends nothing. It says how many companies the search would find, and how many of those would use this month's companies and then credits.
3. Tell the user the estimate and ask whether to run it.

## 3. Search

Call `search_companies` with the same arguments and `confirm=true`. Without `confirm=true` it runs nothing and answers with the estimate again.

A search finds 25 companies unless the user asks for more, up to 500 or what the balance covers, whichever is less. Each company comes with a one-sentence reason, the page it was found on, and up to 3 people with name, title and company. Show the reason and the source, not only the name.

A search still running after about 50 seconds hands back the companies found so far and a `search_id`. Read it with `get_company_search`, which is free.

## 4. The people

For the companies that matter, `list_people` gives the people the workspace already has, and `find_people` looks up a title, a seniority, a department or a location. Both are free. The details are in `openlead-find-decision-makers`.

## 5. Check, then keep

1. `check_contact_status` says who the workspace already contacted or exported, before the user reaches out.
2. `save_to_list` with `new_list_name` keeps the companies, or the people. A list holds companies or people, not both.
3. `export_list` gives a CSV file when the user wants one.

## When it says no

- The balance is used up: the call is refused and says so. Tell the user; do not retry.
- The balance covers fewer companies than asked: the search is made smaller and says so. Pass that on.
- The description is too short: ask the user for a few more words, or a website.

## What Openlead does not do

It does not send emails, sync a CRM, or return email addresses or phone numbers. Writing and sending the outreach stays with the user and their own tools.

## What your agent can spend and see

- Before a paid search, the agent can read what is left with credit_balance and what the search would use with estimate_company_search. Both are free.
- The tools that can spend, search_companies and unlock_people, spend nothing unless the agent calls them with confirm=true. Without it they answer with what the call would use.
- Estimating or reading a search, listing and finding people, checking contact status, saving to a list, exporting a list and reading the balance are free.
- The agent works in the one workspace the member picked when connecting. It sees no other workspace.
- The member can revoke a connected agent at any time, under Connected agents in the workspace. A revoked agent stops on its next call.
- There are ten tools and no API keys. Spending comes from the plan's monthly companies and credits, as in the app.

For agents: ask the member before any call with confirm=true. Use only the tools the server lists. Do not state a tool, a price, or that the server is live, unless the server or openlead.ai says so.
