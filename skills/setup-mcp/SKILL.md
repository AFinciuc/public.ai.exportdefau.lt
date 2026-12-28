---
name: setup-mcp
description: >-
  Add or audit an app's remote MCP server: OAuth, the tool tree, per-caller
  scoping, annotations, strict schemas and an integration test, with examples
  for Better Auth (Next.js) and Laravel with Passport. Use when an app gets an
  MCP server, when an existing one needs an audit or cleanup, or when deciding
  which tools an agent should get.
---

# Set up an MCP server

The server lives inside the app, on one HTTP route, behind the app's own OAuth. Stack code: [Better Auth](references/better-auth.md), [Laravel with Passport](references/laravel-passport.md). The test: [references/test.md](references/test.md). Where it runs: [references/hosting.md](references/hosting.md).

## Steps

1. **Context.** Scan the repo, then ask the user what it can't tell you, as [Context](#context) describes. Done when every row there has an answer from the repo or the user.
2. **Measure.** For an existing server, run the audit in [references/test.md](references/test.md) and keep the numbers. With call logs, rank tools by use, error rate and retries over 30 days. For a new server, list the app's main workflows and map the smallest tool set that covers them.
3. **Propose the tree.** Tools grouped by toolset, each marked read or write, with what was merged, renamed or dropped, and where the app enforces each tool's permission today. Show the audit and the tree to the user before writing code.
4. **OAuth and connections.** Follow the stack's reference: auth plugin or Passport, the route, the consent screen that names the connection, the connections table, revoke.
5. **Tools.** Build them by the requirements, one toolset per slice (`exportdefault-open:build-in-slices`).
6. **Test.** The integration test in [references/test.md](references/test.md) fails first for each new tool, then passes.
7. **Numbers.** Print the audit again and report before and after.
8. **Deploy.** Check the app's host against [references/hosting.md](references/hosting.md), then connect each client you support once.

## Context

The code in the references is an example. Fit it to the app: its models, roles, log, packages and host. Scan first, and ask only about what is still open, in one round, with a recommended answer per question. Never fill a gap with a guess.

| What | Look in | Ask when the repo doesn't say |
| --- | --- | --- |
| Stack and versions | The lock file | Nothing |
| Sign-in and existing OAuth | Auth config, routes, the user model | Which accounts may connect an agent? |
| Permissions | Policies, gates, middleware, role seeds | Which fields and rows are sensitive, and who sees them? |
| Deactivated and external users | The user model, middleware | May external users connect? |
| Activity log | Models, migrations, packages | Where should a tool call be logged? |
| Tools | Routes, services, the app's main screens | Which workflows come first, and is it read-only to start? |
| Clients | Docs, existing MCP config | Which clients connect? This sets the redirect URLs. |
| Token lifetimes and rate limits | Auth and rate limit config | Do the defaults in the reference fit? |
| Host | Deploy config, CI, the example env file | Where does it run, and with which database, file storage and proxy? |

Read the example env file, never the real one. Keep the answers out of the code comments, the commits and the PR when the repo is public: name no customer, person, host or internal system.

## Requirements

**OAuth, always.** Streamable HTTP with OAuth 2.1 and dynamic client registration, so `claude mcp add --transport http <name> <url>` works with only a browser consent. Never a static token, an API key, a token in the URL or a stdio server. The user names each connection on the consent screen; the app lists connections and revokes them. A revoke ends the tokens at once and is final: the agent must be added again.

- Registration accepts only the redirect URLs of the clients you support, never any URL.
- Access tokens live an hour or less, refresh tokens weeks, not a year. Set both; don't trust the package's default.

**Permissions in the app.** Each tool goes through the same policies as the app's pages. The token says who; the policy says what. A check in route middleware, a controller, a screen or a form never runs on a tool call: move it into a policy or service that both call.

- A rule about one record is checked once the argument is resolved. A list tool applies it to its query.
- A field the caller may not see is left out of the result, totals included.
- A deactivated or blocked user is refused on every request, not only at sign-in.

**Recorded.** Every successful write is logged under the connection's name, with its input.

### Count and grouping

- Under 25 tools by default; `tools/list` under 6k tokens.
- Collapse a cluster into one tool with optional fields or a mode flag instead of one tool per endpoint.
- No setup or init tools: the server does that itself.
- Keep separate jobs apart: reads from writes, a structured lookup from a search.

### Per-caller scoping

- Hide tools for features that are off (no storage configured: no upload fields).
- Filter by what the caller's token and role may call.
- Opt-in narrowing on the URL: `?read_only=true` and `?toolsets=a,b`.
- Generate the server `instructions` from the tools that are shown, so they never name a hidden one.

### Annotations

- `readOnlyHint`, `destructiveHint` and `openWorldHint` on every tool, set accurately.
- A tool reads or writes, never both, so clients can auto-approve reads.
- `destructiveHint: true` only on deletes, drops, overwrites and actions that are hard to undo.
- `openWorldHint: true` only when the tool reaches outside the app (sends mail, calls an API).

### Schemas and input

- Every `inputSchema` is a flat, strict object: no root `anyOf`/`oneOf`, no fields leaked from a sibling mode.
- Unknown keys are rejected before anything touches the database.
- No secrets in arguments.

### Names and descriptions

- `verb_noun`: `list_invoices`, `get_client`, `create_expense`. Not `invoices_list`.
- Descriptions under 250 characters: what it does, when to pick it over its nearest sibling, any default that isn't obvious. Nothing the schema already says.

### Responses

- No internal metadata, tokens or null fields.
- List tools take `limit` (default 50) and `offset`.
- Cap the text (25k characters) and end a cut result with how to get the rest.
- Errors return `isError: true` with a message the agent can act on.

## Worst practices

Any of these in an existing server: fix it before adding tools.

**Auth**
- A static API key or personal token in the client config, "just for now". It ends up in dotfiles, screenshots and repos.
- The token in the URL (`/mcp?token=…`). It lands in proxy logs and browser history.
- A stdio server holding a production database URL on a laptop.
- Accepting any valid token without checking the connection still exists, so revoke does nothing until the token expires.
- Revoke that deletes the row but leaves the refresh token, so the agent silently gets a new access token.
- Unthrottled public client registration.
- Registration that accepts any redirect URL. A stranger registers a client with a familiar name, and one click on Authorize sends the code to their site.
- One shared "agent" user for every connection, so the log can't say who did what.

**Permissions**
- Tools that call the database directly instead of the app's actions and policies, so the MCP becomes a second, looser API.
- Hiding a tool from `tools/list` and assuming that protects it. A hidden tool must also refuse the call.
- An `execute_sql`, `run_command` or `http_request` tool on an app's own server.

**Tool design**
- One tool per endpoint: 80 tools, 20k tokens of `tools/list` before the agent does anything.
- One `manage_x` tool with an `action` enum that reads, writes and deletes, so no client can auto-approve its reads.
- `destructiveHint: true` on every write, so the user learns to click Allow without reading.
- Descriptions that repeat the schema, or say "This tool allows you to…".
- Names an agent can't tell apart: `get_invoice` next to `fetch_invoice`.
- An `init` or `login` tool the agent has to remember to call first.
- Instructions that mention tools the caller can't see.

**Input**
- Loose schemas that drop unknown keys, so a typo (`clientID`) does a write without the field.
- A root `anyOf` per mode: clients flatten it badly and the agent sends fields from the wrong mode.
- Secrets as arguments (`apiKey`, `password`); they end up in transcripts and logs.
- Large files as base64 arguments without a size limit.

**Output**
- Returning whole database rows: internal ids, tokens, `null` everywhere.
- Unbounded lists. One `list_*` call fills the context window.
- Throwing, so the agent gets a stack trace or a generic "internal error" instead of a message it can act on.
- `{ "success": true }` after a write, so the agent has to read the record again.

**Process**
- Adding tools without measuring `tools/list` before and after.
- Tests that call tool functions directly instead of through an MCP client, so schemas, filtering and annotations are never tested.
- Writes that aren't logged, so a bad agent run can't be traced or undone.

## Done

- `claude mcp add --transport http` connects through the browser consent and nothing else.
- A client with an unknown redirect URL can't register.
- A revoked connection gets 401 on its next call, and its refresh token is dead.
- A caller without a permission is refused or gets less, and a deactivated caller is refused.
- The audit shows under 25 tools, under 6k tokens, every description under 250 characters and every tool annotated.
- The integration test covers every tool in `tools/list`, every filter mode, and unknown arguments.
- Writes show up in the activity log under the connection name.
