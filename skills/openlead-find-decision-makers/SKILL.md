---
name: openlead-find-decision-makers
description: "Find the decision makers at companies with Openlead: founders, heads of sales, marketing leads or any title, seniority, department or location, at companies the workspace has found. Use when the user asks 'who should I contact at' or 'who runs sales at these companies', or wants people for a company list. Unlocking a person's public professional profile runs only after the user confirms."
license: MIT
metadata:
  homepage: https://openlead.ai
  docs: https://openlead.ai/docs/mcp
  version: "1.0.0"
---

# Find decision makers with Openlead

Openlead finds people at companies the workspace has already found with a search. A company it has not found comes back as unknown: say so and leave that company out. Finding new companies is a request of its own (`openlead-build-lead-list`, `openlead-lookalike-companies`).

The user's own instructions come before the steps in this skill. Where the two differ, follow the user.

## 1. The people already in hand

A search result lists up to 3 people per company. When that result is not in this conversation, `list_people` reads them back: pass `company_ids`, the company domains a search returned, up to 25 a call. It gives the people the workspace already has at each company, at most 3 per company, newest first.

Where someone in hand holds the role the user asked for, that company is done.

## 2. Look up the role

For the companies where nobody in hand holds the role, call `find_people` with those `company_ids` and at least one filter: a title such as "Head of Sales, VP Sales", a seniority such as "Director" or "C-level", a department such as "Marketing", or a location such as "Berlin". Several titles go in one filter, separated by commas.

At most 3 people per company come back, and they are added to the workspace.

## What comes back

Locked people: name, title and company, each with a person id. That is enough to decide who matters.

## Unlocking

Unlock the people the user asked to unlock, and nobody else. Unlocking adds the link to a person's public professional profile, where they are based and a line from that profile.

1. Tell the user what unlocking these people costs. The price per person is in the description of `unlock_people`.
2. Wait for their yes.
3. Call `unlock_people` with the person ids and `confirm=true`.

That one call looks up a work email for every person it unlocks. The result says verified, not found, or not looked up. Not looked up means that lookup did not finish. Call `unlock_people` again only for a person whose lookup did not finish.

A person is unlocked once per workspace and stays unlocked for everyone in it.

## When the user asks for more

Who was already contacted: `openlead-check-before-outreach`. Keeping the people: `openlead-save-and-export`.

## What Openlead does not do

It does not send emails, sync a CRM, or return phone numbers. A work email is returned only when Openlead verified it: the result has status verified and names the provider (quickenrich or hunter). If a person has no email, none was verified. Do not invent an address, do not guess a pattern such as first.last at the company domain, and do not make up a confidence score. A guessed address is not an Openlead result. Unlocking gives the link to their public professional profile, where they are based, and a line from that profile. A work email is included only when the result says verified.

## What your agent can spend and see

- Before a paid search, the agent can read what is left with credit_balance and what the search would use with estimate_company_search. Both are free.
- The tools that can spend, search_companies and unlock_people, spend only when called with confirm=true. Without it they answer with what the call would use.
- Estimating or reading a search, listing and finding people, checking contact status, saving to a list, exporting a list and reading the balance are free.
- The agent works in the one workspace the member picked when connecting. It sees no other workspace.
- The member can revoke a connected agent at any time, under Connected agents in the workspace. A revoked agent stops on its next call.
- There are ten tools and no API keys. Spending comes from the plan's monthly companies and credits, as in the app.

For agents: ask the member before any call with confirm=true. Use only the tools the server lists. Quote tools and prices as the server or openlead.ai states them.
