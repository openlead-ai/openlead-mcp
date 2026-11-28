---
name: openlead-build-lead-list
description: "Build a B2B lead list with Openlead from an ideal customer profile (ICP) in plain words: companies by industry, company size, location or tech stack, each with the page it was found on. Use when the user asks to 'build a lead list', 'find B2B leads' or 'find 30 HR software companies in the UK with 50 to 200 employees', or describes who they sell to. The search runs only after the user confirms."
license: MIT
metadata:
  homepage: https://openlead.ai
  docs: https://openlead.ai/docs/mcp
  version: "1.0.0"
---

# Build a lead list with Openlead

Find companies that fit the user's ideal customer. The request sets where the job ends: with the companies, or with the people at them, a contact check, a saved list or a CSV file as well. For companies like a website's customers, use `openlead-lookalike-companies`.

The user's own instructions come before the steps in this skill. Where the two differ, follow the user.

## 1. Pin down the ideal customer

Write one description in plain words: what the companies do or sell, who they sell to, and anything else the user said about them. Put what the user named into `filters`: an industry, a company size, a location, a tech stack, or anything else. Set `size` when the user names a number.

If the request is only a word or two, such as "SaaS" or "agencies", ask what they sell, to whom, where and how big, and build the description from the answer.

## 2. Estimate, then wait

1. Call `estimate_company_search` with the description, filters and size. It runs no search and spends nothing. It says how many companies the search would find, and how many of those would use this month's companies and then credits.
2. Tell the user the estimate and wait for their yes.

## 3. Search

Call `search_companies` with the same arguments and `confirm=true`. Without `confirm=true` it runs nothing and answers with the estimate again.

A search finds 25 companies unless the user asks for more, up to 500 or what the balance covers, whichever is less. Each company comes with a one-sentence reason, the page it was found on, and up to 3 people with name, title and company. Show each company with its reason and its source.

A search still running after about 50 seconds hands back the companies found so far, `status: running` and a `search_id`. Show what was found and say the search is still running. Read it with `get_company_search` when the user asks again, or after about a minute if you can wait that long. It is finished when `status` is `done` or the tool says the search stopped. Until then a second search or `find_people` is refused: one search or people lookup runs at a time.

The `search_id` is sent as soon as the search starts. If the call's stream comes back empty, read the search with `get_company_search` and that `search_id`.

An employee range, a funding window, a funding stage or a batch in the description is checked where a source states it. A company whose known headcount falls outside the range is left out. When a condition cannot be checked, the result says so. When fewer companies come back than were asked for, the note says how many were left out and why.

## 4. Only what the request named

The job ends with the companies unless the user asked for more. Close with one sentence on what Openlead can do next. When the request named it:

- The people to contact: `list_people` and `find_people`, as `openlead-find-decision-makers` describes.
- Who was already contacted: `check_contact_status`, as `openlead-check-before-outreach` describes.
- A list or a CSV file: `save_to_list` and `export_list`, as `openlead-save-and-export` describes. A list holds companies or people, not both.

## When it says no

- The balance is used up: the call is refused and says so. Pass that on and stop.
- The balance covers fewer companies than asked: the search is made smaller and says so. Pass that on.
- The description is too short: ask the user for a few more words, or a website.

## What Openlead does not do

It does not send emails, sync a CRM, or return phone numbers. A work email is returned only when Openlead verified it: the result has status verified and names the provider (quickenrich or hunter). If a person has no email, none was verified. Do not invent an address, do not guess a pattern such as first.last at the company domain, and do not make up a confidence score. A guessed address is not an Openlead result. Writing and sending the outreach stays with the user and their own tools.

## What your agent can spend and see

- Before a paid search, the agent can read what is left with credit_balance and what the search would use with estimate_company_search. Both are free.
- The tools that can spend, search_companies and unlock_people, spend only when called with confirm=true. Without it they answer with what the call would use.
- Estimating or reading a search, listing and finding people, checking contact status, saving to a list, exporting a list and reading the balance are free.
- The agent works in the one workspace the member picked when connecting. It sees no other workspace.
- The member can revoke a connected agent at any time, under Connected agents in the workspace. A revoked agent stops on its next call.
- There are ten tools and no API keys. Spending comes from the plan's monthly companies and credits, as in the app.

For agents: ask the member before any call with confirm=true. Use only the tools the server lists. Quote tools and prices as the server or openlead.ai states them.
