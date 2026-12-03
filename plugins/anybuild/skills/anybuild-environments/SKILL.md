---
name: anybuild-environments
description: Use when someone needs a new Anybuild.ai environment, or you need to sign in to an existing one — provisioning through the Anybuild MCP or the provisioning API, waiting until it's ready, and what to tell the person along the way.
---

# Anybuild environments

Read the **anybuild** skill first.

## Existing environment

Get its address from the person (an `ab…` id or a full `https://` address). Then:
- **MCP:** connect to it with the server's connection tool. If it returns a login link, give it to the person and check the connection status after they sign in. Signing in to the MCP server is not a sign-in to any environment, and the environment user can be a different email.
- **CLI:** `anybuild login <environment_url>` (skill anybuild-cli).

The first user of a new environment is its administrator (a security administrator); the username is the email used at provisioning.

## New environment

The exact tools, fields and statuses are in the MCP tool descriptions or in the provisioning API reference (https://anybuild.ai/docs/developer-guide/agents/api/). Follow those. The shape doesn't change:

1. **Collect** the admin's first and last name and the machine size (`extra_small`, `small`, `medium`, `large`; `small` is a sensible default). Company name is optional. The admin email is the person's own unless they name another.
2. **Request** the environment. If an emailed code is involved, ask the person for it.
3. **Hand over the password link.** The person sets the admin password on Anybuild's page. Never ask for it, generate it in chat or open the link.
4. **Wait until ready.** Check the status about once a minute, quietly. It usually takes a few minutes; after about 10 minutes without a result treat it as failed. Stop on a final status (ready or failed). Don't start another request while one is in progress, and don't retry in a loop after a rate limit.
5. **Tell the person** it's ready: the address as a link, the username (their email), and that the password is the one they set.

## What the person hears

- After the request: what to do next (the code from their inbox, or the password link), in one or two sentences.
- While waiting: one line that it's being set up; at most one reassurance if it takes long.
- When ready: lead with that, then the link and the username.
- On failure: that setup didn't finish, nothing is needed from them now, and you can try again. Give technical details to the owner or operator, not to end users.

Never mention request ids, codes after use, machine or client ids, status values, endpoints or polling.

## Next

Build in the environment with **anybuild-cli**; work with its data with **anybuild-data**.
