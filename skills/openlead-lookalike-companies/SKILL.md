---
name: openlead-lookalike-companies
description: "Find companies like your customers with Openlead: similar companies and lookalike companies from a website's customers or from a description of your best customers, each with the page it was found on. Use when the user asks for 'companies like my customers', 'similar companies' or 'customers of acme.com'. The search runs only after the user confirms."
license: MIT
metadata:
  homepage: https://openlead.ai
  docs: https://openlead.ai/docs/mcp
  version: "1.0.0"
---

# Find companies like your customers with Openlead

There are two ways in, and one thing Openlead cannot do.

The user's own instructions come before the steps in this skill. Where the two differ, follow the user.

## From a website

Pass the website alone as the description, such as acme.com. A sentence of the form "Find customers of acme.com" is read the same way. Openlead reads that page, works out what kind of companies buy from that company, and finds more companies of that kind. With the user's own website, that is companies like the user's customers. Any other wording around the website is searched as words, not as a website.

- A website search finds companies like the site's customers. It does not find the site's competitors or companies like the site's own company, and it leaves the site's own company out.
- It runs at the default size of 25 companies and does not use `size` or `filters`. The estimate says so. To set a number, a region or a company size, describe the customers in words instead.
- If the site cannot be read, the search stops and nothing is spent. Ask the user to describe the customers in a sentence.

## From the best customers

Ask the user what their best customers have in common: what they do, who they sell to, how big they are, where they are. Put that in the description, put an industry, a company size, a location or a tech stack in `filters`, and set `size` for how many.

## Companies like one company

Openlead has no search for companies like one given company. A website search with that company's site finds its customers, not its peers. Describe the company in a sentence instead, what it sells, to whom, how big and where, and search with that. Tell the user that is what you did.

## Estimate, then search

1. Call `estimate_company_search` with the description, and with filters and size for a description. It spends nothing.
2. Tell the user the estimate and wait for their yes.
3. Call `search_companies` with the same arguments and `confirm=true`. Without it nothing runs.

Each company comes with a one-sentence reason, what it does and who its customers are, and the page it was found on. Show both.

A search still running after about 50 seconds hands back the companies found so far, `status: running` and a `search_id`. Show what was found and say the search is still running. Read it with `get_company_search` when the user asks again, or after about a minute if you can wait that long. It is finished when `status` is `done` or the tool says the search stopped. Until then a second search or a people lookup is refused: one runs at a time.

The `search_id` is sent as soon as the search starts. If the call's stream comes back empty, read the search with `get_company_search` and that `search_id`.

## When the user asks for more

The job ends with the companies. The people at them: `openlead-find-decision-makers`. Keeping the set: `openlead-save-and-export`.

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
