---
name: openlead-check-before-outreach
description: "Check who was already contacted before outreach with Openlead: which people or companies the workspace marked as contacted or exported, and when, so nobody is contacted twice. Use when the user asks 'who did we already contact', 'was this person contacted' or 'did we export these', or wants to dedupe a prospect list before an export or a campaign. Free."
license: MIT
metadata:
  homepage: https://openlead.ai
  docs: https://openlead.ai/docs/mcp
  version: "1.0.0"
---

# Check before outreach with Openlead

Use `check_contact_status` before the user reaches out or exports, so nobody is contacted twice.

## Steps

1. Pass `person_ids`, the person ids from `search_companies`, `list_people` or `find_people`, or `company_ids`, the company domains, or both. Up to 100 of each.
2. Each person comes back as contacted, exported or none, with when.
3. Each company comes back with its own export marks and the status of each person the workspace knows there.

It is free and needs no confirm. Ids the workspace has never found come back as unknown.

## What the answer means

- **contacted**: a member marked the person as contacted in Openlead.
- **exported**: the person left Openlead in a CSV file.
- **none**: Openlead has no record. That is not proof that nobody wrote to them.

Openlead knows only what it records. It does not read the user's inbox or CRM. Say so when the user treats "none" as "never contacted". Members mark people as contacted in the Openlead app; no tool does it.

## Next

Keep the people who are still open with `save_to_list`, or hand the user a file with `export_list`.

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
