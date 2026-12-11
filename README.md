# Scalar Galaxy

This library provides convenient access to the Scalar Galaxy REST API from asynchronous Rust.

The full API of this library can be found in [api.md](./api.md).

<br />

## Contents

- [Installation](#installation)
- [Usage](#usage)
- [API Reference](./api.md)
- [Authentication](#authentication)
- [Errors](#errors)
- [Client Options](#client-options)
- [Request Options](#request-options)
- [Retries and Timeouts](#retries-and-timeouts)
- [Webhooks](#webhooks)
- [Raw responses](#raw-responses)
- [Logging](#logging)
- [Requirements](#requirements)
- [Bring your own HTTP client](#bring-your-own-http-client)
- [Testing with MockTransport](#testing-with-mocktransport)
- [Cargo features](#cargo-features)
- [Minimum supported Rust version](#minimum-supported-rust-version)
- [Platform notes](#platform-notes)
- [Reusing the client](#reusing-the-client)
- [Untrusted input](#untrusted-input)

<br />

## Installation

Add this to your `Cargo.toml`:

```toml
[dependencies]
scalar-galaxy = "0.6.0" # x-release-please-version
tokio = { version = "1", features = ["rt-multi-thread", "macros"] }
```

Or install via cargo:

```sh
cargo add scalar-galaxy
cargo add tokio --features rt-multi-thread,macros
```

<br />

## Usage

```rust,ignore
use scalar_galaxy::*;

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    let client = Galaxy::from_env()?;

    let response = client.planets().list().send().await?;

    println!("{:?}", response);

    Ok(())
}
```

The client is asynchronous, with `reqwest` as the default HTTP backend
(swappable — see "Bring your own HTTP client" below).
Every operation returns a request builder; set optional parameters fluently
and finish with `.send().await`.

`from_env` reads the environment variables listed under Authentication below. A
variable that is not set is skipped rather than reported, so export them before
running the example, or authenticated requests will be rejected. The builder
takes every credential explicitly instead:

```rust,no_run
use scalar_galaxy::Galaxy;

async fn run() -> Result<(), Box<dyn std::error::Error>> {
    let client = Galaxy::builder()
        .bearer_auth("…")
        .basic_auth_username("…")
        .basic_auth_password("…")
        .api_key_header("…")
        .api_key_query("…")
        .api_key_cookie("…")
        .access_token("…")
        .build()?;

    // Or, reading credentials from the environment:
    let client = Galaxy::from_env()?;
    let _ = client;
    Ok(())
}
```

The examples in the following sections assume a `client` configured as shown above.

See the [API reference](./api.md) for every available operation.

<br />

## Authentication

Credentials can be set on the builder or read from the environment by `from_env`:

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `bearer_auth` | `impl Into<String>` | - | JWT Bearer token authentication. Read from `BEARER_AUTH` by `from_env`. |
| `basic_auth_username` | `impl Into<String>` | - | Basic HTTP authentication. Read from `BASIC_AUTH_USERNAME` by `from_env`. |
| `basic_auth_password` | `impl Into<String>` | - | Basic HTTP authentication. Read from `BASIC_AUTH_PASSWORD` by `from_env`. |
| `api_key_header` | `impl Into<String>` | - | API key request header. Read from `API_KEY_HEADER` by `from_env`. |
| `api_key_query` | `impl Into<String>` | - | API key query parameter. Read from `API_KEY_QUERY` by `from_env`. |
| `api_key_cookie` | `impl Into<String>` | - | API key browser cookie. Read from `API_KEY_COOKIE` by `from_env`. |
| `access_token` | `impl Into<String>` | - | OAuth 2.0 authentication. Read from `SCALAR_ACCESS_TOKEN` by `from_env`. |
| `client_id` | `impl Into<String>` | - | The OAuth 2.0 client id. Read from `SCALAR_CLIENT_ID` by `from_env`. |
| `client_secret` | `impl Into<String>` | - | The OAuth 2.0 client secret. Read from `SCALAR_CLIENT_SECRET` by `from_env`. |

Declared schemes:

- `bearerAuth` bearer token
- `basicAuth` basic authentication
- `apiKeyHeader` API key in header `X-API-Key`
- `apiKeyQuery` API key in query `api_key`
- `apiKeyCookie` API key in cookie `api_key`
- `oAuth2` OAuth2/OpenID Connect
- `openIdConnect` OAuth2/OpenID Connect

### OAuth client credentials

With the client id and secret set, the client performs the OAuth 2.0
client-credentials exchange itself: it fetches an access token on the first
request, caches it until shortly before it expires, refreshes it as needed,
and never lets concurrent requests stampede the token endpoint. When the API
answers an operation request with 401, the client drops that token, fetches a
new one, and sends the request once more; a request whose body is a one-shot
stream returns the 401 instead, since it cannot be sent twice, and so does a
401 reached through a redirect that changed the origin or the method (WebSocket
handshakes and signed-URL fetches are not retried either). Token requests go
through the configured transport, so a custom transport (or `MockTransport`
in tests) sees them like any other request. Setting
`access_token` explicitly skips the exchange entirely, and a
static token is never refreshed.

The exchange requests every scope this API documents
(`read:account write:planets read:planets`) by default. A client granted only a subset
should narrow the request with `oauth_scopes` (or the
`SCALAR_OAUTH_SCOPES` environment variable, whitespace-separated) —
asking for a scope that was not granted is rejected as `invalid_scope`:

```rust,ignore
let client = Galaxy::builder().oauth_scopes(["read:account"]).build()?;
```

This API accepts alternative credentials, and the client applies the first
set it holds in full. A token is only fetched when that set is the one
backed by the OAuth flow, so requests another configured credential
authenticates never reach the token endpoint — and if an exchange fails
while another alternative is configured, the request is sent with that
alternative instead of failing.

<br />

## Errors

Fallible operations return [`Error`]. Match on the
result of `send().await` to distinguish API errors (with status and decoded
body) from transport and decoding failures:

```rust,no_run
use scalar_galaxy::{ApiErrorKind, Error};

fn report<T>(result: Result<T, Error>) {
    match result {
        Ok(value) => { /* … */ }
        Err(Error::Api(api)) => match api.kind() {
            ApiErrorKind::NotFound => eprintln!("not found"),
            ApiErrorKind::RateLimit => eprintln!("rate limited; retry later"),
            ApiErrorKind::InternalServer => eprintln!("server error {}", api.status),
            _ => eprintln!("status {}: {:?}", api.status, api.body),
        },
        Err(other) => eprintln!("request failed: {other}"),
    }
}
```

`Error::Api` carries the response `status`, `headers`, the server-assigned
`request_id` when there was one, the decoded `body`, and the raw text of a
body that was not JSON — nothing about a failed response is discarded.

[`ApiErrorKind`] classifies the status: `BadRequest` (400), `Authentication`
(401), `PermissionDenied` (403), `NotFound` (404), `Conflict` (409),
`UnprocessableEntity` (422), `RateLimit` (429), `InternalServer` (500 and
above), and `Other` for any other status. It is non-exhaustive, so a match
on it needs a `_` arm. `Error::status()` returns the status of an API failure
and `None` for every other kind of error.

Documented error statuses: `400`, `401`, `403`, `404`, `409`, `422`, `429`.

<br />

## Client Options

Configure the generated client by setting any of these options when you create it.

```rust,ignore
use std::time::Duration;

let client = Galaxy::builder()
    .timeout(Duration::from_secs(20))
    .max_retries(5)
    .default_header("X-Request-Source", "docs")
    .build()?;
```

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `base_url` | `impl Into<String>` | - | The base URL every request is sent to. Read from `SCALAR_BASE_URL` by `from_env`. |
| `environment` | `Environment` | - | Selects one of the named environments the API declares, setting the base URL. |
| `timeout` | `std::time::Duration` | `60 s` | Deadline for each attempt, up to the response headers, and again for a buffered body. |
| `max_retries` | `u32` | `2` | How many times a temporary failure is retried. |
| `max_response_size` | `usize` | `64 MiB` | Cap on a buffered response body; a stream is exempt, and so is a download not read with `bytes()`. |
| `default_header` | `(impl Into<String>, impl Into<String>)` | - | A header sent with every request; a per-request header of the same name replaces it. |
| `transport` | `impl Transport` | - | The HTTP backend; see Bring your own HTTP client. |
| `sleeper` | `impl Sleep` | - | The timer used for retry backoff and deadlines. |

<br />

## Request Options

Every request builder takes these setters for one call, except a WebSocket builder, and except where the operation has a parameter or multipart part of the same name.

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `timeout` | `std::time::Duration` | - | Overrides the client's deadline for this request. |
| `max_retries` | `u32` | - | Overrides the client's retry count for this request. |
| `extra_header` | `(impl Into<String>, impl Into<String>)` | - | Sends a header the SDK does not model, last, replacing the default, operation and credential headers of the same name. |
| `extra_query` | `(impl Into<String>, impl Into<String>)` | - | Appends a query parameter after the operation's own. |
| `extra_body` | `(impl Into<String>, impl Into<serde_json::Value>)` | - | Sets a field on a JSON or form object body, or sends it as the whole body of a request with none; any other body fails with `Error::Config`. |
| `idempotency_key` | `impl Into<String>` | - | Sends an idempotency key, so the server can tell a retried request from a new one. Mutating requests only. |

<br />

## Retries and Timeouts

Generated clients support request timeouts and retry temporary failures such as network errors, 408, 409, 429, and 5xx responses. Retry delays honor `Retry-After` headers when present. Tune the retry and timeout client options shown above, or override them per request.

<br />

## Webhooks

The webhook helper verifies the signature of each delivery your server receives, then decodes its body into a typed event. Pass it the request body exactly as it arrived, before any JSON parsing, together with the request headers: the signature covers the raw body, so one that was parsed and re-serialized fails verification. A delivery whose signature does not verify is rejected before it is decoded.

```rust,ignore
use scalar_galaxy::webhooks::{self, WebhookEvent};

// `body` is the raw request body, `headers` its `http::HeaderMap`, and
// `event_type` the delivery's event type (usually from a request header).
webhooks::verify_signature(&body, &headers, &secret)?;
let event = WebhookEvent::parse(event_type, &body)?;
```

Verifying and decoding are two calls in the `webhooks` module: `verify_signature` checks the delivery against the signing secret you pass on every call, and `WebhookEvent::parse` decodes it, so call them in that order. An event type the SDK does not know decodes into `WebhookEvent::Unknown` rather than failing.

The same resource also has:

- `webhooks::parse_unsafe(event_type, &body)` decodes a body into a typed event without checking its signature. Use it only for a body verified elsewhere, or in tests.

<br />

## Raw responses

A request builder that sends one request and decodes its body also offers
`send_with_response()`. It returns a [`client::Response`] with the decoded
`data` and the response `status`, `headers`, and server-assigned
`request_id`, the same fields an `ApiError` carries when the request fails:

```rust,ignore
let response = client.planets().list().send_with_response().await?;
println!("status {}", response.status);
if let Some(remaining) = response.headers.get("x-ratelimit-remaining") {
    println!("requests remaining: {remaining:?}");
}
let data = response.data;
```

`send()` makes the same request and returns only `data`.

<br />

## Logging

### Tracing

The `tracing` feature (off by default — enabling it is the only way this
crate pulls in the `tracing` dependency) instruments the request runtime
with `debug`-level events: each request attempt, each retry decision and the
delay it chose, the terminal outcome, and response decode failures. A
credential the client could not obtain — a failed OAuth token exchange that
another configured credential covered for — is reported at `warn`.

```sh
cargo add scalar-galaxy --features tracing
```

This crate emits events only and never installs a subscriber — your binary
does that, e.g. with `tracing-subscriber`:

```sh
RUST_LOG=scalar_galaxy=debug cargo run
```

Credentials never reach an event: a URL is logged with its userinfo and
credential query values masked as `***`, header values and names are never
logged, and request/response
bodies are never logged (a failed decode reports the status and an error
class only). Event targets, messages, and field names are diagnostics rather
than API, and may change in any release.

<br />

## Requirements

- Rust 1.85 or newer (edition 2024); see Minimum supported Rust version.

<br />

## Bring your own HTTP client

Every request flows through the `transport::Transport` trait — one
`execute` method over `http::Request<SdkBody>`. The default backend is
`reqwest`; to tune it (proxies, connection pools, TLS settings), pass a
configured client builder:

```rust,no_run
use scalar_galaxy::Galaxy;
use scalar_galaxy::transport::ReqwestTransport;

fn configure() -> Result<(), Box<dyn std::error::Error>> {
    let http_client = reqwest::Client::builder().pool_max_idle_per_host(8);
    let client = Galaxy::builder()
        .transport(ReqwestTransport::from_builder(http_client)?)
        .build()?;
    Ok(())
}
```

`from_builder` turns reqwest's own redirect following off; the SDK client
follows redirects itself (see [Untrusted input](#untrusted-input)).
`ReqwestTransport::from_client` takes an already-built `reqwest::Client` and
uses it as is, so build that client with
`.redirect(reqwest::redirect::Policy::none())`. reqwest follows redirects by
default, and on a hop to another host it drops `Authorization` and cookies
but keeps other headers, so a header-placed API key goes wherever the
redirect names.

To replace reqwest entirely, implement `Transport` for your backend and
drop the default features:

```sh
cargo add scalar-galaxy --no-default-features --features tokio
```

Re-enabling the `reqwest` feature on top of `--no-default-features` also
requires a TLS backend — add `rustls` or `native-tls` (the default feature
set includes one), or the crate fails to compile with a clear error.

`SdkBody` implements `http_body::Body`, so hyper and tower stacks consume
requests without conversion glue.
A complete hyper-backed transport ships
in [`examples/byo_transport_hyper.rs`](./examples/byo_transport_hyper.rs).
Retries, deadlines, auth, and decoding stay in the SDK runtime, so a custom
transport only moves one request and classifies its failures.
It must return a 3xx response as is rather than follow it: the SDK follows
redirects itself, dropping credentials when one leaves the origin.

<br />

## Testing with MockTransport

The `mock` cargo feature ships an in-process transport with an ordered
response queue and full request capture, so tests drive the real client
without a network:

```sh
cargo add --dev scalar-galaxy --features mock
```

```rust,ignore
use scalar_galaxy::transport::{InstantSleep, MockTransport};

let mock = MockTransport::new();
mock.enqueue(200, r#"{"id":"example"}"#);

let client = Galaxy::builder()
    .transport(mock.clone()) // clone into the builder, assert on the original
    .sleeper(InstantSleep) // retry backoff resolves instantly in tests
    .build()?;

// ... call the client, then assert on what went over the wire:
let requests = mock.requests();
assert_eq!(requests[0].method, http::Method::GET);
```

Responses are returned strictly in the order enqueued; executing a request
with an empty queue panics, so an unexpected extra request fails loudly.

A complete, network-free round-trip ships in [`examples/mock_transport.rs`](./examples/mock_transport.rs).

<br />

## Cargo features

| Feature | Default | Enables |
| --- | --- | --- |
| `reqwest` | yes | The bundled `reqwest` HTTP backend. Implies `tokio`. |
| `tokio` | yes | The tokio-backed timer used for retry backoff and deadlines. |
| `rustls` | yes | TLS for the bundled backend via `rustls`. |
| `native-tls` | no | TLS for the bundled backend via the platform's own stack. |
| `multipart` | yes | The vendored `multipart/form-data` encoder for file uploads. |
| `websocket` | no | Nothing: this API has no WebSocket operations. |
| `mock` | no | `MockTransport` and `InstantSleep` for network-free tests. |
| `tracing` | no | `debug`-level request instrumentation via the `tracing` facade. |

Features are additive: no combination is rejected, and none changes the
behavior of another. Dropping the defaults yields a `reqwest`-free crate for
a bring-your-own-transport build.

<br />

## Minimum supported Rust version

The MSRV is Rust 1.85. Raising it is a minor version change, never a
patch: a patch release will always build on the MSRV declared by the minor
series it belongs to. `rust-version` in `Cargo.toml` is the machine-readable
form of the same promise, so Cargo's resolver honors it automatically.

<br />

## Platform notes

The default `rustls` TLS backend builds `aws-lc-rs`, which needs CMake and
NASM on `PATH` when no prebuilt artifact matches the host — most often hit
on Windows. To use the platform TLS stack (Schannel, Secure Transport)
instead:

```sh
cargo add scalar-galaxy --no-default-features --features reqwest,native-tls
```

<br />

## Reusing the client

Construct one `Galaxy` and share it for the lifetime of your
process. All of its state sits behind an `Arc`, so `Clone` is cheap and every
clone shares one transport — and therefore one connection pool, one cached
access token, and one set of default headers. Building a client per request
silently gives up connection reuse and re-runs any token exchange.

<br />

## Untrusted input

Response bodies are untrusted, so the runtime bounds them by default:

- Buffered response bodies are capped at 64 MiB (`max_response_size`), which
  bounds memory against a hostile or misconfigured server. Streaming responses
  are consumed incrementally and are exempt, and so is a binary download read
  with `bytes_stream()` or `write_to()`; collecting one with `bytes()` keeps
  the cap.
- Each attempt carries a 60-second deadline unless one is set explicitly; it
  covers request-body upload through response headers, and every retry gets a
  fresh one. Reading a *buffered* response body is bounded the same way, so a
  server that sends headers and then stalls cannot hang the call. The default
  skips streamed and multipart uploads and the body of a binary download (a
  timeout you set bounds that body across all of its reads), and streaming
  responses are always exempt once they start. The error body of a buffered,
  streaming or binary-download response always gets the deadline: one that
  stalls is cut short, and the call still returns `Error::Api` with the bytes
  that arrived and `truncated` set.
- Redirects (301, 302, 303, 307, 308) are followed by the client, not the
  HTTP backend, at most 20 per request. A redirect to another origin (scheme,
  host, or port) drops `Authorization`, `Cookie`, `Proxy-Authorization`, and
  every credential header for the rest of the chain, and the client adds no
  query credential to it (a `Location` the server wrote is followed as given);
  an https→http downgrade or a non-HTTP target is refused. A 303, or a 301/302
  answering a POST, continues as a GET without the body; other redirects
  resend the body and are refused when it was a one-shot stream. A next-page
  link that points at another origin is refused outright.
- A path parameter that is empty, or fills a whole segment and is `.` or
  `..`, is refused with `Error::Config` before anything is sent, and so is a
  `.` or `..` segment that parameters sharing it form: each would address a
  different endpoint on the same host.
- Header values are never logged, and request/response bodies are never
  logged. A URL in a log line, a `Debug` rendering or an error message prints
  its userinfo and credential query values (the API key, `access_token`,
  `X-Amz-Signature` and the like) masked as `***`; the rest of the query is
  kept. The URL a method returns keeps its real value.

Powered by Scalar.
