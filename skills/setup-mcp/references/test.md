# Audit and integration test

Both talk to the server through a real MCP client, so they see what an agent sees.

## Audit

Run it before changing anything and again at the end. It prints the numbers the requirements set limits on.

```ts
// mcp/audit.ts — pnpm mcp:audit
import { Client } from "@modelcontextprotocol/sdk/client/index.js";
import { InMemoryTransport } from "@modelcontextprotocol/sdk/inMemory.js";

const admin: Caller = { id: "audit", email: "audit@localhost", role: "admin" }; // a role that may use every tool

export async function connect(filters: Filters = { readOnly: false, toolsets: null }, user = admin) {
  const server = createMcpServer({ id: "audit", name: "audit", user }, filters);
  const client = new Client({ name: "audit", version: "0" });
  const [a, b] = InMemoryTransport.createLinkedPair();
  await Promise.all([server.connect(a), client.connect(b)]);
  return client;
}

const { tools } = await (await connect()).listTools();
const json = JSON.stringify({ tools });
const lengths = tools.map((t) => t.description?.length ?? 0);
const count = (hint: string) => tools.filter((t) => t.annotations?.[hint as never] !== undefined).length;

console.table({
  tools: tools.length,
  bytes: json.length,
  tokens: Math.round(json.length / 4), // rough: 4 characters per token
  "description avg": Math.round(lengths.reduce((a, b) => a + b, 0) / tools.length),
  "description max": Math.max(...lengths),
  readOnlyHint: count("readOnlyHint"),
  destructiveHint: count("destructiveHint"),
  openWorldHint: count("openWorldHint"),
});

for (const t of tools) {
  const schema = t.inputSchema as Record<string, unknown>;
  if (schema.anyOf || schema.oneOf) console.log(`root anyOf/oneOf: ${t.name}`);
  if (schema.additionalProperties !== false) console.log(`not strict: ${t.name}`);
  if ((t.description?.length ?? 0) > 250) console.log(`description over 250: ${t.name}`);
  if (!/^[a-z]+_[a-z_]+$/.test(t.name)) console.log(`not verb_noun: ${t.name}`);
}
```

For Laravel, list the tools with `php artisan mcp:inspector mcp`, or post `tools/list` to the route with the token of a user who may use every tool, and run the same counts over the JSON.

## Integration test

Runs against a throwaway local database, through the same in-memory client.

```ts
// mcp/tools.check.ts — DATABASE_URL=postgres://…@127.0.0.1/… pnpm check:mcp-tools
import assert from "node:assert/strict";

// It writes and deletes rows: refuse anything but a local database.
const url = new URL(process.env.DATABASE_URL ?? "postgres://unset");
assert.ok(["localhost", "127.0.0.1", "[::1]"].includes(url.hostname), `not local: ${url.hostname}`);

// One entry per tool: the call that proves it works. A missing entry fails the test.
const cases: Record<string, (call: Call) => Promise<void>> = {
  list_clients: async (call) => {
    const r = await call("list_clients", { limit: 1 });
    assert.ok(Array.isArray(r.items));
  },
  create_client: async (call) => {
    const r = await call("create_client", { name: "__check__ Acme" });
    assert.ok(r.id);
  },
  // ... every other tool
};

const client = await connect();
const { tools } = await client.listTools();

// 1. Every advertised tool is covered, and every case names a real tool.
const advertised = tools.map((t) => t.name).sort();
assert.deepEqual(Object.keys(cases).sort(), advertised);

// 2. Every tool works end to end.
for (const name of advertised) await cases[name](callWith(client));

// 3. Unknown arguments fail before the backend.
for (const tool of tools) {
  const before = await queryCount();
  const r = await client.callTool({ name: tool.name, arguments: { __unknown__: 1 } });
  assert.equal(r.isError, true, `${tool.name} accepted an unknown key`);
  assert.equal(await queryCount(), before, `${tool.name} touched the database first`);
}

// 4. Filter modes show only what they should, and the instructions match.
const readOnly = await (await connect({ readOnly: true, toolsets: null })).listTools();
assert.ok(readOnly.tools.every((t) => t.annotations?.readOnlyHint === true));
for (const set of TOOLSETS) {
  const scoped = await connect({ readOnly: false, toolsets: [set] });
  const names = (await scoped.listTools()).tools.map((t) => t.name);
  assert.ok(names.every((n) => toolsetOf(n) === set));
  const hidden = advertised.filter((n) => !names.includes(n));
  const instructions = scoped.getInstructions() ?? "";
  for (const n of hidden) assert.ok(!instructions.includes(n), `instructions name hidden ${n}`);
  for (const n of hidden) {
    const r = await scoped.callTool({ name: n, arguments: {} });
    assert.equal(r.isError, true, `hidden ${n} can still be called`);
  }
}

// 5. Per permission, with a caller who has it and one who hasn't: the tool list,
//    the call, the rows and the fields. A deactivated caller is refused.

// 6. Every successful write is logged under the connection.
// 7. Cleanup: delete every row whose name starts with __check__.
console.log("mcp-tools: ok");
```

`queryCount` counts queries with the database driver's logger (Drizzle: a `logger` that increments a counter). `callWith` parses the JSON text and returns `{ error }` when `isError` is set.

For Laravel, the same checks as a Pest test: `AppServer::actingAs($user)->tool(CreateInvoice::class, [...])->assertOk()`, `->assertHasErrors()` for unknown keys, and `DB::enableQueryLog()` for "before the backend". Read the tool list from the server class so a new tool without a case fails. `actingAs()->tool()` skips the route middleware, so test a deactivated or revoked caller with a request to the route.

## Report

Print the audit before and after:

| | Before | After |
| --- | --- | --- |
| Tools | | |
| `tools/list` tokens | | |
| Description avg / max | | |
| readOnly / destructive / openWorld hints | | |
