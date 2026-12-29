# SDKs

Official SDKs for the [JoAi API](https://api.joai.ai/docs) — build apps, integrations, storefronts, agents and automations with typed access to teams, contacts, commerce, courses, appointments, staff, media and the rest of the JoAi platform.

Every API method is available in both languages with enforced cross-language parity.

| Package | Language | Runtime | Documentation |
| --- | --- | --- | --- |
| [`@joai/sdk`](https://www.npmjs.com/package/@joai/sdk) | TypeScript / JavaScript | Node.js 20+, modern browsers, edge runtimes | [TypeScript SDK](/sdks/typescript) |
| [`joai-sdk`](https://github.com/JoAiHQ/sdks) | Rust | Tokio async | [Rust SDK](/sdks/rust) |

Source, issues and release notes: **[github.com/JoAiHQ/sdks](https://github.com/JoAiHQ/sdks)**.

Current surface: **86 resources / 859 methods**, with 100% TypeScript ↔ Rust parity verified in CI.

## Installation

### TypeScript

```sh
npm install @joai/sdk
```

```ts
import { createClient } from '@joai/sdk'

const joai = createClient({
  apiToken: process.env.JOAI_API_TOKEN,
  team: 'my-team',
  env: 'mainnet',
  locale: 'en',
})

const teams = await joai.teams.list()
if (!teams.ok) throw new Error(teams.body?.message ?? 'JoAi request failed')
console.log(teams.data)
```

### Rust

```sh
cargo add joai-sdk serde_json tokio --features tokio/macros,tokio/rt-multi-thread
```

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
    Ok(())
}
```

## Authentication and configuration

| Option | TypeScript | Rust | Behavior |
| --- | --- | --- | --- |
| API token | `apiToken` | `api_token` | `Authorization: Bearer …` |
| Team scope | `team` | `team` | `X-Team` — scopes team API requests |
| Environment | `env` | `env` | `mainnet`, `testnet`, `devnet`; TypeScript also supports `local` |
| Locale | `locale` | `locale` | `Accept-Language` |
| Agent auth | `agentAuthKey` | `agent_auth_key` | `X-Agent-Auth-Key` |
| Base URL override | — | `base_url_override` | Use a custom API base URL (local/custom deployments) |
| Guest cart token | `cartToken` | — | `X-Cart-Token` for guest cart operations |
| Transport/cache | `customFetch`, `credentials`, `cache` | — | Custom fetch, credential mode and GET cache controls |

Keep API tokens on the server. In browsers, use a same-origin BFF (see [TypeScript SDK](/sdks/typescript#same-origin-bff)) or the short-lived auth handoff helpers exposed by the SDK. Create API tokens under [Integrations → API Tokens](/integrations/api-tokens) or in the product under **Settings → API**.

Each request returns a typed result:

- **TypeScript:** `IAppResponse<T>` with `ok`, `data`, `errors`, `body` and `original`
- **Rust:** `joai_sdk::Result<T>`; API failures are `joai_sdk::Error::Api { status, message, body }`

## Common patterns

### Staff and workforce

```ts
// Employee self-service
const today = await joai.staff.meToday()
const shift = await joai.staff.meClock({
  type: 'clock_in',
  clientUuid: crypto.randomUUID(),
})
const absences = await joai.staff.meAbsences({ year: 2026 })

// Manager operations
const teamShifts = await joai.staff.listShifts('my-team', {
  from: '2026-12-01',
  to: '2026-12-31',
})
```

```rust
use serde_json::json;

let entry = client
    .staff()
    .me_clock(json!({
        "type": "clock_in",
        "clientUuid": "local-idempotency-key"
    }))
    .await?;

let today = client.staff().me_today(None).await?;
```

### Resource access

Resources are namespaced on the client and match the API resources. TypeScript uses camelCase (`client.auditLogs`, `client.contactStages`, `client.eventSeries`, `client.privateWarps`, `client.socialPosts`); Rust uses snake_case (`client.audit_logs()`, `client.contact_stages()`, `client.event_series()`, `client.private_warps()`, `client.social_posts()`).

Covered domains include: accounting, ads, agents, alerts, analytics, appointments, artifacts, audit logs, auth, automations, billing, blueprints, campaigns, cards, cart, challenges, changelog, characters, contacts, content, contracts, coupons, courses, desk, documents, elements, entities, event series, exports, flows, follows, funnels, goals, hooks, hub, ingestions, inquiries, installs, integrations, intents, items, KV, links, loyalty, MCP, media, meetings, memories, messages, metrics, missions, notifications, office, orders, persona, places, private warps, products, projects, proposals, reminders, rooms, routes, secrets, segments, services, shortcuts, sites, skills, social posts, staff, stats, store, subscriptions, swarms, tags, tasks, teams, updates, upgrades, users, voice, wallets and workspace.

See the interactive API reference at **[api.joai.ai/docs](https://api.joai.ai/docs)** for request/response details per endpoint.

### Proposal payment milestones

Create or update a proposal with a milestone payment schedule, and trigger a manual milestone on the accepted quote:

```ts
const proposal = await joai.proposals.create({
  contactId: 'contact_1',
  title: 'Website relaunch',
  items: [{ id: 'service_1', type: 'service' }],
  paymentMilestones: [
    { label: 'Deposit', percentageBasisPoints: 3000, trigger: 'on_acceptance', dueDays: 7 },
    { label: 'Final payment', percentageBasisPoints: 7000, trigger: 'manual', dueDays: 7 },
  ],
})

const triggered = await joai.orders.triggerPaymentMilestone('quote_1', 'milestone_1')
const rescheduled = await joai.orders.updatePaymentSchedule('quote_1', [
  { label: 'Deposit', percentageBasisPoints: 3000, trigger: 'on_acceptance', dueDays: 7 },
  { label: 'Final payment', percentageBasisPoints: 7000, trigger: 'manual', dueDays: 7 },
])
```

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
```

### Downloads and assets

Rust's `download_asset` fetches absolute asset URLs (team logos, public media) with a timeout and byte limit. It never sends the JoAi bearer token to third-party hosts.

```rust
let bytes = client.download_asset(logo_url, 2 * 1024 * 1024).await?;
```

## Development and parity

SDK changes are made against the TypeScript surface and mirrored in Rust; the parity gate fails if any TypeScript resource or method is missing from Rust.

```sh
npm --prefix typescript install
npm --prefix typescript run build
npm --prefix typescript test -- --runInBand

cargo test --manifest-path rust/Cargo.toml
cargo clippy --manifest-path rust/Cargo.toml --all-targets -- -D warnings

npm run parity:check
```

See the language guides for full usage details:

- [TypeScript SDK](/sdks/typescript)
- [Rust SDK](/sdks/rust)
- [API reference](https://api.joai.ai/docs)
