# Rust SDK

Official Rust SDK for the [JoAi API](https://api.joai.ai/docs): [`joai-sdk`](https://github.com/JoAiHQ/sdks/tree/dev/rust).

- Async client built on `tokio` and `reqwest` (Rustls, no OpenSSL requirement)
- Mirrors the TypeScript SDK resource/method surface (86 resources, 859 methods, 100% parity)
- Typed response models generated from the TypeScript SDK and `@joai/core` declarations into `joai_sdk::types` (structs, lists, maps, options, tagged and untagged unions)
- Typed auth, staff, team and multipart/binary helpers; `Team` mirrors the authenticated `TeamPrivate` payload with permission/access helpers
- Response payloads are unwrapped from the API `{ "data": ... }` envelope; void endpoints accept empty/null bodies and explicit JSON `null` falls back to field defaults
- `download_asset` helper for absolute asset URLs with size/timeout limits

## Install

```sh
cargo add joai-sdk serde_json tokio --features tokio/macros,tokio/rt-multi-thread
```

The client is async and uses `reqwest` with Rustls.

## Quick start

```rust
use joai_sdk::{JoAiClient, JoAiClientConfig};

#[tokio::main]
async fn main() -> joai_sdk::Result<()> {
    let client = JoAiClient::new(JoAiClientConfig {
        api_token: Some(std::env::var("JOAI_API_TOKEN").unwrap()),
        team: Some("my-team".into()),
        locale: Some("en".into()),
        ..Default::default()
    })?;

    let teams = client.teams().list().await?;
    println!("{teams:?}");

    let today = client.staff().me_today(None).await?;
    println!("{today:?}");

    Ok(())
}
```

## Configuration

```rust
use joai_sdk::client::Env;
use joai_sdk::{JoAiClient, JoAiClientConfig};

let client = JoAiClient::new(JoAiClientConfig {
    api_token: Some("…".into()),
    team: Some("my-team".into()),
    env: Some(Env::Devnet), // Mainnet (default), Testnet, Devnet
    locale: Some("de".into()),
    agent_auth_key: Some("…".into()),
    base_url_override: None,
})?;
```

| Field | Behavior |
| --- | --- |
| `api_token` | Sent as `Authorization: Bearer …` |
| `team` | Sent as `X-Team` |
| `env` | Selects `api.joai.ai`, `testnet-api.joai.ai` or `devnet-api.joai.ai` |
| `locale` | Sent as `Accept-Language` |
| `agent_auth_key` | Sent as `X-Agent-Auth-Key` |
| `base_url_override` | Overrides the environment base URL (local/custom deployments) |

Helper methods on `JoAiClient`:

```rust
let other_team = client.with_team(Some("other-team".into()));
let with_other_token = client.with_token(Some("token".into()));
client.clear_cache();
```

## Examples

### Staff self-service

```rust
use serde_json::json;

let entry = client
    .staff()
    .me_clock(json!({
        "type": "clock_in",
        "clientUuid": "local-idempotency-key"
    }))
    .await?;
println!("{}", entry.occurred_at);

let absences = client.staff().me_absences(Some(2026)).await?;
println!("{absences:?}");
```

### Resource access and typed responses

Resources are available as accessors on `JoAiClient` and map to the TypeScript SDK names/endpoints. Every typed response method returns concrete Rust models instead of raw JSON:

```rust
use joai_sdk::types::{ChallengeEvaluation, Place, StaffToday};

let today: StaffToday = client.staff().me_today(None).await?;
let places: Vec<Place> = client
    .places()
    .list(Some(serde_json::json!({ "team": "my-team" })))
    .await?;
let visible: bool = places
    .first()
    .map(|place| place.active)
    .unwrap_or(false);

// Discriminated unions from the TypeScript contract deserialize by tag:
let evaluation: ChallengeEvaluation = serde_json::from_value(serde_json::json!({
    "policy": "code",
    "answers": ["42"]
}))?;
```

`joai_sdk::types` contains the typed response models (also available through the resource modules for auth, staff and teams). Only deliberately dynamic JSON shapes (for example `ContentValue`, arbitrary configuration maps and the `schema/fetch-url` proxy response) stay `serde_json::Value`; request payload arguments remain `serde_json::Value` so new optional fields pass through unchanged.

Generated resource methods live in `src/resources/api.rs`; multipart, binary and local helpers (such as media attach/upload, voice transcription and analytics snippets) live in `src/resources/extras.rs`. Typed auth, team and staff helpers live in their own resource modules and re-export their models from `joai_sdk::types`.

### Proposal payment milestones

```rust
use serde_json::json;

let proposal = client
    .proposals()
    .create(json!({
        "contactId": "contact_1",
        "title": "Website relaunch",
        "items": [{"id": "service_1", "type": "service"}],
        "paymentMilestones": [
            {"label": "Deposit", "percentageBasisPoints": 3000, "trigger": "on_acceptance", "dueDays": 7},
            {"label": "Final payment", "percentageBasisPoints": 7000, "trigger": "manual", "dueDays": 7}
        ]
    }))
    .await?;

let quote = client
    .orders()
    .trigger_payment_milestone(json!("quote_1"), json!("milestone_1"))
    .await?;
let rescheduled = client
    .orders()
    .update_payment_schedule(
        json!("quote_1"),
        json!([
            {"label": "Deposit", "percentageBasisPoints": 3000, "trigger": "on_acceptance", "dueDays": 7},
            {"label": "Final payment", "percentageBasisPoints": 7000, "trigger": "manual", "dueDays": 7}
        ]),
    )
    .await?;
if let Some(milestones) = quote.payment_milestones {
    println!("{:?}", milestones.iter().map(|m| &m.label).collect::<Vec<_>>());
}
```

### Error handling

Methods return `joai_sdk::Result<T>`:

```rust
match client.staff().me_today(None).await {
    Ok(today) => println!("{today:?}"),
    Err(joai_sdk::Error::Api { status, message, body }) => {
        eprintln!("JoAi API error {status}: {message} ({body})");
    }
    Err(err) => return Err(err),
}
```

### Assets

```rust
let bytes = client.download_asset("https://cdn.example/logo.png", 2 * 1024 * 1024).await?;
```

`download_asset` applies a timeout and byte limit and never sends the JoAi bearer token to third-party hosts.

## Development and parity

```sh
cargo test --manifest-path rust/Cargo.toml
cargo clippy --manifest-path rust/Cargo.toml --all-targets -- -D warnings
npm run parity:check
```

`tests/conformance.rs` verifies every generated method's HTTP method, path and body shape against the TypeScript SDK contract.

## Related

- [TypeScript SDK](/sdks/typescript)
- [SDK overview](/sdks/)
- [API reference](https://api.joai.ai/docs)
- [API Tokens](/integrations/api-tokens)

## Source and license

[github.com/JoAiHQ/sdks](https://github.com/JoAiHQ/sdks) · MIT
