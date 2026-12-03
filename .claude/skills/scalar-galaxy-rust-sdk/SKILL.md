---
name: scalar-galaxy-rust-sdk
description: "Rust SDK for Scalar Galaxy API. Use when writing Rust code that calls Scalar Galaxy API with the scalar-galaxy package: installing it, constructing and authenticating the client, and calling API operations."
---

# Scalar Galaxy Rust SDK

Generated Rust client for Scalar Galaxy API, published as `scalar-galaxy`. Use the generated client instead of hand-writing HTTP requests.

## Install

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

## Client setup and authentication

```rust
use scalar_galaxy::Galaxy;

let client = Galaxy::builder()
    .bearer_auth("…")
    .basic_auth_username("…")
    .basic_auth_password("…")
    .api_key_header("…")
    .api_key_query("…")
    .api_key_cookie("…")
    .access_token("…")
    .client_id("…")
    .client_secret("…")
    .build()?;

// Or, reading credentials from the environment:
let client = Galaxy::from_env()?;
```

Set each credential with the builder setter of the same name, or call `from_env()` to read it from its environment variable. A variable that is not set is skipped rather than reported:

- `bearer_auth` (env: `BEARER_AUTH`) — JWT Bearer token authentication
- `basic_auth_username` (env: `BASIC_AUTH_USERNAME`) — Basic HTTP authentication
- `basic_auth_password` (env: `BASIC_AUTH_PASSWORD`) — Basic HTTP authentication
- `api_key_header` (env: `API_KEY_HEADER`) — API key request header
- `api_key_query` (env: `API_KEY_QUERY`) — API key query parameter
- `api_key_cookie` (env: `API_KEY_COOKIE`) — API key browser cookie
- `access_token` (env: `SCALAR_ACCESS_TOKEN`) — OAuth 2.0 authentication
- `client_id` (env: `SCALAR_CLIENT_ID`) — Sets the OAuth client id used for the client-credentials token exchange.
- `client_secret` (env: `SCALAR_CLIENT_SECRET`) — Sets the OAuth client secret used for the client-credentials token exchange.

## Calling operations

```rust
use scalar_galaxy::*;

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    let client = Galaxy::from_env()?;

    let response = client.planets().list().send().await?;

    println!("{:?}", response);

    Ok(())
}
```

Method names, parameter shapes, and response types are generated from the API description — do not guess them. Look up the exact call signature in [api.md](../../../api.md) before writing a call.

## Error handling

Fallible operations return `Result<_, Error>`. `Error::Api` carries the response `status`, `headers`, `request_id` and decoded `body`, and `api.kind()` classifies the status as an `ApiErrorKind` (non-exhaustive, so a match needs a `_` arm). Every other variant is a transport or decoding failure:

```rust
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

## Requirements

- Rust 1.85 or later.
- An async runtime: the client is asynchronous, and the examples run on tokio.

## Reference files

- [README.md](../../../README.md) — full feature tour: authentication, error handling, raw responses, bringing your own HTTP client, testing with MockTransport, tracing, Cargo features, minimum supported Rust version.
- [api.md](../../../api.md) — complete catalogue of every operation with request and response types.
