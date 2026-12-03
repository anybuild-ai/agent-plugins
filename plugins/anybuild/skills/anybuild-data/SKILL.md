---
name: anybuild-data
description: Use when reading or changing the data of an Anybuild.ai application, or managing its users and API keys — through the Anybuild MCP data tools or the anybuild CLI, with the person's permission for writes.
---

# Anybuild data

Read the **anybuild** skill first. You need a connection to the environment (skill anybuild-environments).

## Ask first

Before any write, ask whether you may **write** data (create, change, submit, delete) or only **read** it, and for which entities. Don't assume either way, and keep to the answer.

## Through the MCP

- Connect to the environment first. Data tools act as the signed-in environment user, with exactly that user's permissions.
- Find the application, then **list its entities before querying**: what exists, its fields, and which actions are published.
- Read with the query tool (page through large results). Create and update with the save tool, submit versioned records with the submit tool.
- **Delete only after the person confirms** the exact record.
- A permission error means the user may not do it: tell the person, don't retry or work around it. An action that isn't published can't be done through the API: say so.

## Through the CLI

Inside a cloned application folder (skill anybuild-cli):
- Use `anybuild api` for data, never hand-written HTTP requests.
- `anybuild api` sends an API key the CLI stores. By default keys belong to the built-in service account `ai_agent`; never create that account yourself.
- Reuse a stored, working key. Otherwise create one scoped to exactly the entities and actions the person allowed, stored by the CLI so the secret is never shown or pasted. Writes need both a write scope and the stored key allowed to write.
- Check `anybuild api-key --help` and `anybuild user --help` for the current commands and options.
- Managing users and keys needs a security administrator's sign-in. Users and roles are changed only when the person asks, never as a side effect of building.
- Keys you created for a one-off task: remove and revoke them when it's done. Keys the person wants for ongoing use: keep them and tell the person they exist. Always revoke when asked.
