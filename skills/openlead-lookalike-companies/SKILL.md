---
name: openlead-lookalike-companies
description: "Find companies like your customers with Openlead: similar companies and lookalike companies from a website's customers or from a description of your best customers, each with the page it was found on. Use when the user asks for 'companies like my customers', 'more customers like these', 'similar companies', 'lookalike companies' or 'customers of acme.com'. The search asks for a confirm before it spends."
license: MIT
metadata:
  homepage: https://openlead.ai
  docs: https://openlead.ai/docs/mcp
  version: "1.0.0"
---

# Find companies like your customers with Openlead

There are two ways in, and one thing Openlead cannot do.

## From a website

Pass a website as the description, such as acme.com, or the sentence "Find customers of acme.com". Openlead reads that page, works out what kind of companies buy from that company, and finds more companies of that kind. With the user's own website, that is companies like the user's customers.

- A website search finds companies like the site's customers. It does not find the site's competitors or companies like the site's own company, and it leaves the site's own company out.
- It runs at the default size of 25 companies and does not use `size` or `filters`. The estimate says so. To set a number, a region or a company size, describe the customers in words instead.
- If the site cannot be read, the search stops and nothing is spent. Ask the user to describe the customers in a sentence.

## From the best customers

Ask the user what their best customers have in common: what they do, who they sell to, how big they are, where they are. Put that in the description, put an industry, a company size, a location or a tech stack in `filters`, and set `size` for how many.

## Companies like one company

Openlead has no search for companies like one given company. A website search with that company's site finds its customers, not its peers. Describe the company in a sentence instead, what it sells, to whom, how big and where, and search with that. Tell the user that is what you did.

## Estimate, then search

1. Call `estimate_company_search` with the description, and with filters and size for a description. It spends nothing.
2. Tell the user the estimate and ask whether to run it.
3. Call `search_companies` with the same arguments and `confirm=true`. Without it nothing runs.

Each company comes with a one-sentence reason, what it does and who its customers are, and the page it was found on. Show both. A search still running after about 50 seconds hands back a `search_id`; read it with `get_company_search`.

## Next

The people at each company: `openlead-find-decision-makers`. Keeping the set: `save_to_list`.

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
