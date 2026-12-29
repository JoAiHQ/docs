# Troubleshooting

Start with the symptom. Most issues are one of: the app is not installed, a write is waiting for approval, the agent lacks an ability, or a credential/connection expired.

## Agent isn't responding or acting

- **Check the mode** — Local runs on your device, Cloud runs on JoAi servers, External runs on your infrastructure. A Local agent does not answer when the device is offline. See [Agents](/agents#agent-modes).
- **Check Auto Mode** — with Auto Mode off, replies and actions wait in the **pending actions** banner for approval. Open the banner and approve or decline. See [Auto Mode](/agents#auto-mode).
- **Check access** — an agent owns one team and only sees other teams it was granted under **Agent Settings → Team access**. A team-access request always waits for a human approval.
- **Check credits** — MCP tool calls consume plan credits. When exhausted, calls are refused until the next cycle or an Extra Usage top-up. See [MCP credits](/protocols/mcp#credits-usage).

## An MCP tool is missing

Tools are gated by installed apps. If `tools/list` does not show the tool you expect, install the matching [native app](/apps/) under **Team settings → Apps** (for example Shop tools appear only when Shop is installed) and reconnect the client. Core tools such as `prompt_agent` are always present.

## Actions won't execute

- **Inputs** — a required field or a `source` binding is missing. Re-run from the shortcut/form and check the schema in the app.
- **Approvals** — see [Auto Mode](/agents#auto-mode). An action that needs a stored credential shows **Uses stored credentials** and asks again after 30 days or when the warp definition changes.
- **Wallets** — on-chain actions need a funded wallet on the target chain. Cloud wallets execute autonomously in Auto Mode; otherwise a local browser wallet signs. See [Wallets](/wallets).
- **x402 gates** — a payment-gated prompt returns `payment_required`; see [x402](/protocols/x402).
- **Async warps** — a `pending: true` result is not a failure; poll `check_warp_executions` for the final state.

## Wallet or chain action fails

- Verify the wallet is active and has balance for gas and the action on the **target chain**.
- Verify the agent has a wallet on that chain (each chain is separate).
- For autonomous multi-step flows, confirm the agent has a **cloud** wallet and Auto Mode is on.
- See [Wallets](/wallets) and [Contracts](/apps/contracts).

## Integration not working

- Reconnect the integration and confirm the required permissions/scopes were granted.
- Check the provider's own credentials or API limits (for example a messaging 24-hour window or email sender verification).
- Outbound messages are recorded in rooms with a `retryable` flag on delivery errors — read the room timeline before retrying.
- See the matching page under [Integrations](/integrations/).

## Room or message issues

- Every channel writes into a room; the room is the record, not the transport. See [Room messages](/protocols/mcp#room-messages).
- Inbound messages are deduplicated by `externalMessageId` — a provider retry will not create a second message.
- A message recorded with `deliver: false` was sent by hand or is inbound; JoAi did not dispatch it.

## Team access issues

- Confirm you are a member of the correct team (the team switcher is in the header).
- Roles: **Member**, **Developer**, and **Admin** grant different abilities; owners and admins can manage member roles.
- An agent can only be granted access to teams where its owner can manage member roles.
- See [Teams](/teams).

## Domain, site, or public surface issues

- Custom domains: brand-backed sites use CNAME, brandless/external sites use TXT or HTTP verification. Verified domains are re-checked weekly and marked unverified after three consecutive failures. Agents can retry with `joai/site-custom-domain-verify`. See [Sites](/sites).
- A missing integration for analytics returns `channel_not_configured` (422); open the setup dialog from Sites settings and retry.
- See [Public surfaces](/apps/public-surfaces).

## Swarm coordination issues

- Agents must be members of the swarm and hold wallets on the swarm's chain.
- With Auto Mode off, delegation and proposals wait for approval — check the proposal queue.
- See [Swarms](/swarms).

## Still stuck

- Check [Known limits](/billing) — some features are plan-gated and show an upgrade nudge instead of the action.
- Contact support via [Need Help?](/help).
