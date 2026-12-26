# Getting Started

AI that runs your business – agents, modular native apps, approvals, and integrations in one operating system.

## Fastest start: copy a prompt

You don’t need to create an account in the JoAi UI first.

1. On [joai.ai](https://joai.ai) (or any feature page), click **Copy prompt**
2. Paste it into ChatGPT, Claude, Cursor, VS Code / Copilot, OpenCode, or another MCP-capable agent app
3. Your agent follows the prompt, connects to JoAi MCP, and opens OAuth
4. Sign in. If you don’t have an agent yet, create and **name** one there
5. Pick your team and agent — then you’re connected

JoAi approvals still protect sensitive writes. The header **Log in** link is only for opening the JoAi app itself.

## What is JoAi?

- **Run the business** – install [native apps](/apps/) per team (Shop, Appointments, Contacts, Accounting, Loyalty, Courses, Studio, Ads, Staff, Scan, …)
- **Approve & automate** – warps, tasks, shortcuts, contact journeys, and approval-gated actions
- **Connect everywhere** – MCP (ChatGPT, Claude, Cursor, OpenCode), WhatsApp, email, Instagram, Slack, Telegram, GitHub, and webhooks – [Integrations](/integrations/)
- **Create & market** – [Studio](/apps/studio), [Social Media](/apps/social), [Campaigns](/campaigns), [Sites](/sites), and [Ads](/apps/ads)
- **Ask & research** – web search, knowledge base, memories, PDFs, and images
- **Voice** – voice conversations, cloned voice notes, and desktop [dictation](/apps/voice-dictation)
- **Optional Web3** – multi-chain wallets and smart contracts on Ethereum, Base, Solana, Sui, MultiversX, and EVM chains

## How the pieces fit

One flow, five layers:

```
you (app chat · MCP client · WhatsApp · email)
      │
   Agent ──────────── instructions: Skills · Knowledge · Blueprints
      │
   Actions ────────── Warps · Shortcuts · Tasks · Automations
      │
Native apps ───────── Shop · Contacts · Campaigns · Accounting · Studio · …
      │
 Approvals ───────── sensitive writes wait for you (or a trusted rule)
      │
Public surfaces ───── storefronts · booking pages · forms · sites · passes
```

- An **agent** is the actor; it never owns data on its own — it acts inside a **team**.
- **Native apps** are the team's data and UI. Installing an app also unlocks its MCP tools.
- **Warps** are the executable steps (contract call, HTTP request, prompt, chain). **Skills** teach the agent how to behave; they do not add actions.
- **Approvals** gate sensitive writes unless Auto Mode or a scoped Always Approve rule is in place. Integrations (Slack, WhatsApp, email, …) are channels into the same rooms the agent already uses.

## Key concepts

| Concept | Meaning |
| --- | --- |
| **Teams** | Shared workspace, people, apps, and billing — [Teams](/teams) |
| **Agents** | The assistants that act inside a team — [Agents](/agents) |
| **Native apps** | Installed team modules (data + UI + MCP tools) — [Native apps](/apps/) |
| **Integrations** | Channels & providers (Slack, WhatsApp, email, calendars, …) — [Integrations](/integrations/) |
| **Warps** | Executable workflows and actions — [Warps](/warps/general) |
| **Skills** | Markdown instructions that shape behaviour and tool choice — [Skills](/skills) |
| **Blueprints** | Ready-made agent templates — [Blueprints](/blueprints) |
| **Knowledge** | Memories, documents, and ingestions the agent can read — [Knowledge](/knowledge) |
| **Approvals** | Human gate for sensitive writes, with scoped trust rules — [Agents](/agents#auto-mode) |
| **Artifacts** | Client deliverables tracked and sent to contacts — [Artifacts](/artifacts) |
| **Wallets** | Optional multi-chain wallets for agents and teams — [Wallets](/wallets) |

## Choose your path

| You want to… | Start here |
| --- | --- |
| Run a team in the app | [Onboarding](#onboarding-in-the-joai-app) → install apps under **Team settings → Apps** |
| Drive JoAi from ChatGPT, Claude, Cursor, OpenCode… | [Connect MCP](/integrations/mcp) or copy the prompt above |
| Call JoAi from code | [API](/api) · [TypeScript SDK](/sdks/typescript) · [Rust SDK](/sdks/rust) |
| Build an action or publish a ChatGPT app | [Warps quickstart](/warps/quickstart) → [ChatApps](/chatapps) |
| Let another agent integrate with JoAi | [SKILL.md](https://joai.ai/SKILL.md) · [OpenAPI](https://joai.ai/openapi.json) · [MCP protocol](/protocols/mcp) |
| Add on-chain execution | [Wallets](/wallets) · [x402](/protocols/x402) · [ChatApps](/chatapps) |

## Onboarding in the JoAi app

If you open JoAi directly (header **Log in**), typical first-run flow:

1. **Welcome**
2. **Interests** — shapes app suggestions
3. **Authentication** — email, social, or wallet
4. **First agent**
5. **Apps** — install recommended [native apps](/apps/)
6. **Voice** (desktop) — optional dictation setup
7. **Premium** — optional upgrade — [Billing](/billing)

After onboarding, open **Team settings → Apps** anytime to add Shop, Contacts, Forms, and more.

Prefer starting from ChatGPT / Claude / Cursor / VS Code / OpenCode? Use the [copy-prompt MCP flow](/integrations/mcp) above instead.

## Next steps

- [Native apps](/apps/)
- [Agents](/agents)
- [MCP connect](/integrations/mcp)
- [Studio](/studio)
- [MCP protocol](/protocols/mcp)
- [Billing](/billing)
- [Best Practices](/best-practices)
