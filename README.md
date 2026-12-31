# TheDiscordList.DSharpPlus

Publish your DSharpPlus bot's server count, cluster heartbeats and application
commands to [TheDiscordList](https://thediscordlist.com) automatically, and
verify its inbound webhooks.

No dependencies beyond DSharpPlus: `HttpClient`, `System.Text.Json` and the
BCL's HMAC do the rest.

```sh
dotnet add package TheDiscordList.DSharpPlus
```

## Quickstart

```csharp
using DSharpPlus;
using TheDiscordList.DSharpPlus;

var client = new DiscordClient(new DiscordConfiguration
{
    Token = Environment.GetEnvironmentVariable("DISCORD_TOKEN"),
    TokenType = TokenType.Bot,
    Intents = DiscordIntents.Guilds,
});

await using var poster = client.AddTheDiscordList(Environment.GetEnvironmentVariable("TDL_TOKEN"));

await client.ConnectAsync();
await Task.Delay(Timeout.Infinite);
```

That is the whole integration, and it is also the recommended production setup.
`new TdlAutoposter(client, token, options)` is the same thing without the
extension method. Either starts three publishers:

| Publisher | What it sends | Cadence |
| --- | --- | --- |
| Stats | `server_count`, `shard_count` | 5s after ready, then every 5 min, debounced on guild create/delete |
| Heartbeat | per-shard status, latency and guild counts | every ~30s, plus an extra beat on any shard's `Ready`, `Resumed`, `SocketOpened` or `SocketClosed`, at least 10s after the last one |
| Commands | your global application commands | once, ~10s after ready; again every 5 min until it lands, after a server error, a rate limit or a failed fetch from Discord |

Your **stats token** is on the listing's manage page, under the API tab. It is
scoped to one listing, so it is the only credential this package needs.
Surrounding whitespace and a pasted `Bearer ` prefix are stripped.

**Call `AddTheDiscordList` before `ConnectAsync()` / `StartAsync()`.** DSharpPlus
exposes no connection state, so the first `Ready` is what starts the publishers
and every shard's status is tracked from its gateway events. With a missing
token, or one with whitespace or non-ASCII characters inside, it warns once and
returns an inert poster — a bad environment variable never takes down a deploy.

## Sharding

Detection reads the client, so the common layouts need no configuration:

| Topology | `server_count` comes from | Stats posted by | Heartbeats |
| --- | --- | --- | --- |
| `DiscordClient` | `client.Guilds.Count` | this process | this process |
| `DiscordShardedClient` | the sum over `client.ShardClients` | this process | this process |
| one `DiscordClient` per process (`ShardId` / `ShardCount`) | your `ServerCount` | shard 0's process | every process, for itself, as cluster `ShardId` of `ShardCount` |

DSharpPlus 4.x's `DiscordShardedClient` always runs every shard in one process,
so it is always cluster 0 of 1.

Every process heartbeats for **itself** on purpose. A manager reporting "all
fine" for a cluster whose host has died is exactly the failure the status page
exists to catch.

DSharpPlus has no cross-process broadcast, so a bot split across processes must
supply the bot-wide total itself, and any layout the table does not cover must
say which cluster it is:

```csharp
var poster = client.AddTheDiscordList(token, new TdlOptions
{
    Cluster = new TdlCluster(Id: 0, Count: 4),
    ServerCount = () => myBus.SumGuildCountsAsync(),
});
```

> **If the cluster count cannot be determined, heartbeats do not start.** The
> API hard-deletes every cluster row whose id is `>= cluster_count` in the
> request, so one process guessing `1` would erase all of its siblings and
> their monitoring history. The heartbeat publisher raises `Disabled` with
> reason `cluster-count-unknown` and logs `TdlOptions.Cluster` as the fix. A
> `Cluster` whose id is not between 0 and its count minus 1 gets the same answer.
> Losing a status page beats losing data.

## Options

```csharp
var poster = client.AddTheDiscordList(token, new TdlOptions
{
    BotId = 161660517914509312, // default: client.CurrentApplication.Id
    BaseUrl = "https://thediscordlist.com/api",

    Stats = { Enabled = true, Interval = TimeSpan.FromMinutes(5), Debounce = TimeSpan.FromSeconds(20), MinGap = TimeSpan.FromSeconds(60) },
    Heartbeat = { Enabled = true, Interval = TimeSpan.FromSeconds(30) },
    Commands = { Enabled = true, PostEmpty = false },

    Cluster = new TdlCluster(0, 1),
    ServerCount = () => Task.FromResult(1234),
    HttpClient = myHttpClient, // proxies; never disposed by the poster
});
```

`MinGap` is a hard floor between two stats requests, and it cannot go below 60
seconds. A join storm, a mass reconnect and a manual `PostStatsAsync()` all route
through it, so the ceiling is structurally one request per minute. `Interval`
never runs faster than `MinGap`. An unchanged count is not re-sent until 30
minutes have passed.

`Commands.PostEmpty` is `false` because posting an empty array **clears** the
command list on your listing. Turn it on only if that is what you mean.

## Events and manual posting

```csharp
poster.Posted += posted => { };     // posted.Publisher, posted.Status
poster.Error += error => { };       // error.Publisher, error.Status, error.Retryable, error.Message
poster.Disabled += disabled => { }; // disabled.Publisher, disabled.Status, disabled.Reason

TdlPostResult result = await poster.PostStatsAsync(); // never throws: { Ok, Status, Skipped }
await poster.PostCommandsAsync();                      // after re-registering commands at runtime
await poster.PostHeartbeatAsync();

await poster.DisposeAsync(); // stops every timer and detaches from the client
```

Logs go to the client's own `ILogger` (`client.Logger`, event id 1900
`TheDiscordList`), so `DiscordConfiguration.LoggerFactory` and
`MinimumLogLevel` apply to them like any other DSharpPlus log line.

Nothing in this package throws at your process. Timer callbacks are wrapped,
the `PostXAsync()` methods always return a result, and a throwing event handler
is logged and contained. Without an `Error` handler, errors are logged instead.

`result.Skipped` names why nothing was sent (`min-gap`, `unchanged`, `suspended`,
`plan`, `not-ready`, …), which is usually correct behaviour rather than a
failure. An explicit `PostXAsync()` also re-arms a publisher that disabled
itself, so you can retry after fixing a token or a bot id without restarting.

## Webhooks

`TdlWebhook.Verify` needs no Discord client, so it also works in a web app that
never connects to Discord.

### ASP.NET Core minimal API

The package carries no ASP.NET Core dependency, so the endpoint is yours to
write — and it is ten lines:

```csharp
app.MapPost("/webhooks/tdl", async (HttpRequest request) =>
{
    using var body = new MemoryStream();
    await request.Body.CopyToAsync(body);
    try
    {
        var webhook = TdlWebhook.Verify(body.ToArray(), request.Headers[TdlWebhook.SignatureHeader], secret);
        await HandleAsync(webhook, request.Headers[TdlWebhook.DeliveryHeader]!); // switch on webhook.Event
        return Results.NoContent();
    }
    catch (TdlWebhookException) { return Results.BadRequest(); }
});
```

`examples/BasicBot` runs exactly this next to a bot, and maps the route only
when `TDL_WEBHOOK_SECRET` is set.

### Verifying by hand

```csharp
try
{
    TdlWebhookEvent webhook = TdlWebhook.Verify(rawBody, signatureHeader, secret);
}
catch (TdlWebhookException exception)
{
    // exception.Code: MissingSignature, MalformedSignature, StaleTimestamp, InvalidSignature, MalformedBody
}
```

`rawBody` must be the exact bytes that arrived, as a `byte[]`/span or a string.
Re-serialising a parsed body can never verify: the sender signs the string it
sends, and a serializer escapes slashes and non-ASCII differently. Read the body
yourself rather than binding it to a model.

`Verify` checks a two-sided 300-second window around the signature's `t`
(tune with `tolerance:`), compares in constant time, and accepts upper-case hex.
An empty or blank `secret` throws `ArgumentException` rather than checking
against an empty key, so a missing environment variable fails closed.

### Events

| Event | Fires for | `DataAs<T>()` |
| --- | --- | --- |
| `listing.bumped` | servers, bots | `TdlListingBumped` |
| `listing.bump_ready` | servers, bots | `TdlListingBumpReady` |
| `listing.upvoted` | servers, bots | `TdlListingUpvoted` |
| `server.joined` | servers only | `TdlServerJoined` |
| `bot.added` | bots | `TdlBotAdded` |
| `bot.stats_reported` | bots | `TdlBotStatsReported` |
| `post.published` | servers, bots | `TdlPostPublished` |
| `bot.incident_opened`, `bot.incident_updated`, `bot.incident_resolved` | bots | `TdlBotIncident` |
| `webhook.ping` | both | `TdlWebhookPing` |

The names are constants on `TdlWebhookEvents`. Every envelope carries `Id`,
`Event`, `CreatedAt`, `Listing` and a raw `Data` element, so an event name this
version does not know still parses.

Two of them are not what their names suggest. `bot.added` is a **click** event,
dispatched on the install hand-off — Discord never tells anyone whether the
install completed. And `bot.stats_reported` is not an echo of your own POST: it
also fires when the owner edits the listing in the web UI, and when the server
forwards your heartbeats' guild counts into stats. `CreatedAt` is
enqueue time, not send time; never use it for freshness.

### Rules for a healthy endpoint

- **Always answer 2xx**, including for `webhook.ping` and for event names you
  do not recognise. The sender disables an endpoint after 10 consecutive failed
  deliveries — about 50 requests over 11.5 hours.
- A disabled endpoint is probed with a `webhook.ping` every 6 hours for 7 days,
  and **a 2xx to that probe re-enables it**.
- **Register an exact `https://` URL with no redirect.** The sender treats 3xx
  as a failure.
- **Deduplicate on `X-TDL-Delivery`** (`TdlWebhook.DeliveryHeader`, equal to
  `webhook.Id`). It is stable across all five retries of one delivery. A manual
  "redeliver" from the UI mints a new id on purpose.
- **Rotating the secret has no grace window.** Deliveries already queued under
  the old secret become unverifiable.
- Answer within 8 seconds; queue slow work and return `204` first.

## Plans, limits and known behaviour

- **Heartbeats need Gold or higher.** On a `403` the heartbeat publisher
  suspends and re-probes every 30 minutes rather than disabling: the plan is
  checked per request, so a bot can gain it mid-run.
- **Stats and commands share a rate limit** of 60 requests a minute per bot. A
  `429` on either suspends both for `Retry-After`, or until `X-RateLimit-Reset`
  without one (60 seconds without either, never more than an hour). Heartbeats
  have a limiter of their own, so they neither start nor honour that suspension: a stale number
  beats a false "down" on your status page.
- **`404` never means "bad token".** It means the id is unknown or belongs to a
  server listing; that publisher disables itself. A `401` is the bad-token
  signal, and it disables every publisher.
- `408`, `425`, `5xx`, timeouts (10 seconds) and network errors retry up to
  three times with jittered exponential backoff, never past the next tick. Any
  other `4xx` is reported once and not retried.
- A scheduled post that gets a `429` retries once the window lifts, if that lands
  before its next tick. A manual `PostXAsync()` returns `throttled` at once, so
  awaiting it never holds a command handler for the length of the window.
- Commands are read with `GetGlobalApplicationCommandsAsync()` (on the lowest
  shard of a sharded client). DSharpPlus 4.x does not model a command's `nsfw`
  flag, so it is not sent.
- A shard reads `connecting` before its first `Ready` and while DSharpPlus
  reconnects it. It reads `disconnected` only when DSharpPlus will not reconnect:
  after `DisconnectAsync()`, with `AutoReconnect` off, or on a close code from
  4001 to 4999. DSharpPlus keeps the first two private, so the package reads its
  configuration by reflection, and an unreadable value counts as reconnecting.
- Without `DiscordIntents.Guilds`, the guild cache stops moving after READY and
  the count silently drifts.

## Requirements

- .NET 8 or later (the package targets `net8.0`; CI also runs it on .NET 10)
- DSharpPlus `>= 4.4.0, < 5.0.0`. DSharpPlus 5 has no stable release on NuGet
  yet (only nightlies and alphas), and its client API is a rewrite; a separate
  major version of this package will follow it.

## Publishing (maintainers)

Releases publish from `.github/workflows/release.yml` on a `v*` tag, using
NuGet trusted publishing (OIDC through `NuGet/login`): no long-lived API key
lives in the repository. The tag must point at a commit on `main` and match
`<Version>` in the csproj, or the workflow stops before publishing.

One-time setup:

1. Sign in to nuget.org with the account that will own `TheDiscordList.DSharpPlus`.
2. Under **Trusted Publishing**, add a GitHub Actions policy: owner
   `TheDiscordList`, repository `integration-dsharpplus`, workflow file
   `release.yml` (no environment).
3. In the repository, add the secret `NUGET_USER` holding that nuget.org
   **profile name** (not the email address).

Each release:

1. Bump `<Version>` in the csproj and move the `Unreleased` notes in
   `CHANGELOG.md` under the new version. Merge that to `main`.
2. `git tag v0.2.2 && git push origin v0.2.2`.
3. The workflow checks the tag, tests, packs with `-p:Version=0.2.2`, exchanges
   its OIDC token for a short-lived key, and pushes the `.nupkg` and `.snupkg`.

## License

MIT
