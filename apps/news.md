# News

News publishes customer-facing **updates** (deals, events, news posts, articles, and jobs). Install **News** under **Team settings → Apps**, then open **News** in the sidebar (product route label: **Updates**). Solo pricing highlights shop updates and deals.

Installing News unlocks the Updates UI. MCP update tools are gated by **Board** (usually already installed) — News alone does not add a separate MCP gate.

## Overview

- Create updates with title, body, images, optional link, and schedule window
- Types: **deal**, **event**, **news**, **article**, **job**
- Statuses: **draft**, **published**, **archived**
- Published updates can surface on the **storefront** (including store **events** listings) and brand [Sites](/sites) where configured

## In the app

1. Install **News**
2. Open **News** / **Updates**
3. Create an update — pick type and status
4. Add media, link URL, and start/end times when relevant (events / deals)
5. Publish when ready; archive when finished
6. Review the overview list (status badges)

### Types

| Type | Typical use |
| --- | --- |
| **deal** | Promotions and offers |
| **event** | Time-bound happenings (use starts / ends) |
| **news** | General announcements |
| **article** | Longer marketing or blog posts |
| **job** | Open positions and hiring posts |

### Statuses

### Job metadata

Jobs use the normal update fields plus optional string props:

| Prop | Use |
| --- | --- |
| `jobLocation` | Place, e.g. `Hollabrunn` |
| `jobWorkplaceType` | `onsite`, `hybrid`, or `remote` |
| `jobEmploymentType` | `full-time`, `part-time`, `contract`, `internship`, `temporary`, `volunteer`, `other`; comma-separate multiple |
| `jobSalaryMin`, `jobSalaryMax` | Gross salary amount |
| `jobSalaryUnit` | `hour`, `day`, `week`, `month`, `year` |
| `jobSalaryCurrency` | ISO currency, default `EUR` |
| `jobStartDate` | ISO date when the role starts |
| `jobApplyEmail` | Optional application email |

Use `linkUrl` for the canonical job/apply page, `startsAt` for the posting date, and `endsAt` for the application deadline.

### Statuses

| Status | Meaning |
| --- | --- |
| **draft** | Not public |
| **published** | Live on configured public surfaces |
| **archived** | Hidden from active feeds |

### Visibility

| Visibility | Meaning |
| --- | --- |
| **public** | Appears in public feeds and on the team page |
| **unlisted** | Appears on the team page and via direct link, but not in public feeds |
| **private** | Team members only; never public |

## Preview links

Updates have a shareable preview link, including drafts. Open **News → Updates** and use **Copy preview link** on the update you want reviewed. Private updates do not get a preview link.

- The link opens the update in the JoAi documents app: `https://documents.joai.ai/<locale>/updates/<token>`
- Drafts show a **Draft – not published yet** banner. Publishing removes the banner and keeps the same link.
- Preview pages are always `noindex, nofollow` — they are share links, not search results.
- Anyone with the link can read it. Only share unpublished content with the intended reviewers.
- Team-scoped update responses include `previewToken` for signed-in team members (private updates excluded). Agents can read the same page with `client.updates.getShared(token)`.

## Public surfaces

Published updates appear on `store.joai.ai` team pages (catalog / events areas) and other brand surfaces when those apps are installed. See [Public surfaces](/apps/public-surfaces) and [Shop](/apps/shop).

## For agents (MCP)

Update tools are gated by the **Board** app in MCP:

`list_updates`, `create_update`, `update_update`, `delete_update`, `get_update_stats`

`list_updates` mirrors `@joai/sdk` `client.updates.list`:

- `tags` (e.g. `example-city`) — city-wide public feed across teams; `team` not required
- `team` — scope to one team slug
- Optional: `type` (`deal` | `event` | `news` | `article` | `job`), `status`, `active` (default true), `with` (e.g. `["team"]`)

Install Board (usually already present) and call these tools, or manage updates in the News UI.

Live schemas: `tools/list`. See [MCP](/protocols/mcp).

## Related

- [Native apps](/apps/)
- [Board](/apps/board)
- [Shop](/apps/shop)
- [Sites](/sites)
- [Campaigns](/campaigns)
- [Public surfaces](/apps/public-surfaces)
