# Contacts

Contacts is the CRM native app: people and companies you work with, their properties, activities, and segments. Install **Contacts** under **Team settings → Apps**, then open **Contacts** in the sidebar. Points and wallet passes live in the separate [Loyalty](/apps/loyalty) app.

## Overview

- Store **name, email, phone**, tags, avatars, guest preferences and custom properties
- Log **activities**, view **timeline**, and browse **memories** / **orders** on a contact
- Link contacts with **relations** — family, social, organization, business, and referrals
- Message contacts (email / WhatsApp / SMS when integrations allow)
- Build **segments** for [Campaigns](/campaigns) audiences (segment UI lives under Campaigns)
- Per-contact **Loyalty** membership when [Loyalty](/apps/loyalty) is installed
- Agents manage contacts over **MCP** — always prefer find-or-create over blind create; leave **company** empty unless verified

## In the app

### List

1. Open **Contacts**
2. Search; filter by tags; use overdue / waiting / engagement filters when shown
3. Create a contact or open an existing one

On **mobile**, you can import from the device address book when available (not a CSV bulk import).

### Contact profile

| Area | What it shows |
| --- | --- |
| **Details** | Name, email, phone, tags, social links, consent, custom properties |
| **Activity / timeline** | Logged activities and history (notes, calls, meetings, messages, orders, loyalty, …) |
| **Memories** | Agent memories tied to the contact |
| **Orders** | Shop orders for this contact (when [Shop](/apps/shop) is installed) |
| **Loyalty** | Membership, points, enroll / add / redeem / adjust / history |
| **Relations** | Links to other contacts — family, social, organization, business, referrals |
| **Send message** | Reach out on an available channel |

### Guest preferences

Booking and hospitality teams can store guest preferences as reserved custom properties on the contact: `allergies`, `dietary`, `accessibility`, `seating`, and `preferred_language`. They are edited in the contact **Properties** tab, shown on appointment booking cards and in the edit-booking dialog, and every changed property is recorded in the contact activity log with before/after values. No separate preference table is used; other custom properties continue to work as before.

### Relationships between contacts

Contacts can be linked to each other with a typed relation, which lets you model family trees, friendships, company structures, business networks, and referral chains. Add and remove them from a contact’s **Relations** tab; links are grouped by category, and clicking one opens the linked contact.

| Group | Relation types |
| --- | --- |
| **Family** | `parent_of`, `child_of`, `spouse_of`, `sibling_of`, `aunt_of`, `nibling_of` (niece/nephew) |
| **Social** | `friend_of` |
| **Organization** | `manages`, `reports_to`, `colleague_of` |
| **Business** | `partner_of`, `client_of`, `supplier_of` |
| **Referral** | `referred_by`, `referred` |

Relations are **read from the first contact’s point of view** and stored once in a canonical direction:

- `parent_of` means the first contact is the parent of the second
- `referred_by` means the second contact referred the first
- Adding the inverse (for example `child_of` where `parent_of` already exists) reuses the same link instead of creating a duplicate
- Both contacts must belong to the same team

Each relation appears on both contacts, with the type shown from that contact’s perspective. Each relation can also carry an optional short **note** — for example how the two people met or what a referral was about — which you can add or edit inline. Agents (MCP) can additionally change a relation’s type or clear its note.

### Stages and funnel

Contact stages are an ordered pipeline each team defines for itself — for example outreached, onboarding, onboarded. A stage has a stable `key` that agents and routines use, a display name, and a position that fixes the order.

- **Stages** (`/contacts/stages`): add, rename, reorder and archive stages. The stage list returns the current number of contacts per stage as `count` and the number of contacts without a stage as `unassigned` — that is the pipeline funnel as a snapshot.
- **Stage on a contact**: pick a stage in the contact panel. Every change records the time, the acting agent or user, and an optional reason. The contact list payload includes each contact's `stage`.
- **Pipeline funnel**: the **Contact pipeline** funnel (`source: contact_stages`) in the **Funnels** app is derived live from the active stage order. It converts the stages into ordered conversion, drop-off and median time, and clicking a step lists the contacts on that stage. Stage operations stay here; funnel metrics and custom funnels live in [Funnels](/apps/funnels).

Stages are data, not code: another team can run a completely different pipeline without any change to the app.

### Segments

Reusable audiences for campaigns. **Create and manage segments in [Campaigns](/campaigns)** (list + inline creator while building a campaign). MCP segment tools still require the **Contacts** app installed.

### Suppressions

Contacts can be suppressed per channel (**email**, **WhatsApp**, **SMS**, **push**). A suppression blocks campaign and automation sends for that contact + channel and is the delivery-blocking source of truth for marketing consent, provider events and manual blocks.

- **Reasons:** `hard_bounce`, `complaint`, `unsubscribe`, `consent_revoked`, `manual`, `invalid_address`.
- **Sources:** `provider` (direct bounce/complaint webhook), `campaign` (provider event matched to a campaign message), `manual` (team action), `consent` (unsubscribe flow).
- **API:**
  - `GET /v1/contacts/suppressions` — team list; filters `channel`, `reason`, `search` (name/email/phone), paginated.
  - `POST /v1/contacts/{id}/suppressions` — manually suppress a contact on a channel (`channel` required, optional `reason` default `manual`, optional `note`). Returns the suppression.
  - `DELETE /v1/contacts/{id}/suppressions/{channel}` — lift the suppression; the contact can receive on that channel again.
- **Provider ingestion:** `POST /cortex/contact-suppressions` accepts `{ event, contactId? | externalMessageId?, channel?, providerEventId?, note? }`; bounce/complaint events create or update the suppression idempotently by `providerEventId`.
- **UI:** **Contacts → Suppressions** tab lists suppressions with search, channel/reason filters, pagination, “Suppress contact” dialog (contact selector, channel, reason, note), and **Lift** with confirmation.
- Every suppression change writes a contact activity (`contact_suppressed` / `contact_suppression_lifted`) for the contact timeline. Lifting allows previously skipped recipients to be retried on campaigns; automation skips expose `suppressed` as a skip reason too.

### Audience growth

The **Contacts → Audience** tab shows subscribes, unsubscribes, new contacts, suppressions and net growth over time, plus a breakdown by acquisition source.

- **API:** `GET /v1/contacts/audience-growth?from=&to=&interval=day|week` (defaults to the last 30 days, day buckets).
- **Response:** `{ from, to, interval, totals: { audience, contactsAdded, subscribed, unsubscribed, suppressed, netGrowth }, series: [{ date, contactsAdded, subscribed, unsubscribed, suppressed, net }], sources: [{ source, count }] }`.
- **Definitions:** `contactsAdded` counts new contacts created in range; `subscribed` counts confirmed marketing consents by `confirmed_at`; `unsubscribed` counts unsubscribed consents by `unsubscribed_at`; `suppressed` counts suppressions created in range; `netGrowth = subscribed - unsubscribed`; `sources` groups new contacts by `contacts.source` (`form`, `manual`, `api`, `mcp`, `import`, `site_event`, `agent`, `shop`, `automation`, `unknown`).
- Contact create/find-or-create accepts an optional `source`; new contacts default to `manual`.

### Loyalty

Program settings, scanner, and members live in **[Loyalty](/apps/loyalty)**. On a contact’s **Loyalty** tab you can still enroll, add/redeem points, adjust balances, and view history when Loyalty is installed.

## Never create duplicates

Creating a second contact for the same person is a data-integrity failure.

- Pass **email and/or phone** whenever known
- Prefer find-or-create (warps / MCP flows) over blind create
- If a contact exists, **update** missing fields — do not invent a second row
- Social inbound (Instagram comments, Telegram, …) matches an existing contact by profile URL, username handle, or a **unique** name before creating a new row
- When two rows still exist for one person, **merge** the thin duplicate into the fuller contact

### Merge contacts

Open a contact → **Merge** → pick the contact to keep. Activities, conversations, tags, and social links move onto the keeper; empty fields are filled from the duplicate; the duplicate is deleted.

Agents: `joai-contact-merge` / MCP merge tool — pass the duplicate as `contactId` and the keeper as `intoId`.

## Research before creating from thin context

When an inbound message or a name-only lead is all you have:

1. Research may fill **verified** employer, title, website, and socials — never invent them
2. Put networking groups, events, communities, and interests in **tags** or **notes** — never in **company**
3. Leave fields empty when unsure — a sparse accurate contact beats a wrong one

## For agents (MCP)

Requires the **Contacts** app.

| Tool | Purpose |
| --- | --- |
| `list_contacts` / `create_contact` / `update_contact` / `delete_contact` | CRUD |
| `joai-contact-merge` (warp) | Absorb a duplicate into another contact |
| `set_contact_property` | Custom properties |
| `create_contact_activity` / `list_contact_activities` / `delete_contact_activity` | Activities |
| `list_contact_timeline` | Timeline |
| `create_contact_relation` / `list_contact_relations` / `update_contact_relation` / `delete_contact_relation` | Link contacts, change a relation’s type, add notes, or remove a relation |
| `list_segments` / `create_segment` / `delete_segment` | Segments (no `update_segment` — edit in Campaigns UI) |
| `list_contact_stages` / `upsert_contact_stage` | Read or define the team's stages (key, name, position, current contact count, archived) plus `unassigned`; `list_contacts` rows carry each contact's `stage` |
| `set_contact_stage` | Move a contact onto a stage, with an optional reason |

Warps such as `joai-contact-find-or-create` are preferred for onboarding. Pass `team` when operating outside the agent’s default team.

Sending a message to a contact is UI/HTTP today (no dedicated MCP send-message tool in the contacts catalog).

Live schemas: `tools/list`. See [MCP](/protocols/mcp) and [SKILL.md](https://joai.ai/SKILL.md).

## Tips

- Tag consistently — tags power filters and segments (Automations enroll from props/segments/webhooks, not tags alone)
- Use segments for recurring [campaign](/campaigns) audiences and [automation](/automations) segment triggers
- Attach contacts to [Shop](/apps/shop) orders and [Forms](/apps/forms) submissions
- CLI also supports contacts — see [CLI](/cli)

## Related

- [Native apps](/apps/)
- [Campaigns](/campaigns)
- [Automations](/automations)
- [Forms](/apps/forms)
- [Loyalty](/apps/loyalty)
- [Shop](/apps/shop)
- [Public surfaces](/apps/public-surfaces)
- [Teams](/teams)
