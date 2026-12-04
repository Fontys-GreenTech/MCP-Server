# Architecture

How the code is organised and what happens on startup, on a file change and on a tool call.
For the YAML options see [configuration.md](configuration.md).

## Projects

| Project | Type | Role |
|---|---|---|
| `McpServer` | Console app | Entry point only: `await McpProxyServer.RunAsync(args);`. Holds `appsettings.json` and the `Dockerfile`. |
| `HttpMcpProxy` | Class library | Everything else. References `ModelContextProtocol.AspNetCore` 2.4, `YamlDotNet` and the ASP.NET Core shared framework. |

## Code map

```
HttpMcpProxy/
├── McpProxyServer.cs           Public entry point. Chooses HTTP or stdio, registers services in DI.
├── Configuration/              Pure loading: files in, validated definitions out (no I/O to APIs)
│   ├── YamlJson.cs             YAML -> System.Text.Json JsonNode (plain scalars typed, quoted ones stay strings)
│   ├── Interpolator.cs         ${VAR}, ${VAR:-x}, ${file:...}, .env parsing, per-request built-ins
│   ├── Models.cs               Typed config classes (snake_case binding) and EffectiveSettings
│   ├── JsonHelpers.cs          Deep merge, binding with error context, glob matching
│   ├── JsonPath.cs             The small JSONPath subset used by select/items_path/…
│   ├── SchemaBuilder.cs        Builds the tool inputSchema from params, body and pagination
│   └── ServiceLoader.cs        Loads one folder -> ServiceDefinition + ToolDefinitions; validation; $ref
├── Execution/                  Runtime: making HTTP calls for tool invocations
│   ├── ProxyTool.cs            McpServerTool subclass: one per endpoint; pagination and confirmation
│   ├── RequestBuilder.cs       Argument validation and defaults; URL, headers, cookies, body
│   ├── HttpSender.cs           Cache, circuit breaker, rate limit, concurrency, retry, redirects, logging
│   ├── HttpClientFactory.cs    Per-service SocketsHttpHandler: TLS, proxy, private-network guard
│   ├── AuthHandler.cs          All auth types, OAuth2 token fetch/refresh/cache
│   ├── ResponseFormatter.cs    Success/error decision, shaping, truncation
│   ├── Policies.cs             Rate limiter factory, circuit breaker, response cache
│   └── ServiceRuntime.cs       Live per-service state; drained and disposed after a reload
└── Hosting/
    └── ServiceRegistry.cs      BackgroundService: discovery, file watching, reload, tool collection
```

The split is deliberate. `Configuration/` turns files into immutable definitions and knows nothing
about HTTP. `Execution/` takes a definition and runs calls. `Hosting/` decides when definitions are
(re)built and swaps them in.

## Startup

```
Program.Main
 └─ McpProxyServer.RunAsync(args)
     ├─ HTTP:  WebApplication + AddMcpServer().WithHttpTransport(StatefulForInitializeClients)
     │         MapMcp("/mcp"), MapGet("/health")
     └─ stdio: Host + AddMcpServer().WithStdioServerTransport(), console logs to stderr
     both:
     ├─ ProxyOptions (services path) from --services / Proxy:ServicesPath / MCP_SERVICES_PATH
     ├─ one shared McpServerPrimitiveCollection<McpServerTool>, set as McpServerOptions.ToolCollection
     └─ ServiceRegistry (hosted service)
          StartAsync: load every service synchronously -> tools exist before the first client
                      then start the FileSystemWatcher
```

The tool collection is a single instance shared by every MCP session. The SDK subscribes each
session to the collection's `Changed` event and sends `notifications/tools/list_changed` when it
fires. Hot reload works by mutating this collection.

## Loading a service

`ServiceLoader.Load(folder)`:

1. Read `.env`, then parse `config.yml` to a `JsonObject`. If `enabled: false`, stop here (before
   interpolation, so missing env vars don't matter).
2. Interpolate `${…}` in every string, then bind to `ServiceConfig` and validate it (version, name,
   description, auth, separator, base URL).
3. Resolve the base URL (environment and URL variables) and the allowed hosts.
4. For each endpoint file matching `include`/`exclude`:
   - parse and interpolate it, and reject `overrides.auth`/`overrides.base_url`
   - build **EffectiveSettings**: for each overridable section, deep-merge config → endpoint
     `overrides.<section>` → endpoint top-level `response`/`errors`/`pagination`/`annotations`
   - validate the method, path, params and JSONPaths; resolve `$ref`s in the body and output schemas
   - build the input schema, description and annotations into a `ToolDefinition`

An exception in one endpoint becomes a warning and the endpoint is skipped. An exception in
`config.yml` fails the service.

## Hot reload

```
FileSystemWatcher event ──► signal ─┐
10 s poll timeout ──────────────────┤
                                    ▼
                    wait until 500 ms without new events
                                    ▼
                         ReloadAsync (serialised by a lock)
     for each service folder:
       fingerprint = SHA-256 of all files (excluding .cache/)
       unchanged? ── skip
       changed?   ── ServiceLoader.Load
                      ok      → remove old tools, add new ProxyTools, retire old runtime
                      error   → keep old version (or record the failure so it's logged once)
                      disabled→ remove tools
     folders that disappeared → remove tools, retire runtime
     all mutations happen inside tools.DeferChangedEvents() → one list_changed per reload
```

A **retired** `ServiceRuntime` is not disposed right away. Each tool call holds a `BeginCall()`
scope. Disposal waits until the in-flight count drops to zero (at most 2 minutes), then disposes
the `HttpClient` and rate limiters. Calls that already started finish on the old configuration.

## A tool call

```
MCP client ── tools/call ──► SDK finds ProxyTool in the shared collection
ProxyTool.InvokeAsync
 ├─ runtime.BeginCall()
 ├─ RequestBuilder.ValidateAndApplyDefaults      → "Invalid arguments: …" (isError) on failure
 ├─ ConfirmAsync (if confirm)                    → elicitation; declined → isError
 ├─ RequestBuilder.Build                         → PreparedRequest (URL, headers, body factory)
 │    params + http.headers/query + auth query/cookies + pagination args
 ├─ HttpSender.SendAsync
 │    allowed-host check
 │    cache lookup ─ hit → return
 │    circuit breaker ─ open → "temporarily unavailable"
 │    rate limiter (api or endpoint scope)
 │    concurrency semaphore
 │    retry loop
 │      └─ redirect loop (host check per hop)
 │           └─ send once: auth headers applied per attempt, total + read timeouts,
 │              body read up to max_bytes, request logged
 │      401 with oauth2 → drop token, retry once
 │    record breaker result, store in cache
 ├─ ResponseFormatter                            → text (+ structuredContent), or error
 └─ CallToolResult
```

Errors that the model can act on (validation, HTTP errors, blocked hosts, rate limits, network
failures) are returned as tool results with `isError: true`, not as protocol errors. Unexpected
exceptions are logged and also returned as `isError` results. Only cancellation by the client
propagates as cancellation.

## State per service

`ServiceRuntime` holds what must persist between calls but be thrown away on reload:

| State | Scope |
|---|---|
| `HttpClient` / `SocketsHttpHandler` (TLS, proxy, connect timeout, private-network guard) | service |
| `AuthHandler` (cached OAuth token) | service |
| Rate limiter | service, or per tool with `scope: endpoint` |
| Concurrency semaphore, circuit breaker, response cache | service |

## Design decisions

- **YAML → `JsonNode` → typed models.** A single conversion path means JSON Schemas written as
  YAML pass through unchanged, interpolation is one tree walk, and per-endpoint overrides are plain
  deep merges before binding.
- **Tools as `McpServerTool` subclasses in `ToolCollection`**, rather than custom list/call
  handlers. The SDK then handles lookup, and `list_changed` notifications come from mutating the
  collection.
- **Last good version wins on errors.** Editing YAML in place passes through invalid states; tools
  shouldn't flicker away while someone types.
- **Manual redirects and connect-time IP checks** so that neither a redirect nor DNS can send a
  request to a host the config didn't allow.
- **Stateful HTTP sessions for initialize-based clients.** SDK 2.4 defaults to stateless, which
  can't push notifications or elicit confirmation.

## Extending

- **New config option**: add a property to the model in `Models.cs` (snake_case binding is
  automatic), and use it in `Execution/`. If it should be overridable per endpoint, put it in a
  section listed in `ServiceLoader.OverridableSections`.
- **New auth type**: add it to the allowed list in `ServiceLoader.Validate` and handle it in
  `AuthHandler` (`AddQuery`, `AddCookies`, `ApplyHeadersAsync`).
- **New pagination type**: add arguments in `SchemaBuilder.AddPaginationArgs`, then request
  parameters and next-page logic in `ProxyTool` (`PageQuery`, `PaginationNote`, `FetchAllPagesAsync`).
