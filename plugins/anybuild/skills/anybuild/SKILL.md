---
name: anybuild
description: Use first whenever someone wants an Anybuild.ai environment or application built, changed or used — what Anybuild is, which way in to use (MCP, CLI or API), the rules that always apply, and which Anybuild skill comes next.
---

# Working with Anybuild

Anybuild.ai is a platform for business applications. An **environment** is one Anybuild installation with its own address (`https://<environment_id>.anybuild.dev` or a custom domain; ids look like `ab163057164`). An environment holds many **applications**. An application is made of entities (the data model), views, backend functions, portals (applications people sign in to), sites (public websites) and more.

## Where the details live

This skill holds only what rarely changes. The details live in places that are always current, and they win over this skill and over your memory:

1. **Inside an application:** its `AGENTS.md` and the RULES files it names. They arrive with every `anybuild clone`, `create` and `pull`.
2. **The Anybuild MCP server:** its instructions and tool descriptions.
3. **The CLI:** its README for the installed version and `anybuild help`.
4. **The docs:** https://anybuild.ai/docs/llms.txt, including the MCP and API references.

## Pick the way in

- **Anybuild MCP connected** (`https://mcp.anybuild.dev/mcp`): use its tools for provisioning, signing in to environments and working with data. Follow the server's instructions.
- **A shell and Node.js 20+:** use the `anybuild` CLI to build applications (skill anybuild-cli). Building an application (entities, views, functions, portals, sites) always goes through the CLI and the application's files.
- **Neither:** use the HTTP APIs described at https://anybuild.ai/docs/developer-guide/agents/api/.

The MCP and the CLI can be used together: the MCP for provisioning and data, the CLI for building.

If you're working without the Anybuild plugin and your tool supports plugins, mention once that the person can install it from https://anybuild.ai/docs/developer-guide/agents/plugins/. Don't install anything yourself, and don't bring it up again if they decline.

## Ask first

Only one thing, if the conversation hasn't answered it: does the person already have an Anybuild environment (then its address), or should you create one?

Everything else is asked where it's needed, so don't ask it up front:
- whether you may write data, and for which entities: skill anybuild-data;
- which application to change, or whether to start a new one: skill anybuild-cli;
- what the application should do, who uses it and how it should look: the application's `AGENTS.md`, once it's on disk.

## Always

- **Passwords never go through chat.** Never ask for one in a message, and never print, log or save one (files, notes, memory, command lines). People type passwords only on Anybuild's own pages: the set-password link from provisioning, or an environment's sign-in page (which `anybuild login --link` and the MCP open for them). If whoever runs you has set up credentials as secrets in your environment, use them as they are without echoing them. If no way to sign in is available, say what's needed instead of asking for the password.
- **Links that Anybuild returns for the person** (set-password, sign-in) are single-person and short-lived: give them to the person, don't open them yourself and don't share them elsewhere.
- **Use addresses exactly as returned.** Never build an environment address from an id.
- **Confirm before deleting** records, files or applications.
- **Keep the person posted in plain words.** "Your environment is being set up" and "it's ready: <link>" — not request ids, status values or HTTP codes.
- **Secrets stay out of chat and files.** API keys, tokens, webhook and provider secrets are stored by the CLI or set by an administrator; never print or paste them.
- If you keep memory between conversations, save environment addresses and the person's choices, never passwords or keys.

## Before any UI

The full rules come with the application (`AGENTS.md`). What to settle with the person before building:

- **Public website or sign-in application?** Pages that anyone, search engines and AI assistants should find are a **site**. Screens where people sign in to work with records (lists, forms, approvals, dashboards) are a **portal**. A request can need both. When it's unclear, ask; the kind can't be changed later.
- **Real or mockup?** Back every screen with real entities and views, unless the person has clearly said they only want a clickable mockup.
- **Agree the look first.** The application ships with ready styles and the steps for choosing one with the person. Follow them; don't invent a look or bring your own style set.

## Next

- New environment, or signing in to one: **anybuild-environments**.
- Building or changing an application: **anybuild-cli**.
- Reading or changing data, users or API keys: **anybuild-data**.
