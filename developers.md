# Developers

Everything for building on JoAi, in one place. The in-app **Developers** hub (`/developers`) is the team-side entry point; this page maps every builder surface.

## Choose a surface

| You want to… | Use | Start |
| --- | --- | --- |
| Call JoAi from code | REST API + [TypeScript](/sdks/typescript) / [Rust](/sdks/rust) SDKs | [API](/api) |
| Give an AI client JoAi's tools | MCP (OAuth) | [MCP protocol](/protocols/mcp) · [MCP connect](/integrations/mcp) |
| Script the product from a terminal | CLI | [CLI](/cli) |
| React to events or call into JoAi | Webhooks & hooks | [Webhooks & hooks](/webhooks) |
| Define an action or a ChatGPT app | Warps + ChatApps | [Warps quickstart](/warps/quickstart) · [ChatApps](/chatapps) |
| Let another agent integrate with JoAi | Machine contract | [SKILL.md](https://joai.ai/SKILL.md) · [OpenAPI](https://joai.ai/openapi.json) |
| Deploy on-chain logic | Contracts + Wallets | [Contracts](/apps/contracts) · [Wallets](/wallets) |

## Machine-readable entry points

- OpenAPI: `https://joai.ai/openapi.json` ([API reference](https://api.joai.ai/docs))
- Integration skill: `https://joai.ai/SKILL.md` · compact index: `https://joai.ai/llms.txt`
- Auth walkthrough: `https://joai.ai/auth.md`
- OAuth AS metadata: `https://joai.ai/.well-known/oauth-authorization-server`
- MCP server card: `https://joai.ai/.well-known/mcp/server-card.json`
- A2A agent card: `https://joai.ai/.well-known/agent-card.json`
- API catalog: `https://joai.ai/.well-known/api-catalog`

Discover live tools with `tools/list` (MCP) and read the OpenAPI schema rather than copying tool lists into code.

## In the app: `/developers`

| Tab | Purpose |
| --- | --- |
| **Apps** | Developer-oriented apps / ChatApps entry |
| **API** | API tokens — [API Tokens](/integrations/api-tokens), [API](/api) |
| **Contracts** | Shortcut into [Contracts](/apps/contracts) when installed |
| **Upgrades** | Pending agent upgrades (also under Agent settings → Upgrades) |

Open it from the App installer (“developer apps”) or navigate to `/developers`.

## Related

- [API Tokens](/integrations/api-tokens)
- [API](/api)
- [SDKs](/sdks/)
- [MCP](/protocols/mcp)
- [CLI](/cli)
- [Webhooks & hooks](/webhooks)
- [Contracts](/apps/contracts)
- [ChatApps](/chatapps)
- [Agents](/agents)
- [Native apps](/apps/)
- [Integrations](/integrations/)
