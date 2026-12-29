# Client proposals

A client proposal is a configurable, shareable scope created after a discovery conversation. It is not a Document and it is not yet a formal quote.

## How it works

1. Compose a proposal for one JoAi contact from the team’s existing services or product variations. Add a **custom item** for client-specific scope that should not clutter the catalog, one-time or recurring. A coupon can be attached when it applies.
2. Mark foundation work as required. The client can review it but cannot remove it. Optional items remain selectable on the shared page.
3. Share the private link returned by the API. When an access code is configured, pass it only via the `X-Proposal-Password` header on the public endpoints.
4. The client reviews the selection in a confirmation dialog, then confirms once.
5. JoAi creates exactly one quote order with the chosen items and sends the quote-confirmation email to the contact, including a quote PDF.

Confirmation is idempotent: retrying the same confirmation returns the existing converted proposal and does not create a second quote.

## Payment schedule

Proposals carry a structured payment schedule. Each milestone has a `label`, a share in `percentageBasisPoints` (for example `3000` = 30%), a `trigger` (`on_acceptance`, `after_days`, or `manual`), optional `triggerOffsetDays` for `after_days`, and optional `dueDays` for the payment term. The shares must add up to `10000` (100%). Send the list as `paymentMilestones` when creating or updating a proposal; responses and the shared proposal include it, using a default 100% payment on acceptance with 7 days payment term when no schedule is stored.

Set the team default under **Shop → Settings → Storefront → Default payment schedule** (team setting `proposals.payment_schedule`). New proposals start with that schedule and can override it individually.

When the client accepts the proposal, the schedule is snapshotted onto the quote order with exact net, tax, and gross cents per milestone. A single 100% milestone uses the quote order itself. A split schedule keeps the quote as the parent, triggers `on_acceptance` milestones immediately as separate payable orders, and leaves `after_days` milestones for the hourly due trigger and `manual` milestones for the team action `POST /v1/orders/{order}/payment-milestones/{paymentMilestone}/trigger`. Each payment order reuses the normal order payment, invoice, and reminder flow; paying it marks its milestone paid, canceling a payment order voids its milestone, and canceling the quote voids its open milestones and cancels any open milestone payment orders.

After acceptance, team admins can replace the schedule of an order or accepted quote with `PUT /v1/orders/{order}/payment-milestones` (`paymentMilestones` array with the same shape). The replacement validates and recalculates every milestone, deletes open pending milestone payment orders, and triggers `on_acceptance` milestones again. Once any milestone is paid the schedule is locked and the API returns `422`. The PWA exposes this for team admins in **Shop → Subscriptions**, where the linked order payment schedule opens in the schedule editor. The SDKs expose the flow through `paymentMilestones` on proposal create/update, `orders.triggerPaymentMilestone(orderId, milestoneId)` / `orders().trigger_payment_milestone(order_id, milestone_id)`, and `orders.updatePaymentSchedule(orderId, paymentMilestones)` / `orders().update_payment_schedule(order_id, payment_milestones)`; MCP uses `update_order_payment_schedule`.

## Quote behavior

A quote is a pre-order, not an invoice:

- No invoice number or invoice PDF is created at quote time.
- No subscription is created at quote time, even when the selected items are recurring.
- Inventory is not reserved at quote time.
- Custom proposal items become custom order lines with the team’s default tax class. They do not create a catalog service or product. A custom item carries its own `pricingModel` and `minimumTermDays`, so recurring plans such as 19 €/month work without a catalog service; subscriptions still depend on the confirmed quote.

The quote becomes an order when the team accepts/confirms it through the normal order status flow. Inventory, invoice, and billing behavior then apply according to the team’s stock and payment configuration. Recurring items on the confirmed order — including custom proposal items with a recurring `pricingModel` such as `monthly` — create a subscription whose items snapshot name, price, pricing model, minimum term, and tax. For custom recurring items, one contract subscription holds all recurring lines; the hourly renewal job creates the next pending renewal order and invoice for the items due in that cycle, advances their per-item `next_renewal_at`, and updates the subscription `renews_at`; one-time items are not renewed and mixed intervals are supported. The subscription also records the delivery profile and can be managed like any other subscription (pause, skip, resume, cancel).

## API and SDK

Authenticated team members can create, list, inspect, update, archive, publish, and delete proposals. Item editing is available through a dedicated item API. Team stats are available at `GET /v1/proposals/stats` (`totalCount`, `sentCount`, `convertedCount`, `pipelineValueCents`). Responses include a ready-to-share `shareUrl`; use it instead of constructing the URL yourself.

Proposal endpoints:

- `POST /v1/proposals` — create a proposal
- `GET /v1/proposals` — list proposals (archived proposals are hidden unless `includeArchived=true`)
- `GET /v1/proposals/{id}` — read one proposal with its items
- `PUT /v1/proposals/{id}` — update proposal metadata, including `paymentMilestones`
- `DELETE /v1/proposals/{id}` — delete a draft, expired, or archived proposal
- `POST /v1/proposals/{id}/archive` — archive an editable proposal
- `POST /v1/proposals/{id}/publish` — mark a proposal ready to share; does not send an email
- `PUT /v1/proposals/{id}/items` — replace the complete item list
- `POST /v1/proposals/{id}/items` — add one item
- `PUT /v1/proposals/{id}/items/{itemId}` — update one item
- `DELETE /v1/proposals/{id}/items/{itemId}` — remove one item

Each item is either a catalog item or a custom item:

- **Catalog item:** `{ id, type: "service" | "productVariation", required?, quantity?, minimumTermDays?, choiceGroup?, position?, price? }`. `price` is an optional unit-price override in cents.
- **Custom item:** `{ type: "custom", name, description?, price, pricingModel?, required?, quantity?, minimumTermDays?, choiceGroup?, position? }`. `price` is the fixed unit price in cents; `name` and `price` are required. `pricingModel` defaults to `one-time` and accepts the same values as a service (`one-time`, `weekly`, `biweekly`, `monthly`, `quarterly`, `yearly`), so a custom item can recur. Custom items have no catalog ID.

A proposal must keep at least one item. Removing the last member of a choice group clears that group. `name`, `description`, and `pricingModel` can only be updated on custom items, and a custom item’s price cannot be cleared. On catalog items, sending `price: null` restores the catalog price.

An item can depend on another item in the same proposal through `requiresItemId`, for example a one-time setup item that requires its monthly module. When creating a proposal or replacing its full item list, give items a unique `key` and set `requiresKey` on a dependent item to the prerequisite item key; the API resolves both to `requiresItemId`. Adding or updating a single item accepts `requiresItemId` directly, and `null` clears the dependency. The prerequisite must belong to the same proposal; self-references and cycles are rejected. Confirming or pricing a dependent item without its prerequisite selected returns a validation error, and the shared page keeps the dependent item disabled until the prerequisite is selected and deselects it when the prerequisite is removed.

Proposal admin endpoints are team-scoped. Create the client with the active team once and omit team arguments from the calls:

```ts
import { createClient } from '@joai/sdk'

const client = createClient({ apiToken, team })
client.proposals.create(input)
client.proposals.list({ page, perPage })
client.proposals.stats()
client.proposals.analytics({ range })
client.proposals.get(id)
client.proposals.archive(id)
client.proposals.publish(id)
client.proposals.delete(id)
client.proposals.setItems(id, items)
client.proposals.addItem(id, item)
client.proposals.updateItem(id, itemId, input)
client.proposals.removeItem(id, itemId)
client.proposals.getShared(slug, password?)
client.proposals.confirm(slug, password?, itemIds)
```

The client-facing endpoints are `GET /v1/proposals/shared/{slug}` and `POST /v1/proposals/shared/{slug}/confirm`.

## Branded proposal links

Set the team's **Proposal link** under **Shop → Einstellungen → Storefront** to the client site's offer page, for example `https://ihre-website.at/angebot`. JoAi appends `?proposal={slug}` to that URL. Leave it empty to keep using the JoAi proposal page.

The page itself is part of the client's JoAi Site — the site's domain, site key and content slug make the URL resolve. Do not create a separate site per proposal.

Agents with team-manage access can set the same value through MCP with `update_team_settings` (`key: proposals.share_base_url`).

## Analytics

Each shared proposal records client opens and confirmations as team events (`proposal_viewed`, `proposal_confirmed`). Shop → Proposals shows views, last opened and a 14-day trend for the last 90 days, plus the conversion rate; agents read the same data with `GET /v1/proposals/analytics?range=7|30|90`. The contact's Activity timeline also shows passive "Proposal opened" and "Proposal accepted" entries, with opening entries collapsed to one per proposal per day. Metadata and link-preview requests are not counted as views.

Link previews are ignored, and repeated opens by the same contact collapse into one event per 10 minutes. A confirmation is recorded only when the quote is actually created, so retrying the confirmation does not count twice. Both event names are available as team-scoped event steps in [Funnels](/apps/funnels).

## For agents (MCP)

Requires the **Shop** app. Proposal tools are part of Shop admin tooling:

| Tool | Purpose |
| --- | --- |
| `create_client_proposal` | Create a proposal from service/product variation IDs or custom items. Returns `id` and `shareUrl`; does **not** create a quote. |
| `list_client_proposals` | List proposals with status (`draft`, `sent`, `converted`, `expired`, `archived`) and `quoteId`. |
| `get_client_proposal` | Read one proposal with its items, payment schedule, status, share URL, and quote. |
| `update_client_proposal` | Update editable proposal metadata and the payment schedule (`paymentMilestones`); omitted fields stay unchanged. |
| `set_client_proposal_items` | Replace the complete item list, for example to restructure a proposal or dissolve choice groups. |
| `add_client_proposal_item` | Add one service, product variation, or custom item to a proposal. |
| `update_client_proposal_item` | Update required flag, quantity, minimum term, choice group, position, or price; on custom items also name, description, and pricing model. |
| `remove_client_proposal_item` | Remove one item. The last remaining item cannot be removed. |
| `archive_client_proposal` | Hide an editable proposal from the default list and public share page. |
| `publish_client_proposal` | Mark a proposal ready to share. This does not send an email. |
| `delete_client_proposal` | Delete a draft, expired, or archived proposal. Sent, converted, and quoted proposals cannot be deleted. |
| `update_order_payment_schedule` | Replace the payment schedule of an order or accepted quote; paid milestones lock the schedule. |

Key inputs for `create_client_proposal`: `contactId`, `title`, `items` (`id` + `type: service|productVariation`, or `type: custom` with `name`, optional `description`, `price` in cents, and optional `pricingModel`), optional `required`/`quantity`/`position`/`minimumTermDays`/`choiceGroup`, optional `key` and `requiresKey` for item dependencies, optional `objective`, `intro`, `nextStep`, `agreements`, `paymentMilestones` (array of `{ label, percentageBasisPoints, trigger, triggerOffsetDays?, dueDays? }`), `couponId`, `validUntil`, `password`, and `send` (default `true`). `update_client_proposal` accepts the same metadata fields plus `paymentMilestones`; omit `paymentMilestones` to keep the current schedule.

Item tools use `proposalId` plus `items` or `itemId`. For catalog items `price` is an optional unit-price override in cents. For custom items `name`, optional `description`, fixed `price` in cents, and `pricingModel` are part of the item; `update_client_proposal_item` updates them directly, and `pricingModel: null` resets a custom item to `one-time`. `update_client_proposal_item` accepts `null` for `minimumTermDays`, `choiceGroup`, `requiresItemId`, or catalog `price` to clear the value and restore the catalog price. Custom item prices cannot be cleared. On `create_client_proposal` and `set_client_proposal_items`, use `key` + `requiresKey` to link a dependent item to its prerequisite in the same list; `add_client_proposal_item` and `update_client_proposal_item` accept `requiresItemId` for an existing item.

Use the returned `shareUrl`; do not rebuild it. There is no MCP confirm tool — the client confirms on the public page, which creates the single quote idempotently.

## Shared page

The API returns a ready-to-share `shareUrl` for each proposal, pointing at JoAi's first-party offer page: `/{locale}/proposals?proposal={slug}`. Always use the value returned by `create_client_proposal` or `GET /v1/proposals`.

The shared page renders the proposal copy in the team’s language (no per-visitor language switcher), with the required/optional items. Required items are locked; optional items are selectable. Dependent items stay disabled until their prerequisite is selected and are deselected when the prerequisite is removed. Confirmation opens a summary of the selection before submitting. Converted proposals expose `selectedItemIds` so a revisit shows the accepted selection.

A `403` response includes `requiresPassword`: `true` means the access code is missing or wrong; `false` means the proposal is unavailable or expired, so do not show the password prompt.

Do not construct or rewrite the share URL. JoAi hosts the offer page and renders it with the team's branding and language.

## Automating from discovery notes

Use the **Create a client proposal** JoAi action after the notes have been reviewed. It accepts a contact, catalog items or custom items, required flags, tailored copy, an optional coupon, expiry, and access code.

Prefer existing services/product variations when the offering is reusable or bookable. Use custom items for bespoke one-time or recurring scope so the service catalog stays clean. Never invent contacts or customer emails for tests.
