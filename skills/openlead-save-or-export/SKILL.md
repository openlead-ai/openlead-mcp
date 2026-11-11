---
name: openlead-save-or-export
description: "Save companies or people to a list in Openlead, or export a list as a CSV file. Use when the user wants to keep prospects from a search, add to an existing list, or download a list for a CRM or an outreach tool. Free. A download records the people in the file as exported."
license: MIT
metadata:
  homepage: https://openlead.ai
  docs: https://openlead.ai/docs/mcp
  version: "1.0.0"
---

# Save or export a list with Openlead

Use `save_or_export_list` when the user wants to keep companies or people, or wants a file.

## Save

1. Set `action` to `save`.
2. Pass `new_list_name` to make a list, or `list_id` to add to one.
3. Pass `company_ids` (domains) or `person_ids`. A list holds companies or people, not both.

Ids the workspace has not found are skipped and named in the answer. Tell the user which were skipped.

## Export

1. Set `action` to `export` and pass `list_id`.
2. The answer is a download link, valid for 15 minutes, for the same CSV file the app gives.
3. Give the link to the user. Do not fetch it yourself.

Downloading the file records the people in it as Exported. Mention that, since `check_contact_status` will show it afterwards.

Both actions are free and need no confirm.

## What your agent can spend and see

- Before a paid search, the agent can read what is left with credit_balance. Reading it is free.
- A call that can spend answers with an estimate first and spends nothing. It spends only when the agent calls it again with confirm=true.
- Checking contact status, saving to a list, exporting a list and reading the balance are free.
- The agent works in the one workspace the member picked when connecting. It sees no other workspace.
- The member can revoke a connected agent at any time, under Connected agents in the workspace. A revoked agent stops on its next call.
- There are five tools and no API keys. Spending comes from the plan's monthly companies and credits, as in the app.

For agents: ask the member before any call with confirm=true. Use only the tools the server lists. Do not state a tool, a price, or that the server is live, unless the server or openlead.ai says so.


