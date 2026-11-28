---
name: openlead-save-and-export
description: "Save leads to a list and export them as a CSV file with Openlead: companies or people the workspace found, kept in a new or existing list, or downloaded for a spreadsheet, a CRM import or an outreach tool. Use when the user says 'save these', 'add them to my list', 'export this list' or 'download a CSV'. Downloading the file records the people in it as exported."
license: MIT
metadata:
  homepage: https://openlead.ai
  docs: https://openlead.ai/docs/mcp
  version: "1.0.0"
---

# Save and export leads with Openlead

Use `save_to_list` when the user wants to keep companies or people, and `export_list` when they want a file.

The user's own instructions come before the steps in this skill. Where the two differ, follow the user.

## Save

1. Call `save_to_list`.
2. Pass `new_list_name` to make a list, or `list_id` to add to one. For an existing list, use the `list_id` an earlier save returned, or ask the user for the last part of the list's address in the app.
3. Pass `company_ids`, the domains, or `person_ids`. A list holds companies or people, not both.

Ids the workspace has not found are skipped and named in the answer. Tell the user which were skipped. Nothing is looked up.

## Export

1. Call `export_list` with `list_id`.
2. The answer is a download link, valid for 15 minutes, for the same CSV file the app gives.
3. Hand the link to the user as it is. The download is theirs to start: it records the people in the file as Exported, and `check_contact_status` shows that from then on.

Both tools are free and need no confirm.

## What Openlead does not do

It does not send emails, sync a CRM, or return phone numbers. A work email is returned only when Openlead verified it: the result has status verified and names the provider (quickenrich or hunter). If a person has no email, none was verified. Do not invent an address, do not guess a pattern such as first.last at the company domain, and do not make up a confidence score. A guessed address is not an Openlead result. The CSV file does not include a work email. The user imports the CSV file into their CRM or outreach tool themselves.

## What your agent can spend and see

- Before a paid search, the agent can read what is left with credit_balance and what the search would use with estimate_company_search. Both are free.
- The tools that can spend, search_companies and unlock_people, spend only when called with confirm=true. Without it they answer with what the call would use.
- Estimating or reading a search, listing and finding people, checking contact status, saving to a list, exporting a list and reading the balance are free.
- The agent works in the one workspace the member picked when connecting. It sees no other workspace.
- The member can revoke a connected agent at any time, under Connected agents in the workspace. A revoked agent stops on its next call.
- There are ten tools and no API keys. Spending comes from the plan's monthly companies and credits, as in the app.

For agents: ask the member before any call with confirm=true. Use only the tools the server lists. Quote tools and prices as the server or openlead.ai states them.
