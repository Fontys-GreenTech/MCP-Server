# Configuration reference

Every option for a service folder. `services/config_example/` contains a commented file with all
of them, but this page is the authority on what the server actually does.

- [Service folder layout](#service-folder-layout)
- [Values: interpolation and built-ins](#values-interpolation-and-built-ins)
- [config.yml](#configyml)
  - [Meta](#meta) · [Tool naming](#tool-naming) · [Base URL and environments](#base-url-and-environments) · [Authentication](#authentication)
  - [http](#http) · [tls](#tls) · [proxy](#proxy) · [retry](#retry) · [rate_limit](#rate_limit) · [concurrency](#concurrency) · [circuit_breaker](#circuit_breaker) · [cache](#cache)
  - [request](#request) · [response](#response) · [errors](#errors) · [pagination](#pagination) · [security](#security) · [annotations](#annotations) · [logging](#logging)
- [Endpoint files](#endpoint-files)
  - [Metadata](#endpoint-metadata) · [params](#params) · [body](#body) · [Response and errors](#endpoint-response-and-errors) · [overrides](#overrides) · [Confirmation](#confirmation)
- [How a response reaches the model](#how-a-response-reaches-the-model)
- [Limitations](#limitations)

Keys are `snake_case`. An omitted key keeps the default listed here. **(required)** marks keys
without a default.

## Service folder layout

```
<services path>/
└── <service>/              any folder name; must contain config.yml
    ├── config.yml          API-level settings
    ├── .env                optional KEY=VALUE secrets (git-ignored)
    ├── tools/              endpoint files, one tool each (*.yml / *.yaml)
    ├── endpoints/          alternative folder name; both are read if present
    └── schemas/            optional: JSON Schema files referenced with $ref
```

- Every sub-folder of the services path that contains a `config.yml` is a service. A folder whose
  name starts with `.` is skipped. If the services path itself contains a `config.yml`, it is
  loaded as a single service too.
- Endpoint files are read in alphabetical order. A file that fails validation is skipped with a
  warning, and the rest of the service still loads.
- If a `config.yml` is invalid, the whole service is not loaded (or keeps its previous version
  during a hot reload).

## Values: interpolation and built-ins

After the YAML is parsed, any string value in `config.yml` and in endpoint files may contain:

| Syntax | Resolves to |
|---|---|
| `${VAR}` | Environment variable `VAR`, else `VAR` from the service's `.env`. Error if neither is set or both are empty. |
| `${VAR:-fallback}` | The same, but `fallback` when unset or empty. |
| `${file:path}` | Contents of a file, trimmed. A relative path resolves against the service folder. Error if missing. |

These are resolved **when the service loads**. Changing `.env` or a referenced file in the service
folder triggers a reload; changing the server's own environment needs a restart.

Three built-ins are resolved **on every request** instead. They work in param `value`/`const`,
`http.headers`, `http.query` and `body.template`:

| Built-in | Example |
|---|---|
| `${uuid}` | `3f2c…-…` (new GUID) |
| `${now}` | `2026-12-04T09:15:39.1234567+00:00` (UTC, ISO 8601) |
| `${today}` | `2026-12-04` (UTC) |

`.env` format: `KEY=VALUE` per line. `#` starts a comment, a leading `export ` is allowed, values
may be quoted, and unquoted values may have a trailing ` # comment`.

## config.yml

### Meta

| Key | Default | Description |
|---|---|---|
| `config_version` | **(required)** | Must be `1`. |
| `name` | **(required)** | Unique id, `[a-z0-9_-]`. Default tool prefix. |
| `title` | `name` | Display name, used in log and error messages. |
| `description` | **(required)** | What the API is for. Documentation only: **not sent to the model**, so put what the model needs in each endpoint's `description`. |
| `enabled` | `true` | `false` loads nothing and skips all other validation, including missing env vars. |
| `tags`, `owner`, `docs_url` | none | Informational only. |

### Tool naming

```yaml
tools:
  prefix: weather        # default: name
  separator: "_"         # ".", "_" or "-"; default "."
  include: ["*"]         # globs on the file name (with or without extension)
  exclude: ["create_*"]
```

Tool name = `<prefix><separator><file stem>`, e.g. `weather_get_current`. It must match
`[A-Za-z0-9_.-]{1,128}`. **Use `_` or `-` for Claude**, whose API doesn't allow `.` in tool names.
If two services produce the same tool name, the second is skipped with an error.

### Base URL and environments

```yaml
base_url: https://api.example.com/{version}    # required unless environments is set
url_variables:
  version:
    default: v1
    enum: [v1, v2]                # optional allow-list
    from_env: API_VERSION         # optional: environment variable or .env key that overrides default
environments:                     # optional
  production: { base_url: https://api.example.com/{version} }
  staging:    { base_url: https://staging.example.com/{version} }
active_environment: ${API_ENV:-production}     # default: first environment
```

- The active environment's `base_url` replaces the top-level one. `{name}` placeholders are filled
  from `url_variables`, and every placeholder must be defined.
- The result must be an absolute `http`/`https` URL. A trailing `/` is removed, and endpoint
  `path`s are appended to it.

### Authentication

Exactly one `auth` block per service. It applies to every endpoint and **cannot** be overridden
per endpoint.

```yaml
auth: { type: none }
```

```yaml
auth:
  type: api_key
  in: header            # header | query | cookie (default header)
  name: X-Api-Key       # required
  value: ${API_KEY}     # required
  prefix: ""            # prepended to value, e.g. "Token "
```

```yaml
auth:
  type: bearer
  token: ${TOKEN}
  header: Authorization # default
  scheme: Bearer        # default; sent as "<scheme> <token>"
```

```yaml
auth:
  type: basic
  username: ${USER}
  password: ${PASS}
```

```yaml
auth:
  type: oauth2
  flow: client_credentials          # or refresh_token
  token_url: https://auth.example.com/oauth/token   # required
  client_id: ${CLIENT_ID}
  client_secret: ${CLIENT_SECRET}
  refresh_token: ${REFRESH_TOKEN}   # flow: refresh_token only
  scopes: [read, write]             # sent space-separated as "scope"
  audience: https://api.example.com # optional
  client_auth: body                 # body (form fields) | basic (Authorization header)
  extra_params: {}                  # extra form fields for the token request
  refresh_before_expiry_s: 60
  token_cache: memory               # memory | file
  token_cache_path: .cache/token.json   # for file; relative to the service folder
```

- The token is requested on first use and refreshed `refresh_before_expiry_s` before `expires_in`
  (3600 s if the response has none).
- A `401` from the API drops the cached token and retries the call once with a new one.
- File caches are written with mode `600`. Files under `.cache/` don't trigger hot reloads.

```yaml
auth:
  type: custom
  headers: { X-Client-Id: ${ID}, X-Client-Secret: ${SECRET} }
  query:   { tenant: ${TENANT} }
  cookies: { session: ${SESSION} }
```

### http

```yaml
http:
  headers: { Accept: application/json }   # sent on every request
  query: {}                                # query params on every request
  user_agent: my-client/1.0                # default http-mcp-proxy/1.0
  timeout:
    connect_ms: 5000
    read_ms: 10000      # time allowed to read the response body after headers arrive
    total_ms: 15000     # cap per attempt, including the body
  follow_redirects: true
  max_redirects: 5
  compression: true     # accept gzip/deflate/brotli
  http2: false          # request HTTP/2, falling back to 1.1
  keep_alive: true      # false sends Connection: close
```

Redirects are followed by the server itself so that every hop is checked against the allowed
hosts. `303`, and `301`/`302` after a POST, switch to GET without a body.

### tls

```yaml
tls:
  verify: true                 # false accepts any certificate; never in production
  ca_file: certs/ca.pem        # PEM bundle used as the ONLY trusted roots
  client_cert: certs/client.pem   # mTLS (PEM)
  client_key: certs/client.key
  client_key_password: ${KEY_PASSWORD}
  min_version: "1.2"           # "1.2" | "1.3"
```

Relative paths resolve against the service folder.

### proxy

```yaml
proxy:
  url: http://proxy.local:3128
  no_proxy: [localhost, "*.internal"]
```

With a proxy, the private-network IP check is skipped, because the server connects to the proxy,
not the API. Host allow-listing still applies.

### retry

```yaml
retry:
  max_attempts: 1              # total attempts; 1 = no retry
  on_status: [429, 502, 503, 504]
  on_network_error: true       # connection failures and timeouts
  only_idempotent_methods: true   # never retry POST/PATCH
  respect_retry_after: true    # use the Retry-After header (capped at 60 s)
  backoff:
    type: exponential          # fixed | linear | exponential
    initial_ms: 500
    max_ms: 8000
    multiplier: 2.0
    jitter: full               # none | full (0..d) | equal (d/2..d)
```

Idempotent methods are GET, HEAD, PUT, DELETE and OPTIONS. Set `only_idempotent_methods: false`
to retry others too.

### rate_limit

```yaml
rate_limit:
  requests: 60          # omit to disable
  per: minute           # second | minute | hour | day
  burst: 10             # default = requests
  on_limit: wait        # wait (queue) | fail (error right away)
  max_wait_ms: 10000    # with wait: give up after this long
  scope: api            # api (one limiter per service) | endpoint (one per tool)
```

Tokens refill evenly over the period (`per / requests`), and up to `burst` can be used at once.

### concurrency

```yaml
concurrency:
  max_in_flight: 10     # parallel requests to this API
```

### circuit_breaker

```yaml
circuit_breaker:
  enabled: false
  failure_threshold: 5   # consecutive failures (network error or 5xx) before opening
  reset_after_ms: 30000  # then one trial request is let through
```

While open, calls fail immediately with "temporarily unavailable".

### cache

```yaml
cache:
  enabled: false
  ttl_s: 60
  methods: [GET]
  max_entries: 500
  key_include_headers: [Accept-Language]   # headers that change the response
  respect_cache_control: true              # no-store/no-cache: don't cache; max-age: use as TTL
```

Only 2xx responses are cached, in memory, per service. The cache is cleared when the service reloads.

### request

```yaml
request:
  content_type: json          # body default: json | form | multipart | text
  query_array_style: repeat   # repeat (a=1&a=2) | comma (a=1,2) | brackets (a[]=1&a[]=2)
  drop_null_params: true      # omit params whose value is null
  drop_empty_strings: false   # omit params whose value is ""
  path_param_encoding: strict # strict (encode "/") | allow_slash
```

### response

```yaml
response:
  format: auto           # json | text | auto (JSON when Content-Type contains "json")
  max_bytes: 1048576     # body size limit
  on_too_large: truncate # truncate | error
  max_chars_to_model: 20000
  include_status: false  # prefix the text with "HTTP 200"
  include_headers: []    # prefix these response headers, e.g. [X-RateLimit-Remaining]
  structured_content: true   # also return MCP structuredContent when the result is a JSON object
  pretty: false          # indent JSON
```

Endpoint files add shaping options; see [Endpoint response and errors](#endpoint-response-and-errors).

### errors

```yaml
errors:
  include_body: true       # append the API's error body
  body_max_chars: 2000
  success_status: [200, 201, 202, 204]   # default: any 2xx
  messages:
    "401": Authentication failed — check API_KEY.
    "404": Not found.
    "5xx": The API is having problems.   # "4xx"/"5xx" match a whole class
```

A non-success response becomes a tool result with `isError: true`. Its text is the matching
message (exact code first, then class), or `The API returned HTTP <code> <reason>`, plus the body
if `include_body` is set.

### pagination

One block. Endpoint files usually set it; a value in `config.yml` is the default for all endpoints.

```yaml
pagination:
  type: offset            # none | offset | page | cursor | link_header
  # offset
  offset_param: offset
  limit_param: limit
  default_limit: 25
  max_limit: 100
  total_path: $.total     # JSONPath to the total count (enables the "more results" hint)
  # page
  page_param: page
  size_param: per_page
  first_page: 1
  default_size: 25
  max_size: 100
  total_pages_path: $.meta.total_pages
  # cursor
  cursor_param: cursor
  cursor_in: query        # query | header
  next_cursor_path: $.next_cursor
  has_more_path: $.has_more   # optional; stops when false
# Top-level keys (endpoint file or config.yml), next to the pagination block:
pagination_mode: single   # single | all
max_pages: 10             # mode all only
items_path: $.items       # mode all: array to merge (default: the response itself)
```

**`pagination_mode: single`** (default) returns one page. The tool gets the pagination arguments
(e.g. `offset`/`limit`, `page`/`per_page`, `cursor`, or `next_page_url` for `link_header`) unless
the endpoint already declares params with those names. The requested size is capped at
`max_limit`/`max_size`. When there is more, the result ends with a hint such as:

```
Showing 0–25 of 795. Call again with offset=25 for more.
```

Hints need `total_path` (offset), `total_pages_path` (page), `next_cursor_path` (cursor) or a
`Link: <…>; rel="next"` header (link_header).

**`pagination_mode: all`** fetches up to `max_pages` pages and returns the merged `items_path`
arrays. `select` is not applied; `pick`/`omit`/`rename`/`max_items` are.

### security

```yaml
security:
  allowed_hosts: [api.example.com]   # default: hosts of base_url and all environments
  allow_private_networks: false
  allowed_methods: [GET, POST]       # default: all; endpoints with other methods are skipped with a warning
  read_only: false                   # true: only load GET and HEAD endpoints
  require_confirmation_for: [DELETE] # methods that ask the user first
```

Blocked ranges when `allow_private_networks` is false: `127.0.0.0/8`, `10.0.0.0/8`,
`172.16.0.0/12`, `192.168.0.0/16`, `169.254.0.0/16`, `100.64.0.0/10`, `0.0.0.0/8`, `::1`, and IPv6
link-local, site-local and unique-local addresses.

### annotations

MCP tool hints for clients. Values in `config.yml` apply to every endpoint, and endpoint files can
override them. Unset hints are derived from the HTTP method:

| Method | readOnlyHint | idempotentHint | destructiveHint |
|---|---|---|---|
| GET, HEAD | true | true | false |
| PUT | false | true | false |
| DELETE | false | true | true |
| POST, PATCH | false | false | false |

```yaml
annotations:
  openWorldHint: true   # default true
```

### logging

```yaml
logging:
  level: info              # debug | info | warn | error (for this service's request logs)
  log_requests: true       # method, URL, status, duration
  log_bodies: false        # request/response bodies at debug level (response cut to 4000 chars)
  redact_query: [token]    # query params shown as *** (API-key query auth is always masked)
  redact_body_fields: [password]   # JSON fields shown as *** in logged bodies
```

Request headers are never logged. `redact_headers` is accepted but has no effect.

## Endpoint files

One file per tool in `tools/` or `endpoints/`. Values not set here come from `config.yml`.

### Endpoint metadata

| Key | Default | Description |
|---|---|---|
| `description` | **(required)** | What the tool does and when to use it. This is what the model reads. |
| `title` | none | Display name (MCP `title` and the `title` annotation). |
| `method` | **(required)** | `GET`, `POST`, `PUT`, `PATCH`, `DELETE` or `HEAD`. |
| `path` | **(required)** | Appended to `base_url`. `{name}` placeholders need a matching `in: path` param. |
| `enabled` | `true` | `false` skips this endpoint. |
| `deprecated` | `false` | Still loaded, but the description starts with a deprecation warning. |
| `examples` | `[]` | `{arguments, description}` pairs appended to the description. |
| `tags` | `[]` | Informational. |

### params

Each param becomes a property of the tool's input schema, unless it is hidden or has a fixed value.

```yaml
params:
  - name: city              # (required) argument name the model uses
    in: query               # (required) path | query | header | cookie
    api_name: q             # name the API expects (default: name)
    type: string            # string | integer | number | boolean | array | object
    required: true          # always true for in: path
    description: City name
    default: Tilburg        # used when the model omits it (and makes it optional)
    enum: [Tilburg, Breda]
    nullable: false         # allow null
    deprecated: false
    format: null            # date, date-time, email, uri, uuid, … (schema hint)
    examples: [Tilburg]
    # strings
    min_length: 1
    max_length: 100
    pattern: "^[^/?#]+$"
    # numbers
    minimum: 0
    maximum: 7
    exclusive_minimum: null
    exclusive_maximum: null
    multiple_of: 1
    # arrays
    items: { type: string, enum: [a, b] }
    min_items: 1
    max_items: 4
    unique_items: true
    array_style: comma      # override request.query_array_style for this param
```

**Fixed and hidden values.** These are never shown to the model:

```yaml
  - { name: lang, in: query, const: en }                     # always sent
  - { name: X-Request-Id, in: header, value: "${uuid}" }     # server-generated
  - { name: debug, in: query, hidden: true }                 # left out of the schema; give it a value/const to send it
```

The server checks the model's arguments before sending anything: required, type, `enum`, string
length, `pattern`, numeric bounds, `multiple_of`, array size, uniqueness and item enums. Violations
come back as one error that lists all of them.

### body

Only sent for POST, PUT and PATCH.

```yaml
body:
  content_type: json        # default: request.content_type
  arg_name: spread          # spread: schema properties become top-level arguments
                            # any other name: the body is one argument with that name
  schema:                   # JSON Schema, inline or $ref
    $ref: ../schemas/alert.yml      # relative to this file; YAML or .json; "#/pointer" allowed
  template:                 # fixed fields merged into the body (they win over arguments)
    source: mcp
  wrap_in: data             # send {"data": {...}}
```

- With `spread`, only properties declared in `schema.properties` go into the body. Their
  `required` list and `default`s apply, and `additionalProperties: false` carries over to the input
  schema. A body property may not have the same name as a param.
- `form` and `multipart` flatten the top-level object: arrays repeat the field, and nested objects
  are sent as JSON strings. `text` sends a string argument as is, or JSON otherwise.
- Sibling keys next to `$ref` (e.g. `description`) override the referenced schema. `$schema` is
  removed from inlined schemas.

### Endpoint response and errors

Everything from config `response` and `errors` can be set, plus:

```yaml
response:
  select: $.data.items      # JSONPath subset: $, .key, ['key'], [0], [-1], [*], .*
  pick: [id, name]          # keep only these keys (per object, or per item of an array)
  omit: [internal_id]
  rename: { temp: temperature }
  max_items: 50             # cut arrays; result becomes {"items": [...], "omitted_items": N}
  output_schema:            # becomes the tool's MCP outputSchema ($ref allowed)
    type: object
    properties: { temperature: { type: number } }
  empty_message: Nothing found.   # instead of an empty body, null, [] or {}

errors:
  treat_as_success: [404]   # e.g. when "not found" is a normal answer
```

Endpoint values are deep-merged over `config.yml` (maps merge, lists and scalars replace).

### overrides

Any of these config sections can be overridden per endpoint: `http`, `retry`, `rate_limit`,
`concurrency`, `circuit_breaker`, `cache`, `request`, `response`, `errors`, `pagination`,
`annotations`, `logging`. Setting `auth` or `base_url` here is an error.

```yaml
overrides:
  http: { headers: { Accept-Language: en }, timeout: { total_ms: 8000 } }
  retry: { max_attempts: 1 }
  rate_limit: { requests: 30, per: minute, scope: endpoint }
  cache: { enabled: true, ttl_s: 300 }
```

Some settings are fixed per service, because they belong to its HTTP client or shared state:
`http.timeout.connect_ms`, `http.compression`, `tls`, `proxy`, `concurrency`, `circuit_breaker`,
`logging.level`, and the cache storage. Overriding them per endpoint has no effect.

### Confirmation

```yaml
confirm: true                                    # default: method in security.require_confirmation_for
confirm_message: Create an alert for {city}?     # {arg} placeholders are filled from the arguments
```

If the client supports MCP elicitation, the user is asked before the request is sent, and
declining returns an error to the model without calling the API. Clients without elicitation rely
on their own tool approval.

## How a response reaches the model

1. **Status check**: is it a success (`success_status`, `treat_as_success`)? If not, the error
   message and body are returned with `isError: true`.
2. **Parse**: as JSON if `format` (or `auto` with a JSON `Content-Type`) says so and the body
   wasn't truncated; otherwise as text.
3. **Pagination hint**: computed from the raw JSON.
4. **Shape**: `select`, then `pick`/`omit`/`rename`, then `max_items`, then `pretty`.
5. **Empty check**: an empty body, `null`, `[]` or `{}` becomes `empty_message`.
6. **Size cap**: the text is cut at `max_chars_to_model` with `…[truncated N characters]`.
7. **Prefix**: `HTTP <status>` and `include_headers` lines go before the text. The pagination
   hint goes after it.
8. **Structured content**: if `structured_content` is true and the shaped result is a JSON
   object, it's also returned as MCP `structuredContent`.

## Limitations

- `cursor_in: body` is not supported; cursors go in the query or a header.
- The service-level `description`, `tags`, `owner` and `docs_url` are not sent to the model.
- `logging.redact_headers` has no effect, because headers are never logged.
- The MCP endpoint has no authentication of its own.
