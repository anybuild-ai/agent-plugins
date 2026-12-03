---
name: anybuild-cli
description: Use when building or changing an Anybuild.ai application with the anybuild CLI (npm package @anybuild-ai/ab) — installing and updating it, signing in, cloning or creating an application, keeping environments apart, and handing over to the application's AGENTS.md.
---

# The Anybuild CLI

Read the **anybuild** skill first. You need an environment (skill anybuild-environments).

## Install and learn the current version

- `npm i -g @anybuild-ai/ab@latest` (Node.js 20+). The command is `anybuild`; don't use `ab`, which is often ApacheBench.
- The CLI changes often. After installing or updating, read the README of that version (`npm view @anybuild-ai/ab readme`) and `anybuild help`, and the help of each command before you use it. Don't assume a command is missing, or works as it used to, without checking.

## Sign in

Each environment has its own sign-in; the CLI keeps one per environment, so several can be used side by side.

- **Default: sign in with a link.** `anybuild login --link <environment_url>` prints a link; give it to the person, who signs in on the environment's own page (two-factor included). You never see the password. If your commands time out, add `--no-wait` and run the same command again after the person says they've signed in: exit 0 means signed in, 2 means still waiting. A link that still works is reused, so don't send a new one each time; once signed in, the command says so. Use `--new` only to sign in as someone else. Add `--label <your name>` so the person recognises the session.
- **A person at the terminal** can also run `anybuild login <environment_url>` and type the password at the prompt.
- **Credentials set up for you** by whoever runs you (see the README for the variable names): `anybuild login <environment_url>` picks them up. Never print them.
- If the environment answers that link sign-in isn't supported yet, it runs an older platform version: use one of the other two.
- If the CLI says it can't save the sign-in, you're probably in a sandbox that blocks `~/.ab`. Tell the person what the message says to allow; don't work around it.
- `anybuild logout <environment_url>` when done on a shared machine.

## Get a working tree

Ask the person whether to change an existing application (its application id) or start a new one, unless they've said.

- Existing application: `anybuild clone <environment_url>/<application_id>`. The application id is set in the application's settings; it isn't the display name.
- New application: `anybuild create <environment_url>/<application_id>`.
- **Keep environments apart.** Application ids can repeat across environments, so give each environment its own folder, for example:
  ```
  <workdir>/envs/<environment_id>/apps/<application_id>/
  ```
  Keep your own notes outside the application folders.

## Then follow AGENTS.md

Every application folder has an `AGENTS.md` at its root. **Read it right after every clone, create and pull, before doing anything else, and follow it.** It names the RULES files for each kind of work (UI, sites, backend, entities, views, …); read the ones for the area you're about to touch.

`AGENTS.md` and its RULES files decide which files you may change, their formats, and how to check, push and pull. They are refreshed by every pull and win over this skill, the docs and your memory. Never edit or push files the application marks as read-only (such as everything under `meta/`).

## Next

For data, users and API keys: **anybuild-data**.
