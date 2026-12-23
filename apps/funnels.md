# Funnels

Funnels turn ordered behaviour into a measurable, actionable journey. A funnel is a sequence of steps across **contact stages**, **product events** and **site events**. Contact and product steps record runs, which also power automation triggers; site steps are computed from the site's own event stream.

Funnels is an installable native app. Its MCP tools are available only when the app is installed.

## Definitions

A funnel has:

- a stable `key` (for example `share-to-paywall`)
- a `source`: `custom` for team-defined funnels, `contact_stages` for the funnel derived live from the team's contact stages
- a name and a conversion window in days
- an ordered list of 2–8 steps

A step is one of:

- `contact_stage` — references a contact stage by its stable key
- `event` — references a first-party product event such as `share_completed`; an event step may carry a site hashid to read that site's tracker event instead (`qr_entry`, `stamp`, …)

A funnel with a site step is computed from the site's own event stream, not from recorded runs, and cannot contain contact stages. A site step may filter on a path prefix (`/checkpoint`), which is how a station visit is expressed.

Identified visitors carry the same actor hash in both scopes, so a funnel can cross them. The page identifies with `window.joaiAnalytics.identify(token)`, where the token is issued and signed by the API (`GET /v1/analytics/identity`); the collector verifies the signature and ignores unsigned ids, so a site cannot claim to be someone else.

Anonymous visitors convert inside their own scope and keep one pseudonymous hash for 30 days (`ANALYTICS_IDENTITY_WINDOW_DAYS`), so a journey survives midnight. The salt rotates with the window; no cookie and no device storage is used.

Steps have their own stable keys. Editing the steps creates a new immutable funnel version; existing runs keep the version they started on.

## Metrics

`get_funnel_metrics` returns, per step:

- contacts/actors on the step
- conversion from the previous step and from the start
- drop-off
- median seconds from the previous step

Clicking a step lists the contacts in that step (`GET /v1/funnels/{funnel}/steps/{step}/contacts`): contacts currently on that stage for a `contact_stage` step, or contacts with a run on that step for an event step.

The **Contact pipeline** funnel (`source: contact_stages`, keyed `contact-pipeline`, or suffixed if that key is already used by a custom funnel) is derived live from the team's active contact stages. Its step counts and step contacts read the contacts currently on each stage, while step movement history and daily activity read contact stage changes in the selected window. Conversion from the start is the share of contacts currently in the pipeline; conversion from the previous stage is empty when a live stage has more contacts than the one before it. Adding, renaming, reordering or archiving a stage updates its steps automatically. It cannot be edited or deleted from Funnels; it disappears when fewer than two active stages remain. Stage operations remain in [Contacts](/apps/contacts); the funnel reads them.

## Automations

A funnel step can trigger an automation:

```json
{
  "triggerType": "funnel",
  "triggerConfig": {
    "funnel": "contact-pipeline",
    "step": "contacted",
    "on": "entered"
  }
}
```

`on` is `entered`, `completed` or `dropped`. Email and campaign actions are normal automation actions; there is no separate funnel-campaign trigger.

## MCP

Requires the **Funnels** app.

| Tool | Purpose |
| --- | --- |
| `list_funnels` | List definitions, versions, steps and windows |
| `get_funnel` | Read one definition by key |
| `get_funnel_metrics` | Read conversion, drop-off and median time |
| `list_funnel_runs` | List runs with status, current step and contact |
| `list_funnel_events` | List product event keys available as steps |
| `create_funnel` | Create a versioned definition |
| `update_funnel` | Update name, window or steps |
| `delete_funnel` | Delete a definition; existing runs stay in history |

Example:

```text
get_funnel_metrics({ funnel: "contact-pipeline", from: "2026-11-01", to: "2026-11-30" })
list_funnel_runs({ funnel: "contact-pipeline", perPage: 20 })
list_funnel_events({})
```

## Notes

- Contact-stage steps require a contact.
- Product-event steps can be anonymous; a contact is linked when the event carries one.
- Backward stage moves start a new run.
- Forward stage moves that skip a step count the skipped stages as passed.
- Metrics read the current version, so changing step keys resets the visible history.
- Funnel runs are execution state. Cortex remains the analytics store for raw event exploration.
