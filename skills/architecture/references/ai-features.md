# AI features

Read when AI writes content or does work inside the product. The general rules in [SKILL.md](../SKILL.md) still hold; these add to them. On the boards, the AI parts get their own Flows board and a row on Stack for the models.

## The rules

1. **The model fills a schema, never free markup.** Define what it may produce as types (a component name plus its fields), validate the output against them, and render it with the product's own components. Free HTML or JSX from a model can't be validated, styled or edited.
2. **Output is a draft.** Generated content lands in a working copy with its own status. Publishing, sending and paying are human actions behind their own permission.
3. **Generation is a job.** Run it in a queue, not in the request. The job writes each finished piece as it lands and broadcasts it, so the screen shows the real work and a closed tab loses nothing.
4. **Plan big, fill small.** One strong model makes the outline (which pieces, in which order); cheaper or local models fill fields and do small interactive edits. Pick the model per step, in config, not in code.
5. **Ground it in the client's data.** Give the model the records it may use as tool calls or context, and require every number and name in the output to come from them. Nothing is invented to fill a field.
6. **Tools have the user's permissions.** Every tool the model can call runs as the user who started it, through the same policies as the rest of the app. A model never gets a wider key than the person.
7. **Outside agents connect over MCP.** Expose the same tools as an MCP server with OAuth, so people work from their own agent on their own subscription. Each connection gets a name the user picks, and the activity log shows it. Set it up with `exportdefault-open:setup-mcp`.
8. **Every run is recorded.** Store the prompt version, model, input references, output, tokens and cost per run. A bad result must be traceable and re-runnable.
9. **Limits before spend.** Check a budget or credit balance before a job starts, and show what remains where the action starts.

## Building it

Follow `exportdefault-open:build-in-slices`. The usual order:

1. The schema and the renderer, with hand-written sample output.
2. The draft model and its publish action.
3. One generation step as a job, streaming into the draft.
4. Tools over the client's data, with policies.
5. Run records, budgets.
6. The MCP server, last, on the same tools.

Code shapes for each part are in [ai-features-code.md](ai-features-code.md).

## Tests

- The schema rejects output with an unknown component or a missing field.
- Publish is refused for a user without that permission, and a tool call is refused for data the user may not see.
- A job that fails halfway leaves the draft readable and marks which pieces are missing.

Model output itself isn't unit-tested; the schema and the permissions around it are.
