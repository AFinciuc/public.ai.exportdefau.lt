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

For Laravel, list the tools with `php artisan mcp:inspector mcp`, or post `tools/list` to the route with the token of a user who may use every tool, and run the same counts over the JSON. Laravel returns 15 tools per page by default: follow `nextCursor` until it is gone, or the counts miss the rest.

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

### Laravel

The same checks as a Pest test, for the server in [laravel-passport.md](laravel-passport.md). Every call goes through the route with a real token: `AppServer::actingAs($user)->tool(...)` skips the middleware, so it would pass for a deactivated or revoked caller.

```php
// tests/Feature/McpTest.php, with RefreshDatabase
use App\Actions\RevokeAgentConnection;
use App\Models\{AgentConnection, Client, Invoice, User};
use Illuminate\Support\Facades\DB;
use Illuminate\Testing\TestResponse;
use Laravel\Passport\ClientRepository;
use Spatie\Permission\Models\Permission;

const PERMISSIONS = ['invoices.view', 'invoices.view_all', 'invoices.view_amounts', 'invoices.create'];

beforeEach(function () {
    foreach (PERMISSIONS as $name) Permission::create(['name' => $name, 'guard_name' => 'web']);
});

/** A user with these permissions and a named connection. Returns the user and a real token. */
function caller(array $permissions = PERMISSIONS): array
{
    $user = User::factory()->create()->givePermissionTo($permissions);
    $client = app(ClientRepository::class)->createPersonalAccessGrantClient('pest');
    AgentConnection::create([
        'user_id' => $user->id, 'oauth_client_id' => $client->id, 'label' => 'Pest', 'agent' => 'pest',
    ]);

    return [$user, $user->createToken('pest', ['mcp:use'])->accessToken];
}

function mcp(string $token, string $method, array $params = [], string $query = ''): TestResponse
{
    app('auth')->forgetGuards(); // or the second call reuses the first caller

    return test()->withToken($token)->postJson("/mcp{$query}", [
        'jsonrpc' => '2.0', 'id' => 1, 'method' => $method, 'params' => (object) $params,
    ]);
}

function callTool(string $token, string $name, array $arguments = []): TestResponse
{
    return mcp($token, 'tools/call', ['name' => $name, 'arguments' => (object) $arguments]);
}

/** Every page of tools/list. */
function toolNames(string $token, string $query = ''): array
{
    $names = [];
    $cursor = null;
    do {
        $page = mcp($token, 'tools/list', array_filter(['cursor' => $cursor]), $query)->assertOk()->json('result');
        array_push($names, ...array_column($page['tools'], 'name'));
    } while ($cursor = $page['nextCursor'] ?? null);

    return $names;
}

function instructions(string $token, string $query = ''): string
{
    return mcp($token, 'initialize', [
        'protocolVersion' => '2025-06-18', 'capabilities' => (object) [], 'clientInfo' => ['name' => 'pest', 'version' => '1'],
    ], $query)->assertOk()->json('result.instructions') ?? '';
}

// One entry per tool: the arguments of a call that works. A tool without an entry fails the test.
function cases(User $user): array
{
    $client = Client::create(['name' => 'Acme', 'user_id' => $user->id]);
    $invoice = Invoice::create(['number' => 'A1', 'amount' => 10, 'user_id' => $user->id, 'client_id' => $client->id]);

    return [
        'list_invoices' => ['limit' => 1],
        'get_invoice' => ['id' => (string) $invoice->id],
        'create_invoice' => [
            'client_id' => (string) $client->id,
            'items' => [['description' => 'Work', 'quantity' => 1, 'unit_price' => 10]],
        ],
        'delete_draft_invoice' => ['id' => (string) $invoice->id],
    ];
}

it('covers every tool, and every tool works', function () {
    [$user, $token] = caller();
    $cases = cases($user);

    expect(toolNames($token))->toEqualCanonicalizing(array_keys($cases));
    foreach ($cases as $name => $arguments) {
        expect(callTool($token, $name, $arguments)->json('result.isError'))->toBeFalse($name);
    }
    $this->assertDatabaseHas('activity_log', ['description' => 'Pest: create_invoice']);
});

it('has strict schemas and refuses unknown arguments before the backend', function () {
    [, $token] = caller();

    foreach (mcp($token, 'tools/list')->json('result.tools') as $tool) {
        expect($tool['inputSchema']['additionalProperties'] ?? null)->toBeFalse($tool['name']);

        DB::flushQueryLog();
        DB::enableQueryLog();
        $result = callTool($token, $tool['name'], ['__unknown__' => 1])->json('result');
        $touched = array_filter(array_column(DB::getQueryLog(), 'query'), fn ($sql) => preg_match('/"(invoices|clients)"/', $sql));

        expect($result['isError'])->toBeTrue($tool['name'])
            ->and($result['content'][0]['text'])->toContain('__unknown__')
            ->and($touched)->toBeEmpty();
    }
});

it('hides and refuses what the caller may not do', function () {
    [, $token] = caller(['invoices.view']);

    expect(toolNames($token))->toEqualCanonicalizing(['list_invoices', 'get_invoice'])
        ->and(instructions($token))->toContain('list_invoices')->not->toContain('create_invoice');
    callTool($token, 'create_invoice')->assertJsonPath('error.code', -32602);
});

it('narrows on the URL', function () {
    [, $token] = caller();

    expect(toolNames($token, '?read_only=true'))->toEqualCanonicalizing(['list_invoices', 'get_invoice'])
        ->and(instructions($token, '?read_only=true'))->not->toContain('create_invoice');
});

it('leaves out rows and fields the caller may not see', function () {
    [$user, $token] = caller(['invoices.view']);
    Invoice::create(['number' => 'MINE', 'amount' => 10, 'user_id' => $user->id]);
    Invoice::create(['number' => 'THEIRS', 'amount' => 10, 'user_id' => User::factory()->create()->id]);

    $rows = json_decode(callTool($token, 'list_invoices')->json('result.content.0.text'), true);

    expect(array_column($rows, 'number'))->toBe(['MINE'])
        ->and($rows[0])->not->toHaveKey('amount');
});

it('refuses a deactivated caller', function () {
    [$user, $token] = caller();
    mcp($token, 'tools/list')->assertOk();

    $user->update(['is_active' => false]);

    mcp($token, 'tools/list')->assertForbidden();
});

it('refuses a revoked connection, and its token too', function () {
    [$user, $token] = caller();
    app(RevokeAgentConnection::class)->handle(AgentConnection::sole());

    mcp($token, 'tools/list')->assertUnauthorized();
    expect($user->tokens()->where('revoked', false)->exists())->toBeFalse();
});
```

A personal access token stands in for the browser consent here. Test the consent screen and the refresh token once by hand: connect a client, revoke it, and see the next call fail.

## Report

Print the audit before and after:

| | Before | After |
| --- | --- | --- |
| Tools | | |
| `tools/list` tokens | | |
| Description avg / max | | |
| readOnly / destructive / openWorld hints | | |
