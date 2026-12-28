# Laravel with Passport

Laravel 13, `laravel/mcp` and `laravel/passport`. The invoice app below is an example: take names, permissions, redirect URLs, lifetimes and limits from the [context step](../SKILL.md#context). The code ran on `laravel/mcp` 1 and `laravel/passport` 13; check it against the installed versions before copying.

## Install

```bash
composer require laravel/mcp spatie/laravel-permission spatie/laravel-activitylog
php artisan vendor:publish --tag=ai-routes
php artisan install:api --passport
php artisan vendor:publish --tag=mcp-views
php artisan vendor:publish --tag=mcp-config
```

The examples use the two Spatie packages for roles and for the activity log; both also need their migrations published. Leave out what the app already has its own version of, and replace the `activity()` calls with the app's own log.

`install:api` leaves three things to do by hand: the `User` model uses `Laravel\Passport\HasApiTokens`, it implements `Laravel\Passport\Contracts\OAuthenticatable`, and `config/auth.php` gets an `api` guard with the `passport` driver and the `users` provider.

```php
// config/mcp.php
// The default ['*'] lets anyone register a client that sends the code to their own site.
// List only the clients the user named. claude.ai and Claude Desktop use the first entry, Claude Code the second, on any port.
'redirect_domains' => ['https://claude.ai', 'http://localhost'],
```

```php
// app/Providers/AppServiceProvider.php
public function boot(): void
{
    Passport::authorizationView(fn ($parameters) => view('mcp.authorize', $parameters));

    // is_active and is_external are placeholders for the app's own rule
    Gate::define('use-mcp', fn (User $user): bool => $user->is_active && ! $user->is_external);

    // Passport's default is one year for both. The client refreshes on its own.
    Passport::tokensExpireIn(CarbonInterval::hour());
    Passport::refreshTokensExpireIn(CarbonInterval::days(30));

    // Without this, 'throttle:mcp' answers every call with a 500.
    RateLimiter::for('mcp', fn (Request $request) => Limit::perMinute(60)->by($request->user()?->id ?: $request->ip()));

    // Registration is public by the MCP spec: throttle it. Not the discovery GETs in the same group:
    // one sign-in makes several, and claude.ai users share Anthropic's IP addresses.
    RateLimiter::for('mcp-oauth', fn (Request $request) => $request->isMethod('POST')
        ? Limit::perMinute(10)->by($request->ip())
        : Limit::none());
}
```

## Routes

```php
// routes/ai.php
use App\Http\Middleware\TouchAgentConnection;
use App\Mcp\Servers\AppServer;
use Illuminate\Support\Facades\Route;
use Laravel\Mcp\Facades\Mcp;

Route::middleware('throttle:mcp-oauth')->group(fn () => Mcp::oauthRoutes());

Mcp::web('/mcp', AppServer::class)
    ->middleware(['auth:api', TouchAgentConnection::class, 'throttle:mcp']);
```

`Mcp::oauthRoutes()` advertises one scope, `mcp:use`; Laravel MCP doesn't support custom scopes. Permissions live in the app's policies, called from each tool.

```php
// routes/web.php
Route::post('/oauth/agents', ApproveAgentController::class)->middleware('auth')->name('agents.approve');
```

## Consent screen

In the published view, point the approve form at that route and add a name field above the two buttons. The deny form stays as it is.

```blade
{{-- resources/views/mcp/authorize.blade.php --}}
<label for="label" class="text-sm font-medium">{{ __('Name this connection') }}</label>
<input id="label" name="label" form="authorizeForm" required maxlength="60" value="{{ old('label', $client->name) }}"
    class="w-full rounded-md border bg-background px-3 py-2 text-sm">
@error('label') <p class="text-sm text-destructive">{{ $message }}</p> @enderror

<form method="POST" action="{{ route('agents.approve') }}" class="flex-1" id="authorizeForm">
```

```php
// app/Http/Requests/ApproveAgentRequest.php
public function rules(): array
{
    return [
        'client_id' => ['required', 'uuid', Rule::exists('oauth_clients', 'id')->where('revoked', false)],
        'label' => ['required', 'string', 'max:60'],
    ];
}
```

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
// app/Models/AgentConnection.php
protected $fillable = ['user_id', 'oauth_client_id', 'label', 'agent'];

protected $casts = ['last_used_at' => 'datetime'];

public function user(): BelongsTo
{
    return $this->belongsTo(User::class);
}

#[Scope]
protected function forToken(Builder $query, AccessToken $token): void
{
    $query->where('user_id', $token->oauth_user_id)->where('oauth_client_id', $token->oauth_client_id);
}
```

```php
// app/Http/Controllers/ApproveAgentController.php
public function __invoke(
    ApproveAgentRequest $request,
    ConnectAgent $connect,
    ApproveAuthorizationController $passport,
    ResponseInterface $psrResponse, // Psr\Http\Message
): Response {
    // Passport checks auth_token and throws, so a refused approval leaves no connection behind.
    $response = $passport->approve($request, $psrResponse);
    $connect->handle($request->user(), $request->validated('client_id'), $request->validated('label'));

    return $response;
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
            $token->refreshToken?->revoke();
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

    // The default page holds 15 tools; a client that reads one page misses the rest. 50 is the maximum.
    public int $defaultPaginationLength = 50;

    // Per tool, only what its description can't say. A hidden tool takes its line with it.
    private const GUIDE = [
        'list_invoices' => 'Find an invoice with list_invoices before you read or change it.',
        'create_invoice' => 'create_invoice makes a draft; a person sends it from the app.',
    ];

    public function createContext(): ServerContext
    {
        $context = parent::createContext();
        $visible = $context->tools()->map(fn (Tool $tool): string => $tool->name())->all();
        $context->instructions = implode("\n", Arr::only(self::GUIDE, $visible));

        return $context;
    }
}
```

Don't use the `#[Instructions]` attribute: its text is fixed, so it names tools the caller can't see.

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
// app/Mcp/Tools/AppTool.php
abstract class AppTool extends Tool
{
    use Scoped;

    // Laravel MCP leaves the schema open and passes unknown keys on to handle().
    public function toArray(): array
    {
        $tool = parent::toArray();
        $tool['inputSchema']['additionalProperties'] = false;

        return $tool;
    }

    // The first line of every handle().
    protected function rejectUnknown(Request $request): ?Response
    {
        $known = array_keys((array) $this->toArray()['inputSchema']['properties']);
        $unknown = array_diff(array_keys($request->all()), $known);

        return $unknown ? Response::error('Unknown arguments: '.implode(', ', $unknown)) : null;
    }

    // Every successful write.
    protected function record(Request $request, Model $subject): void
    {
        $connection = Context::getHidden('agent_connection');
        activity()->performedOn($subject)->withProperties(['input' => $request->all()])
            ->log("{$connection->label}: {$this->name()}");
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
class CreateInvoice extends AppTool
{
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
            ])->withoutAdditionalProperties())->required(),
        ];
    }

    public function handle(Request $request, CreateDraftInvoice $create): Response
    {
        if ($error = $this->rejectUnknown($request)) return $error;

        $client = Client::find($request->get('client_id'));
        if (! $client || ! $request->user()->can('createInvoice', $client)) {
            return Response::error('Client not found.');
        }

        $invoice = $create->handle($client, $request->validate([
            'issue_date' => ['nullable', 'date'],
            'items' => ['required', 'array', 'min:1'],
            'items.*' => ['array:description,quantity,unit_price'], // refuses other keys
            'items.*.description' => ['required', 'string'],
            'items.*.quantity' => ['required', 'numeric'],
            'items.*.unit_price' => ['required', 'numeric', 'min:0'],
        ]));

        $this->record($request, $invoice);

        return Response::text(json_encode(InvoiceResource::make($invoice)->resolve()));
    }
}
```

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
// app/Mcp/Tools/ListInvoices.php, extends AppTool
protected function allows(User $user): bool { return $user->can('invoices.view'); }

public function schema(JsonSchema $schema): array
{
    return [
        'limit' => $schema->integer()->min(1)->max(100)->default(50),
        'offset' => $schema->integer()->min(0)->default(0),
    ];
}

public function handle(Request $request): Response
{
    if ($error = $this->rejectUnknown($request)) return $error;

    $page = $request->validate(['limit' => ['integer', 'between:1,100'], 'offset' => ['integer', 'min:0']]);
    $amounts = $request->user()->can('invoices.view_amounts');

    $invoices = Invoice::visibleTo($request->user())
        ->orderByDesc('id') // a fixed order, or pages overlap
        ->offset($page['offset'] ?? 0)
        ->limit($page['limit'] ?? 50)
        ->get();

    return Response::text($invoices->map(fn (Invoice $invoice) => [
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
