# TypeScript SDK

Official TypeScript SDK for the [JoAi API](https://api.joai.ai/docs): [`@joai/sdk`](https://www.npmjs.com/package/@joai/sdk).

- Typed resources for 87 JoAi APIs (teams, contacts, commerce, courses, staff, appointments, media, and more)
- Browser-safe root entry point
- Optional same-origin BFF helpers for keeping bearer tokens in HttpOnly cookies
- Hosted login PKCE helpers and environment-aware client configuration

## Install

```sh
npm install @joai/sdk
```

Requires Node.js 20+ for server usage. Works in modern browsers and edge runtimes.

## Quick start

```ts
import { createClient } from '@joai/sdk'

const joai = createClient({
  apiToken: process.env.JOAI_API_TOKEN,
  team: 'my-team',
  env: 'mainnet',
})

const teams = await joai.teams.list()
if (!teams.ok) {
  throw new Error(teams.body?.message ?? 'JoAi request failed')
}

console.log(teams.data)

const today = await joai.staff.meToday()
if (today.ok) console.log(today.data.clockState)
```

Every resource method returns a typed `IAppResponse<T>`:

```ts
type IAppResponse<T> = {
  ok: boolean
  data: T
  body?: { message?: string; [key: string]: unknown }
  errors?: Record<string, string[]>
  original?: Response
  paymentRequired?: boolean
}
```

## Client configuration

```ts
const joai = createClient({
  apiToken: process.env.JOAI_API_TOKEN,
  team: 'my-team',
  env: 'devnet', // 'mainnet' | 'testnet' | 'devnet' | 'local'
  locale: 'de',
  // Optional:
  agentAuthKey: process.env.JOAI_AGENT_AUTH_KEY,
  cartToken: guestCartToken,
  customFetch: fetch,
  credentials: 'include',
  cache: { enabled: true, shared: false, defaultTtl: 30_000 },
})
```

| Option | Header / behavior |
| --- | --- |
| `apiToken` | `Authorization: Bearer …` |
| `team` | `X-Team` — scopes team API requests |
| `locale` | `Accept-Language` |
| `agentAuthKey` | `X-Agent-Auth-Key` |
| `cartToken` | `X-Cart-Token` for guest cart operations |
| `cache` | In-memory GET cache (`enabled`, `shared`, `defaultTtl`, `overrides`) |
| `customFetch` / `credentials` | Browser/edge transport and credential mode controls |

`env: 'local'` targets `http://api.joai--api.test`.

Useful client helpers:

```ts
const otherTeam = joai.withTeam('other-team') // new client, original unchanged
const fresh = joai.skipCache.meetings.listUpcoming() // bypass GET cache
joai.clearCache()
const stop = joai.subscribeCacheInvalidation((prefix) => {
  console.log('invalidated', prefix)
})
```

## Examples

### Staff self-service

```ts
const clock = await joai.staff.meClock({
  type: 'clock_in',
  clientUuid: crypto.randomUUID(),
})

const absences = await joai.staff.meAbsences({ year: 2026 })
const balance = await joai.staff.meLeaveBalances({ year: 2026 })
```

### Team operations

```ts
const shifts = await joai.staff.listShifts('my-team', {
  from: '2026-12-01',
  to: '2026-12-31',
})

const courses = await joai.courses.list({ team: 'my-team' })
const contacts = await joai.contacts.list({ search: 'anna' })
```

### Proposal payment milestones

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

### Hosted auth and PKCE

```ts
import {
  beginBrowserAppAuth,
  completeBrowserAppAuth,
  createAppAuthRequest,
  exchangeAppAuthCode,
  completePortalSession,
  openPortalSession,
} from '@joai/sdk'
```

Server-side apps can keep the bearer token on their server and use `createAppAuthRequest` + `exchangeAppAuthCode` (PKCE `S256`). Browser apps can use `beginBrowserAppAuth` / `completeBrowserAppAuth` or one of the portal helpers.

### Same-origin BFF

Subpath exports keep server-only helpers out of browser bundles:

```ts
// Browser
import { createBffFetch } from '@joai/sdk/bff'

const bffFetch = createBffFetch({
  apiBaseUrl: 'https://api.joai.ai',
  basePath: '/api/joai',
})
```

```ts
// Server (Node.js only)
import { createBffSessionCodec, handleBffProxy } from '@joai/sdk/server'

const session = createBffSessionCodec({
  cookieName: 'joai_session',
  maxAge: 60 * 60 * 24 * 7,
  path: '/',
  sameSite: 'lax',
  secure: true,
  secret: process.env.JOAI_SESSION_SECRET!, // base64 32-byte key
})
```

The session codec encrypts the bearer token into an HttpOnly cookie. `handleBffProxy` forwards only the allowlisted routes you configure, checks same-origin for non-GET requests, and clears the session cookie on `401` or logout.

### Guest carts

```ts
const client = createClient({ env: 'mainnet', cartToken: guestToken })
await client.cart.add('product', variationId, 2)
```

When the same token is sent with an authenticated request, the guest cart is merged into the user cart and the guest cart is removed.

## Package entry points

| Import | Environment | Purpose |
| --- | --- | --- |
| `@joai/sdk` | Browser, Node, edge | Main client and resources |
| `@joai/sdk/bff` | Browser | `createBffFetch` for same-origin BFF requests |
| `@joai/sdk/server` | Node only | `createBffSessionCodec`, `handleBffProxy`, `resolveRequestOrigin` |

## Related

- [Rust SDK](/sdks/rust)
- [SDK overview](/sdks/)
- [API reference](https://api.joai.ai/docs)
- [API Tokens](/integrations/api-tokens)

## Source and license

[github.com/JoAiHQ/sdks](https://github.com/JoAiHQ/sdks) · MIT
