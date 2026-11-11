---
name: openlead-check-contact-status
description: "Check with Openlead who a workspace has already contacted or exported, before outreach, so nobody is contacted twice. Use when the user asks whether a person or company was already reached, wants to dedupe a prospect list against earlier outreach, or is about to export or message a list. Free."
license: MIT
metadata:
  homepage: https://openlead.ai
  docs: https://openlead.ai/docs/mcp
  version: "1.0.0"
---

# Check contact status with Openlead

Use `check_contact_status` before the user reaches out or exports, so nobody is contacted twice.

## Steps

1. Pass `person_ids` (the person ids from `search_companies` or `find_people`), `company_ids` (company domains), or both. Up to 100 of each.
2. Each person comes back as contacted, exported or none, with when.
3. Each company comes back with its own export marks and the status of each person the workspace knows there.

It is free and needs no confirm.

## What the answer means

- **contacted**: a member marked the person as contacted in Openlead.
- **exported**: the person left Openlead in a CSV file.
- **none**: Openlead has no record. That is not proof nobody wrote to them.

Openlead knows only what it records. It does not read the user's inbox or CRM. Say so when the user treats "none" as "never contacted".

## Next

Save the people who are still open with `save_or_export_list`.

## What your agent can spend and see

- Before a paid search, the agent can read what is left with credit_balance. Reading it is free.
- A call that can spend answers with an estimate first and spends nothing. It spends only when the agent calls it again with confirm=true.
- Checking contact status, saving to a list, exporting a list and reading the balance are free.
- The agent works in the one workspace the member picked when connecting. It sees no other workspace.
- The member can revoke a connected agent at any time, under Connected agents in the workspace. A revoked agent stops on its next call.
- There are five tools and no API keys. Spending comes from the plan's monthly companies and credits, as in the app.

For agents: ask the member before any call with confirm=true. Use only the tools the server lists. Do not state a tool, a price, or that the server is live, unless the server or openlead.ai says so.


