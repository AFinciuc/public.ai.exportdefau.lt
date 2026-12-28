# Hosting

The server is a route in the app, so it runs where the app runs. Don't create a second host for it: that needs a second copy of the models, policies and secrets.

## Any host

- **Public over HTTPS.** claude.ai and Claude Desktop connect from Anthropic's servers, so they can't reach localhost or a host behind a VPN. Behind a firewall, allow [Anthropic's outbound IP addresses](https://platform.claude.com/docs/en/api/ip-addresses). Claude Code connects from the user's own machine.
- **Fast enough to sign in.** Claude waits [10 seconds for discovery, registration and token calls, and 30 for a refresh](https://claude.com/docs/connectors/building/authentication). A host that sleeps when idle can miss that.
- **The same keys after every deploy.** New Passport keys sign out every agent. Keep them out of the release, or load them [from the environment](https://laravel.com/docs/13.x/passport#loading-keys-from-the-environment).
- **A shared cache.** With more than one instance, rate limits only add up in a shared store such as Redis or the database.
- **The right URL behind a proxy.** TLS often ends at a load balancer. Without [trusted proxies](https://laravel.com/docs/13.x/requests#configuring-trusted-proxies), Laravel can advertise `http://` URLs in the OAuth metadata, and sign-in fails.

```php
// bootstrap/app.php, in withMiddleware()
// '*' only when the app can't be reached around the proxy; otherwise list the proxy's addresses.
$middleware->trustProxies(at: '*');
```

After the first deploy, check that every URL in these responses starts with `https://`. Then connect each client.

```bash
curl https://app.example.com/.well-known/oauth-protected-resource/mcp
curl https://app.example.com/.well-known/oauth-authorization-server
```

## A managed platform or your own server

An app that already runs somewhere stays there. Read the host from the repo, or ask the user. For a new app:

| | Managed platform | Own server |
| --- | --- | --- |
| Fits when | The database is managed and uploads are in object storage | The app needs a local disk, SQLite or its own server setup |
| Disk | Often lost on every deploy; check the platform's limits | Stays |
| Passport keys | `PASSPORT_PRIVATE_KEY` and `PASSPORT_PUBLIC_KEY` as encrypted variables | Key files outside the release folder, or the same variables |
| Migrations | A job before each deploy | A step in the deploy script |
| Scheduler | Cron may not run every minute; if so, run `php artisan schedule:work` in a worker | Normal cron, every minute |
| Maintenance | The platform patches the server | You patch PHP, the web server and TLS |
