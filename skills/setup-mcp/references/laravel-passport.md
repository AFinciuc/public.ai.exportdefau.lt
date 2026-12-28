# Laravel with Passport

Laravel 13, `laravel/mcp` and `laravel/passport`. Facts below are from the Laravel 13 MCP docs; check them against the installed versions before copying.

## Install

```bash
composer require laravel/mcp
php artisan vendor:publish --tag=ai-routes
php artisan install:api --passport
php artisan vendor:publish --tag=mcp-views
```

The `User` model uses `Laravel\Passport\HasApiTokens` and implements `Laravel\Passport\Contracts\OAuthenticatable`. The `api` guard uses the `passport` driver.

```php
// app/Providers/AppServiceProvider.php
public function boot(): void
{
    Passport::authorizationView(fn ($parameters) => view('mcp.authorize', $parameters));

    // is_active and is_external are placeholders for the app's own rule
    Gate::define('use-mcp', fn (User $user): bool => $user->is_active && ! $user->is_external);
}
```

Add a "Name this connection" field to the published `mcp.authorize` view and post the form to your own controller (below), which then approves.

## Routes

```php
// routes/ai.php
use App\Http\Middleware\TouchAgentConnection;
use App\Mcp\Servers\AppServer;
use Illuminate\Support\Facades\Route;
use Laravel\Mcp\Facades\Mcp;

// Registration is public by the MCP spec: throttle it.
Route::middleware('throttle:10,1')->group(fn () => Mcp::oauthRoutes());

Mcp::web('/mcp', AppServer::class)
    ->middleware(['auth:api', TouchAgentConnection::class, 'throttle:mcp']);
```

`Mcp::oauthRoutes()` advertises one scope, `mcp:use`; Laravel MCP doesn't support custom scopes. Permissions live in the app's policies, called from each tool.

## Connections

```php
// database/migrations/xxxx_create_agent_connections_table.php
Schema::create('agent_connections', function (Blueprint $table) {
    $table->id();
    $table->foreignId('user_id')->constrained()->cascadeOnDelete();
    $table->uuid('oauth_client_id');
    $table->string('label');        // from the consent screen
    $table->string('agent');        // the client's registered name
    $table->timestamp('last_used_at')->nullable();
    $table->timestamps();
    $table->unique(['user_id', 'oauth_client_id']);
});
```

```php
// app/Http/Controllers/ApproveAgentController.php
public function __invoke(ApproveAgentRequest $request, ConnectAgent $connect, ApproveAuthorizationController $passport)
{
    $connect->handle($request->user(), $request->clientId(), $request->validated('label'));

    return $passport->approve($request);
}
```

```php
// app/Actions/ConnectAgent.php
public function handle(User $user, string $clientId, string $label): AgentConnection
{
    $connection = AgentConnection::updateOrCreate(
        ['user_id' => $user->id, 'oauth_client_id' => $clientId],
        ['label' => $label, 'agent' => Passport::client()->find($clientId)->name],
    );
    activity()->performedOn($connection)->log('agent.connected');

    return $connection;
}
```

```php
// app/Http/Middleware/TouchAgentConnection.php
public function handle(Request $request, Closure $next): Response
{
    $connection = AgentConnection::forToken($request->user()->token())->first();
    abort_unless($connection, 401); // revoked: the agent must consent again
    abort_unless($request->user()->can('use-mcp'), 403); // inactive or external users

    if (! $connection->last_used_at?->gt(now()->subMinute())) {
        $connection->forceFill(['last_used_at' => now()])->saveQuietly();
    }
    Context::addHidden('agent_connection', $connection);

    return $next($request);
}
```

```php
// app/Actions/RevokeAgentConnection.php
public function handle(AgentConnection $connection): void
{
    DB::transaction(function () use ($connection) {
        $tokens = $connection->user->tokens()
            ->where('client_id', $connection->oauth_client_id)
            ->where('revoked', false)
            ->get();

        foreach ($tokens as $token) {
            $token->revoke();
            app(RefreshTokenRepository::class)->revokeRefreshTokensByAccessTokenId($token->id);
        }

        $connection->delete();
        activity()->performedOn($connection)->log('agent.revoked');
    });
}
```

## Server

```php
// app/Mcp/Servers/AppServer.php
#[Name('app')]
#[Version('1.0.0')]
class AppServer extends Server
{
    protected array $tools = [
        ListInvoices::class,
        GetInvoice::class,
        CreateInvoice::class,
        DeleteDraftInvoice::class,
    ];
}
```

Write the `instructions` from the tools that will be shown, not as a fixed attribute, so they never name a hidden tool.

## A tool

```php
// app/Mcp/Tools/Concerns/Scoped.php — role check and opt-in narrowing for every tool
trait Scoped
{
    abstract protected function toolset(): string;

    // Rules that need an argument stay in handle(): tools/list has none.
    abstract protected function allows(User $user): bool;

    // False: the tool is unlisted and can't be called.
    public function shouldRegister(Request $request): bool
    {
        if (! $this->allows($request->user())) return false;

        $http = request();
        if ($http->boolean('read_only') && ! ($this->annotations()['readOnlyHint'] ?? false)) return false;
        $toolsets = array_filter(explode(',', (string) $http->query('toolsets')));

        return ! $toolsets || in_array($this->toolset(), $toolsets, true);
    }
}
```

```php
// app/Mcp/Tools/CreateInvoice.php
#[Name('create_invoice')]
#[Description('Create a draft invoice for a client. Use update_draft_invoice to change one. Due date follows the client\'s payment terms.')]
#[IsReadOnly(false)]
#[IsDestructive(false)]
#[IsOpenWorld(false)]
class CreateInvoice extends Tool
{
    use Scoped;

    protected function toolset(): string { return 'invoices'; }

    protected function allows(User $user): bool { return $user->can('create', Invoice::class); }

    public function schema(JsonSchema $schema): array
    {
        return [
            'client_id' => $schema->string()->required(),
            'issue_date' => $schema->string()->format('date'),
            'items' => $schema->array()->items($schema->object([
                'description' => $schema->string()->required(),
                'quantity' => $schema->number()->required(),
                'unit_price' => $schema->number()->min(0)->required(),
            ]))->required(),
        ];
    }

    public function handle(Request $request, CreateDraftInvoice $create): Response
    {
        $unknown = array_diff(array_keys($request->all()), ['client_id', 'issue_date', 'items']);
        if ($unknown) {
            return Response::error('Unknown arguments: '.implode(', ', $unknown));
        }

        $client = Client::find($request->get('client_id'));
        if (! $client || ! $request->user()->can('createInvoice', $client)) {
            return Response::error('Client not found.');
        }

        $invoice = $create->handle($client, $request->validate([
            'issue_date' => ['nullable', 'date'],
            'items' => ['required', 'array', 'min:1'],
            'items.*.description' => ['required', 'string'],
            'items.*.quantity' => ['required', 'numeric'],
            'items.*.unit_price' => ['required', 'numeric', 'min:0'],
        ]));

        $connection = Context::getHidden('agent_connection');
        activity()->performedOn($invoice)->withProperties(['input' => $request->all()])
            ->log("{$connection->label}: create_invoice");

        return Response::text(json_encode(InvoiceResource::make($invoice)->resolve()));
    }
}
```

The unknown-key check and the logging repeat in every tool: move them into a base `AppTool` once the second tool needs them.

## Roles with spatie/laravel-permission

```php
// app/Models/User.php
use HasApiTokens, HasRoles;

// auth:api makes `api` the default guard, so permissions created for `web` are all denied without this.
protected string $guard_name = 'web';
```

`AppServer::actingAs()` skips `auth:api` and passes without that line, so test permissions with a request to the route.

```php
// app/Models/Invoice.php — the app's own list page uses the same scope
#[Scope]
protected function visibleTo(Builder $query, User $user): void
{
    if (! $user->can('invoices.view_all')) $query->where('user_id', $user->id);
}
```

```php
// app/Mcp/Tools/ListInvoices.php
protected function allows(User $user): bool { return $user->can('invoices.view'); }

public function handle(Request $request): Response
{
    $amounts = $request->user()->can('invoices.view_amounts');

    return Response::text(Invoice::visibleTo($request->user())->limit(50)->get()->map(fn (Invoice $invoice) => [
        'id' => $invoice->id,
        'number' => $invoice->number,
        ...($amounts ? ['amount' => $invoice->amount] : []),
    ])->toJson());
}
```

## Client

```bash
claude mcp add --scope user --transport http app https://app.example.com/mcp
```

`php artisan mcp:inspector mcp` opens the MCP Inspector against the route.
