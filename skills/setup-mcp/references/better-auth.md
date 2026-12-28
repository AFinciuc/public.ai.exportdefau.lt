# Better Auth (Next.js)

Versions the example was written against: `better-auth` 1.7, `@better-auth/mcp` 1.7, `@modelcontextprotocol/sdk` 1.32, zod 4. Check them against the installed versions before copying.

## Auth plugin

```ts
// lib/auth/server.ts
import { mcp } from "@better-auth/mcp";
import { jwt } from "better-auth/plugins";

export const mcpResourceUrl = () => `${appUrl()}/api/mcp`;

export const auth = betterAuth({
  // ...
  plugins: [
    jwt({ disableSettingJwtHeader: true }),
    mcp({
      loginPage: "/login",
      consentPage: "/oauth/consent",
      resource: mcpResourceUrl(),
      // Agents register themselves; consent still needs a signed-in user.
      allowDynamicClientRegistration: true,
      allowUnauthenticatedClientRegistration: true,
      // Agents call back to http://localhost, which only native clients may use.
      clientRegistrationDefaultApplicationType: "infer",
    }),
  ],
});
```

Rate-limit the registration and sign-in endpoints; registration is public by design.

## Connections

The OAuth tables say which client holds a token; the app's own table says which connection the user named and whether it was revoked. Tokens are JWTs checked without the database, so the route checks this table on every call.

```ts
// db/schema/mcp-connections.ts
export const mcpConnections = pgTable("mcp_connections", {
  id: uuid("id").primaryKey().defaultRandom(),
  oauthClientId: text("oauth_client_id").notNull().unique(),
  userId: text("user_id").notNull().references(() => user.id),
  name: text("name").notNull(),       // given on the consent screen
  agent: text("agent"),               // the name the client registered
  lastUsedAt: timestamp("last_used_at"),
  revokedAt: timestamp("revoked_at"),
  createdAt: timestamp("created_at").notNull().defaultNow(),
});
```

```ts
// lib/auth/mcp.ts
export type Caller = Pick<typeof user.$inferSelect, "id" | "email" | "role">; // role: the app's own column
export type McpConnection = { id: string; name: string; user: Caller };

export async function activeMcpConnection(clientId: unknown, userId: unknown): Promise<McpConnection | null> {
  if (typeof clientId !== "string" || typeof userId !== "string") return null;
  const [row] = await db
    .select({
      id: mcpConnections.id,
      name: mcpConnections.name,
      user: { id: user.id, email: user.email, role: user.role },
    })
    .from(mcpConnections)
    .innerJoin(user, eq(user.id, mcpConnections.userId))
    .where(and(
      eq(mcpConnections.oauthClientId, clientId),
      eq(mcpConnections.userId, userId),
      isNull(mcpConnections.revokedAt),
    ));
  if (!row || !canUseMcp(row.user.email)) return null; // the app's own policy
  return row;
}

/** Final: tokens stop working and the client's registration is disabled. */
export async function revokeMcpConnection(id: string, userId: string) {
  return db.transaction(async (tx) => {
    const [connection] = await tx
      .update(mcpConnections)
      .set({ revokedAt: new Date() })
      .where(and(eq(mcpConnections.id, id), eq(mcpConnections.userId, userId), isNull(mcpConnections.revokedAt)))
      .returning({ id: mcpConnections.id, name: mcpConnections.name, clientId: mcpConnections.oauthClientId });
    if (!connection) return null;
    await tx.update(oauthClient).set({ disabled: true }).where(eq(oauthClient.clientId, connection.clientId));
    await tx.delete(oauthAccessToken).where(eq(oauthAccessToken.clientId, connection.clientId));
    await tx.delete(oauthRefreshToken).where(eq(oauthRefreshToken.clientId, connection.clientId));
    return connection;
  });
}
```

The consent page (`/oauth/consent`) asks for a name, calls `saveMcpConnection({ clientId, userId, name })`, then accepts the consent. Settings lists the connections with `lastUsedAt` and a revoke button. Both log to the activity log.

## Route

```ts
// app/api/mcp/route.ts
import { requireMcpAuth } from "@better-auth/mcp";
import { WebStandardStreamableHTTPServerTransport } from "@modelcontextprotocol/sdk/server/webStandardStreamableHttp.js";

function revoked(): Response {
  const metadata = `${appUrl()}/.well-known/oauth-protected-resource/api/mcp`;
  return Response.json(
    { jsonrpc: "2.0", error: { code: -32000, message: "This connection was revoked." }, id: null },
    { status: 401, headers: { "WWW-Authenticate": `Bearer error="invalid_token", resource_metadata="${metadata}"` } },
  );
}

const handler = requireMcpAuth(
  auth,
  async (request, claims) => {
    const connection = await activeMcpConnection(claims.azp, claims.sub);
    if (!connection) return revoked();
    await markMcpConnectionUsed(connection.id);
    const server = createMcpServer(connection, filtersFrom(new URL(request.url)));
    const transport = new WebStandardStreamableHTTPServerTransport({
      sessionIdGenerator: undefined, // stateless: a new server per request
      enableJsonResponse: true,
    });
    await server.connect(transport);
    return transport.handleRequest(request);
  },
  { resource: mcpResourceUrl() },
);

export { handler as GET, handler as POST, handler as DELETE };
```

## Server, scoping and logging

Each tool is declared once with its toolset and kind; the server registers only what the caller may see, and writes the `instructions` from that list.

```ts
// mcp/server.ts
type Kind = "read" | "write" | "delete";
type ToolDef = {
  name: string;
  toolset: Toolset;
  kind: Kind;
  permission: Permission;           // checked by can(), the app's own policy
  enabled?: () => boolean;          // e.g. receipts only with storage configured
  description: string;              // < 250 characters
  input: z.ZodObject;               // z.strictObject: unknown keys are refused
  run: (args: never, user: Caller) => Promise<unknown>; // rules about one record: check user here
};

export type Filters = { readOnly: boolean; toolsets: Toolset[] | null };

export function filtersFrom(url: URL): Filters {
  const toolsets = url.searchParams.get("toolsets")?.split(",").filter(isToolset) ?? null;
  return { readOnly: url.searchParams.get("read_only") === "true", toolsets };
}

export function visibleTools(user: Caller, filters: Filters): ToolDef[] {
  return TOOLS.filter((t) =>
    can(user, t.permission) &&
    (t.enabled?.() ?? true) &&
    !(filters.readOnly && t.kind !== "read") &&
    (!filters.toolsets || filters.toolsets.includes(t.toolset)));
}

export function createMcpServer(connection: McpConnection, filters: Filters) {
  const tools = visibleTools(connection.user, filters); // the rest isn't registered, so a call to it fails too
  const server = new McpServer(
    { name: "acme", version: "1.0.0" },
    { instructions: instructionsFor(tools) }, // names only these tools
  );
  for (const tool of tools) {
    server.registerTool(
      tool.name,
      {
        description: tool.description,
        inputSchema: tool.input,
        annotations: {
          readOnlyHint: tool.kind === "read",
          destructiveHint: tool.kind === "delete",
          openWorldHint: false,
        },
      },
      async (args) => {
        try {
          const result = await tool.run(args as never, connection.user);
          if (tool.kind !== "read") {
            await logActivity({
              entityType: "connection",
              entityId: connection.id,
              description: `${connection.name}: ${tool.name} ${JSON.stringify(args).slice(0, 500)}`,
            });
          }
          return { content: [{ type: "text", text: compact(result) }] };
        } catch (error) {
          return { isError: true, content: [{ type: "text", text: messageFor(error) }] };
        }
      },
    );
  }
  return server;
}
```

`compact` drops nulls and internal fields, prints JSON without indentation, and cuts at 25k characters with a note that says which `offset` to ask for next.

The SDK adds `$schema` and `execution` to each tool in `tools/list`. Strip them in a wrapped `tools/list` handler; the SDK refuses a second handler for the same method, so replace it on the underlying `server.server` before `connect`, and check the audit numbers after.

## Roles with the admin plugin

The admin plugin adds `role`, `banned` and `banExpires` to the user. Pass it the roles: `admin({ ac, roles })`.

```ts
// lib/auth/access.ts
import { createAccessControl } from "better-auth/plugins/access";
import { adminAc, defaultStatements } from "better-auth/plugins/admin/access";

export const ac = createAccessControl({ ...defaultStatements, invoices: ["view", "view_amounts", "view_all"] });
export const roles = {
  admin: ac.newRole({ ...adminAc.statements, invoices: ["view", "view_amounts", "view_all"] }), // adminAc: may still manage users
  viewer: ac.newRole({ invoices: ["view"] }),
  user: ac.newRole({ invoices: [] }), // the default after sign-up
};

export type Permission = Parameters<typeof roles.admin.authorize>[0];

// The documented auth.api.userHasPermission is async; authorize gives the same answer without it.
export const can = (user: Caller, permission: Permission) =>
  (user.role ?? "").split(",").some((r) => roles[r as keyof typeof roles]?.authorize(permission).success);
```

```ts
// lib/invoices.ts — the app's own list page uses the same filter
export const visibleTo = (user: Caller) =>
  can(user, { invoices: ["view_all"] }) ? undefined : eq(invoices.userId, user.id); // undefined: every row
```

```ts
// in the list_invoices tool
permission: { invoices: ["view"] },
run: async ({ limit }: { limit: number }, user) => {
  const amounts = can(user, { invoices: ["view_amounts"] });
  return { items: await db.select({
    id: invoices.id,
    number: invoices.number,
    ...(amounts && { amount: invoices.amount }),
  }).from(invoices).where(visibleTo(user)).limit(limit) };
},
```

Better Auth checks a ban only at sign-in, so a banned user's token keeps working. Add this to the `where` in `activeMcpConnection`:

```ts
or(isNull(user.banned), not(user.banned), lt(user.banExpires, new Date())),
```

## Client

```bash
claude mcp add --scope user --transport http acme https://app.example.com/api/mcp
```

The first call opens the browser: sign in, name the connection, allow.
