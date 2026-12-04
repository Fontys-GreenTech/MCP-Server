# HTTP MCP Proxy

An [MCP](https://modelcontextprotocol.io) server that turns REST APIs into MCP tools from YAML files, with no code.
Each API gets a folder with a `config.yml` (base URL, authentication, defaults) and one YAML file per
endpoint. Every endpoint file becomes one tool. Edit, add or remove files while the server runs and
the tools update right away, and connected clients receive `notifications/tools/list_changed`.

```
services/
└── openmeteo/
    ├── config.yml              # API-level settings
    └── tools/
        ├── get_current.yml     # -> tool "openmeteo_get_current"
        └── get_daily_forecast.yml
```

## Contents

- [Quick start](#quick-start)
- [Running the server](#running-the-server)
- [Connecting a client](#connecting-a-client)
- [Writing a service](#writing-a-service)
- [Included services](#included-services)
- [Hot reloading](#hot-reloading)
- [Security](#security)
- [Project structure](#project-structure)
- [Troubleshooting](#troubleshooting)

More detail:

- [docs/configuration.md](docs/configuration.md): every option in `config.yml` and endpoint files
- [docs/architecture.md](docs/architecture.md): how the code is organised and how a tool call flows through it

## Quick start

Requires the [.NET 10 SDK](https://dotnet.microsoft.com/download).

```bash
dotnet run --project McpServer -- --services ./services
```

The MCP endpoint is now at `http://localhost:5000/mcp`, and `http://localhost:5000/health` reports
how many tools are loaded:

```json
{"status":"ok","tools":13}
```

The sample services in `services/` ship with `enabled: false`, except `ndff` and `datetime`. Set
`enabled: true` in a service's `config.yml` to load it; see [Included services](#included-services).

## Running the server

The `McpServer` console app starts the server:

```csharp
await McpProxyServer.RunAsync(args);
```

### Transports

| Transport | How | Use it for |
|---|---|---|
| Streamable HTTP (default) | `dotnet run --project McpServer` | A long-running server, Docker, several clients |
| stdio | add `--stdio` | Letting the client start the server as a subprocess |

Over HTTP, the server keeps a session for clients that start with the MCP `initialize` handshake
(`StatefulForInitializeClients`). It needs sessions to push `tools/list_changed` after a reload and
to ask the user for confirmation. Clients on newer protocol revisions without sessions are served
statelessly.

In stdio mode all logging goes to stderr, because stdout carries the MCP messages.

### Options

| Setting | Command line | Environment | `appsettings.json` | Default |
|---|---|---|---|---|
| Services folder | `--services <path>` | `MCP_SERVICES_PATH` | `Proxy:ServicesPath` | `services` |
| Listen address (HTTP) | `--urls <url>` | `ASPNETCORE_URLS` | `Urls` | `http://localhost:5000` |

The services folder is taken from the first of: `--services`, `Proxy:ServicesPath` (in
`appsettings.json` or as the environment variable `Proxy__ServicesPath`), `MCP_SERVICES_PATH`, and
the default. A relative path is resolved against the **working directory**, not the
project folder. Rider and `dotnet McpServer.dll` start in `McpServer/bin/<config>/net10.0`, so pass an
absolute path or run from the repository root.

### Docker

```bash
docker compose up --build
```

`compose.yaml` publishes port 8080 (`http://localhost:8080/mcp`) and mounts `./services` read-only
at `/services`, including each service's `.env`. Changes on the host are hot-reloaded inside the
container.

## Connecting a client

### Claude Code

With the server running over HTTP:

```bash
claude mcp add --transport http http-proxy http://localhost:5000/mcp
```

Or let Claude Code start it over stdio. Build first and point at the built DLL: `dotnet run` can
print build output to stdout, which breaks the MCP stream.

```bash
dotnet build McpServer -c Release
```

```bash
claude mcp add http-proxy -- dotnet /absolute/path/McpServer/bin/Release/net10.0/McpServer.dll --stdio --services /absolute/path/services
```

- Add `--scope user` to use the server in every project, or `--scope project` to write a shareable `.mcp.json`.
- Check the connection with `claude mcp list`. Claude Code loads MCP servers when a session starts,
  so start a new session after adding one.
- Tool names may only contain letters, digits, `_` and `-` in the Claude API. Use `separator: "_"`
  in each service's `tools` block (all included services do).

### Other clients

Any MCP client that supports Streamable HTTP or stdio works the same way: point it at `/mcp`, or
run the DLL with `--stdio`.

## Writing a service

A service is a folder with a `config.yml` and a `tools/` (or `endpoints/`) folder.

**1. `services/catfacts/config.yml`**

```yaml
config_version: 1
name: catfacts                    # [a-z0-9_-], used as the tool prefix
description: Random facts about cats.
tools:
  separator: "_"
base_url: https://catfact.ninja
auth:
  type: none
security:
  read_only: true
```

**2. `services/catfacts/tools/get_fact.yml`**

```yaml
description: Get a random cat fact. Use when the user asks for a fun fact about cats.
method: GET
path: /fact
params:
  - name: max_length
    in: query
    type: integer
    minimum: 20
    maximum: 500
    description: Maximum length of the fact in characters
response:
  pick: [fact]
```

Save both files and the server loads the tool `catfacts_get_fact` with this input schema:

```json
{"type":"object","properties":{"max_length":{"type":"integer","minimum":20,"maximum":500,"description":"..."}}}
```

### Secrets

Never put secrets in YAML. Reference environment variables and keep their values in the service's
`.env` file, which git ignores:

```yaml
auth:
  type: bearer
  token: ${GITHUB_TOKEN}
```

```bash
# services/github/.env
GITHUB_TOKEN=ghp_...
```

A real environment variable takes priority over `.env`. Commit a `.env.example` with empty values
as a template. Values can also come from files, e.g. Docker or Kubernetes secrets:
`${file:/run/secrets/github_token}`.

### What a service can do

The [configuration reference](docs/configuration.md) covers everything. In short:

- **Authentication**: `none`, `api_key` (header, query or cookie), `bearer`, `basic`, `oauth2`
  (client credentials or refresh token, with token caching) and `custom` (any headers, query and cookies).
- **Parameters**: path, query, header and cookie parameters become the tool's JSON Schema. You can
  rename them for the API, add constraints, defaults and enums, and use hidden or fixed values.
- **Request bodies**: JSON, form, multipart or text. The body schema can be inline or a `$ref` to a
  schema file, plus fixed template fields.
- **Response shaping**: JSONPath `select`, `pick`, `omit`, `rename` and `max_items`, plus a size cap,
  status and header output, and structured content.
- **Pagination**: `offset`, `page`, `cursor` or `link_header`. Either return one page with a "call
  again with …" hint, or fetch and merge all pages.
- **Reliability**: retries with backoff and `Retry-After`, rate limiting, concurrency limits,
  a circuit breaker and a response cache.
- **Environments**: several base URLs (production, staging, …) chosen by an environment variable.
- **Per-endpoint overrides** of the API-wide defaults, such as headers, timeouts, retry and cache.

## Included services

| Folder | API | Auth | Tools | Enabled |
|---|---|---|---|---|
| `ndff` | [NDFF GeoJSON API](https://ndff-api.fabiandingemans.nl/openapi.json): Dutch nature observations (Breda/Tilburg) | none | search observations, get observation, heatmap, list species, list filter values, statistics | yes |
| `datetime` | [timeapi.io](https://timeapi.io/swagger/index.html) date and time | none | current time by time zone or coordinates, UTC time, Unix timestamp, time zone and DST details, list time zones | yes |
| `openmeteo` | [Open-Meteo](https://open-meteo.com) weather | none | current weather, daily forecast, hourly forecast | no |
| `geocoding` | [Open-Meteo geocoding](https://open-meteo.com/en/docs/geocoding-api) | none | place search (name to coordinates) | no |
| `github` | [GitHub REST API](https://docs.github.com/en/rest) | bearer token from `.env` | who am I, search repositories, get repository, list issues, create issue | no |
| `config_example` | Fictional weather API | API key | reference config that shows **every** option; it does not call a real API | no |

To enable a service, set `enabled: true` in its `config.yml`. For `github`, first copy
`services/github/.env.example` to `.env` and add a personal access token. The file explains which
permissions the token needs.

## Hot reloading

The server watches the services folder, including subfolders and `.env` files.

- **Change detection**: changes are picked up 500 ms after the last write. A poll every 10 seconds
  catches changes the file watcher misses, e.g. on Docker or network mounts.
- **Only changed services reload**: a hash of each service's files decides this, so editing one
  service never interrupts another.
- **Errors keep the last good version**: a typo or invalid YAML is logged, and the previous working
  version stays loaded until you fix it. A service that never loaded logs its error once per change.
- **In-flight calls finish** on the version they started on.
- **Ignored files**: editor swap files (`*.swp`, `*~`, `.#*`, `*.tmp`) and `.cache/` folders (OAuth token caches).
- **Disabling**: `enabled: false` unloads a service without checking anything else, so missing
  environment variables don't log errors. Folders whose name starts with `.` are skipped.

Changing an environment variable of the server process itself needs a restart. Changing a `.env`
file does not.

## Security

- **Allowed hosts**: requests may only go to the hosts in `base_url` and `environments`, or to
  `security.allowed_hosts` if you set it. This applies to every redirect hop as well.
- **Private networks are blocked by default**: loopback, private, link-local (including cloud
  metadata at 169.254.x.x) and CGNAT ranges. The server checks the IP address it actually connects
  to, so DNS rebinding doesn't get around it. Set `security.allow_private_networks: true` for
  internal APIs. The check doesn't apply when requests go through an outgoing `proxy`.
- **Limiting what can change**: `security.read_only` loads only GET and HEAD endpoints, and
  `security.allowed_methods` restricts the HTTP methods.
- **Confirmation**: endpoints with `confirm: true`, or a method listed in
  `security.require_confirmation_for` (default `[DELETE]`), ask the user to confirm through MCP
  elicitation when the client supports it. Otherwise the client's own tool-approval prompt is the
  safeguard; the tool annotations mark such tools as changing or destructive.
- **Secrets stay out of logs**: query parameters for API-key auth and any `logging.redact_query`
  names are masked in request logs, and request headers are never logged.
- **No authentication on the MCP endpoint itself.** It listens on localhost by default. If you
  publish the port (as `compose.yaml` does), only expose it on a trusted network or behind a
  reverse proxy that adds authentication.

## Project structure

```
McpServer.slnx
├── McpServer/            Console app: Program.cs calls McpProxyServer.RunAsync(args)
│   ├── appsettings.json
│   └── Dockerfile
├── HttpMcpProxy/         Class library with the MCP server
│   ├── McpProxyServer.cs     Entry point: HTTP/stdio hosting, options, DI
│   ├── Configuration/        YAML loading, interpolation, schema building, validation
│   ├── Execution/            Tool implementation, HTTP pipeline, auth, response shaping
│   └── Hosting/              ServiceRegistry: discovery, hot reload, tool collection
├── services/             Service configurations (see Included services)
└── docs/                 Configuration reference and architecture notes
```

Built on the official [ModelContextProtocol C# SDK](https://github.com/modelcontextprotocol/csharp-sdk)
(`ModelContextProtocol.AspNetCore` 2.4) and [YamlDotNet](https://github.com/aaubry/YamlDotNet).
See [docs/architecture.md](docs/architecture.md) for how they fit together.

## Troubleshooting

| Symptom | Cause and fix |
|---|---|
| `failed to load: … environment variable 'X' is not set` | Add `X` to the service's `.env` or to the environment, or use `${X:-default}`. |
| `/health` reports `"tools":0` | Wrong services folder: check the "Watching … for service changes" log line. Relative paths resolve against the working directory. Also check that the services aren't `enabled: false`. |
| Tools don't show up in Claude Code | Start a new session after `claude mcp add`; use `separator: "_"`; make sure the HTTP server is running (`claude mcp list` shows `ECONNREFUSED` otherwise). |
| `Blocked: … resolves to a private/loopback address` | The API is on a private network: set `security.allow_private_networks: true`. |
| `Blocked: host '…' is not in security.allowed_hosts` | The URL or a redirect points to another host: add it to `security.allowed_hosts`. |
| A tool is missing but the service loaded | Invalid endpoint files are skipped with a warning in the log, and `read_only` skips non-GET endpoints. |
| Responses end in `…[truncated N characters]` | Lower the page size or `pick` fewer fields, or raise `response.max_chars_to_model`. |
