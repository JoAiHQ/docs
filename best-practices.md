# Best Practices

## Set up an agent that can be trusted

- **Start from a Blueprint**, then trim. Blueprints pre-configure features, wallets, and shortcuts — remove what your team does not use so the agent has fewer tools to pick from.
- **Install only the native apps you need.** Installing an app unlocks its MCP tools for every agent on the team. Missing tools should be a deliberate choice, not an accident.
- **Teach behaviour with Skills, add actions with Warps.** A Skill (markdown under Agent settings → Knowledge → Skills) shapes tone, policy, and tool preference. A Warp is an executable step. If the agent picks the wrong action, write the policy into a Skill. See [Skills](/skills) and [Warps](/warps/general).

## Approvals and Auto Mode

- **Keep Auto Mode off for sensitive writes** — money, customer sends, stock changes, contract calls. Let them queue in pending actions and review them.
- **Use scoped Always Approve rules** instead of "entire trust" where you can — for example only when a specific field matches. Manage or revoke rules under **Agent Settings → Identity → Trusted actions**.
- **Treat stored credentials deliberately.** Approving a card that shows **Uses stored credentials** authorizes that warp version to use those credentials for 30 days; revoke by changing the warp or removing the credential.
- **Grant team access explicitly and sparingly.** Prefer the lowest role (Member) that gets the job done; team-access requests always need a human approval.

## Connecting MCP clients

- **Use least-privilege OAuth scopes** — `mcp:read` for analysis, `mcp:write` only for clients that must change data.
- **Discover tools at runtime with `tools/list`.** Do not hardcode tool lists; they depend on installed apps and change over time.
- **Prefer the unified endpoint** (`https://cortex.joai.ai/mcp`) unless you need an agent-scoped or app-scoped server.
- **Treat tokens, `streamToken`, and payment payloads as secrets.**
- See [MCP](/protocols/mcp) and [MCP connect](/integrations/mcp).

## Automations, campaigns, and sends

- **Pass idempotency keys** on outbound sends that may be retried; a replay returns the stored message instead of sending twice.
- **Read the room timeline** before retrying a failed delivery — delivery errors carry a `retryable` flag.
- **Check usage before a big batch** (campaigns, Studio renders, ad experiments); prefer Extra Usage for short spikes and a plan change for sustained load. See [Billing](/billing).

## Wallets and on-chain actions

- **Never share recovery phrases or private keys**; store backups offline.
- **Give an agent a cloud wallet only on chains it should act on**, and keep the per-chain balance small.
- **Use Auto Mode plus a cloud wallet** for multi-step autonomous flows; otherwise expect local browser signing.
- See [Wallets](/wallets).

## Teams and operations

- **Use clear naming conventions** for agents, rooms, places, and shortcuts so members and MCP clients can find them.
- **Review access and usage regularly** — team roles, agent team access, trusted actions, API tokens, and connected integrations.
- **Keep an eye on alerts and heartbeats** for important events rather than polling dashboards. See [Alerts](/alerts) and [Notifications](/notifications).

## Related

- [Agents](/agents)
- [Teams](/teams)
- [Native apps](/apps/)
- [MCP](/protocols/mcp)
- [Troubleshooting](/troubleshooting)
