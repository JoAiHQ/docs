# MCP

MCP (Model Context Protocol) connects JoAi agents to ChatGPT, Claude, Cursor, Grok, VS Code / Copilot, OpenCode, Windsurf / Devin Desktop, Zed, Cline, JetBrains / Junie, Google Antigravity / Gemini, Perplexity, Mistral Vibe, Meta Muse, Raycast, and other MCP clients. Codex is legacy. Tools are gated by installed [native apps](/apps/) plus core agent tooling.

New users can start without opening the JoAi UI first: copy the marketing setup prompt from [joai.ai](https://joai.ai), paste it into an MCP client, complete OAuth, and create/name an agent there if needed. See [MCP connect](/integrations/mcp) and [Getting started](/introduction/getting-started).

## Endpoints

| Endpoint | Use |
| --- | --- |
| `https://cortex.joai.ai/mcp` | Unified MCP (OAuth; optional `?agent={uuid}` prefill) |
| `https://cortex.joai.ai/mcp/agents/{agentUuid}` | Agent-scoped (OAuth; `prompt_agent` may be [x402](/protocols/x402)-gated) |
| `https://cortex.joai.ai/mcp/apps/{appSlug}` | App / brand MCP |

Discover OAuth: `GET https://cortex.joai.ai/.well-known/oauth-authorization-server`

Server card (name, transport, and a preview tool list — confirm live tools with `tools/list`): `https://joai.ai/.well-known/mcp/server-card.json`

Full machine contract: [SKILL.md](https://joai.ai/SKILL.md).

## Two MCP ideas

1. **Agent MCP** — unified tool catalog for a team agent (this page)
2. **Dynamic MCP per Warp** — Warps/ChatApps can expose MCP servers for publishing into ChatGPT etc. — see [ChatApps](/chatapps)

## Skills over MCP

Cortex MCP servers implement the official **Skills extension** (`io.modelcontextprotocol/skills`, SEP-2640): the server advertises it in `server/discover` under `capabilities.extensions`, lists skills with `skills/list` / `skills/get`, and serves each skill file as a resource under `skill://…` (for example `skill://studio-render/SKILL.md`, readable via standard `resources/read`). Clients that support the extension (Claude, Claude Code, VS Code Copilot, OpenCode, MCPJam, Inspector, etc.) can load the skill with digest verification; other clients can still read the same URI as an ordinary resource, and the agent-scoped server points to it from its `instructions`.

The first bundled skill is **`studio-render`** — how to use Studio with team **Elements**, Skills, Media, `studio_send` → `studio_produce` → `studio_wait` → `studio_export`, QA and licensing checks, and the server-side render-provider model (Canvas/WebGL, FFmpeg, 3D via Baku today, future providers). Its references include `references/elements.md`, `references/studio-flow.md`, `references/render-providers.md` and `references/qa.md` under `skill://studio-render/`.

## Core tools

Always useful (confirm with `tools/list`):

| Tool | Purpose |
| --- | --- |
| `prompt_agent` | Chat / instruct the agent (room-aware) |
| `joai_agent_info` / `joai_list_agents` | Agent metadata; `joai_list_agents` lists the current team or accepts a `team` slug |
| `list_public_teams` | Public teams |
| `ingest_knowledge` | Queue ingestion |

## Team admin tools

`create_team`, `update_team`, `update_team_settings`

## Agent tooling (examples)

| Area | Tools |
| --- | --- |
| Studio | `studio_send`, `studio_produce`, `studio_wait`, `studio_export` · elements and templates: see [Studio](/apps/studio#for-agents-mcp) and [Studio templates](/apps/studio-templates#mcp-tools) |
| Memories | `create_memory`, `update_memory`, `search_memories` |
| Skills | `list_skills`, `create_skill`, `update_skill`, `delete_skill` |
| Shortcuts | `list_shortcuts`, `create_shortcut`, `update_shortcut`, `delete_shortcut` |
| Documents / media | `list_documents`, `create_document`, … · `media_list`, `media_upload`, `media_update`, `media_delete` |
| Private warps / apps | `list_private_warps`, `create_private_warp`, … · `create_private_app` |
| Rooms | `create_room`, `list_rooms` (team-wide, optional `team` slug), `get_room_messages`, `list_messages` (team-wide, filter by a message meta path) |
| Secrets | `secret_list`, `secret_status`, `secret_set`, `secret_clear` (keys/status only — never values) |
| Misc | `execute`, `search`, `character_update`, `create_api_token`, `check_warp_executions`, `loyalty_leaderboard` |

Native-app tools (Board, Shop, Contacts, Forms, …) are documented on each [native app](/apps/) page.

## Rooms

Create/reuse durable MCP rooms:

`POST https://api.joai.ai/mcp/rooms`

Pass `room` into `prompt_agent`. Stream: `GET https://cortex.joai.ai/agents/stream/{roomId}?streamToken={streamToken}`

Manage rooms in product under **Agent settings → Rooms**.

## Room messages

Every channel writes into a room; the room is the record, not the transport. Nightmail, Resend, Gmail, IMAP and other providers are transport. Email providers sit on the Chat SDK adapter layer, one adapter per provider, selected by the integration.

### Inbound

- Inbound mail is written by the transport connector through `POST /v1/agents/{agent}/room/message` with `deliver: false` and `role: external`. The API resolves the contact and room and fires `room.message`.
- One room message per provider message id. Before writing an inbound message, check `get_room_messages` for that `externalMessageId` and skip it if it already exists.
- Email replies continue the provider thread of the last message in the room, so a customer sees one conversation instead of a new mail per answer.

### Outbound

- Outbound sends use the contact message send action (`joai-contact-message-send`). It records the delivered message itself; pass `meta: { custom: { template: "..." } }` and the channel comes from the room integration.
- Set `deliver: false` (warp input `deliver`) to record a message that was typed and sent by hand outside JoAi: the message and its meta are stored on the contact/room and appear in the timeline, but nothing is dispatched and no campaign delivery is tracked.
- Every outbound send that may be retried carries an `idempotencyKey`. A replay with the same key returns the stored message instead of sending a second one; a keyed send whose delivery failed releases its key so the retry can send exactly once.
- Attachments are uploaded to the email provider first and referenced by id; a provider refusal comes back as a delivery error with its status and a `retryable` flag, never as a silent drop.

### Reading outreach

- Read outreach performance across every room with `list_messages` and a meta path filter such as `meta: "custom.template:probe-mainnet"`. The result is newest-first and paginated; the REST equivalent is `GET /v1/messages?team={team}&filter[meta]=custom.template:probe-mainnet`. A meta filter requires `created_after` (ISO date): it scans the team's messages, so the window keeps the query fast.

## Room events

Agents can subscribe to durable room events over MCP:

| Event | Payload |
| --- | --- |
| `room.message` | `message.id`, `room`, `contactId`, `channel`, `role`, `text`, `subject`, `externalMessageId` |

`room.message` fires once the message is stored, on any channel. Filter with `role` and `channel` in the subscription arguments. Use it for inbound handling instead of per-channel provider events; `item.created` and `item.updated` cover board items.

## Credits & usage

MCP tool calls consume **credits** from your plan. See [Billing](/billing).

### Credit cost per call

| Call Type | Credits |
|-----------|---------|
| Read (query, data fetch) | 1 credit |
| Write (transfer, contract interaction) | 2 credits |

### Plan allowances

| Plan | MCP credits per month |
| --- | --- |
| Free | 50 |
| Starter | Tiered allowance, higher than Free |
| Pro / Business | Tiered allowance, higher than Starter |

Paid allowances scale by tier and are shown live for your team under **Settings → Usage & Billing** — those numbers are the source of truth. Credits reset each billing cycle.

## Related

- [MCP integration](/integrations/mcp) — connect from Agent settings
- [Agents](/agents)
- [Native apps](/apps/)
- [Billing](/billing)
- [x402](/protocols/x402)
- [Google A2A](/protocols/google-a2a)
- [ChatApps](/chatapps)
- [API](/api)
- [Integrations](/integrations/)
- [SKILL.md](https://joai.ai/SKILL.md)
