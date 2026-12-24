# Places

Places is the map-and-location native app. A team can keep **many places** — sights, businesses, playgrounds, viewpoints, venues — each with its own address, coordinates, opening hours, tags, and media.

Install **Places** under **Team settings → Apps**, then open **Places** in the sidebar. Agents only receive the Places MCP tools while the app is installed on the team.

## What it does

- Keeps a team-owned catalogue of places with stable slugs
- Stores public opening hours, address, coordinates, timezone, category, and tags
- Keeps ratings/reviews as guide entries: Google is a guide on its place, Falstaff is an editable team-level guide that can be set through place create/update
- Keeps provider opening hours, address and maps URL on the place
- Holds cover, gallery, audio-guide, and 3D-model media per place
- Publishes places to the public catalogue, hides them, or schedules them with `publishedAt`
- Feeds maps, city portals, and agents from one API instead of per-app constants

Places are **team-scoped**. A team can have as many places as it needs, and [Appointments](/apps/appointments) policies, areas, resources, blocks, waitlist entries and meetings are **place-scoped**. Each team has a primary bookable Place (`primary` + `active` + `bookable`) used as the default when no `place` slug/ID is passed; public booking pages use `/book/{placeSlug}` with canonical metadata. Opening hours belong to the place; bookable availability belongs to [Appointments](/apps/appointments).

A place is the **subject or location**, not the organisation. Phone and website are place-specific (a venue’s own contact details), so they are independent from the team’s contact details. Team-level fields such as logo, socials, billing, and plan stay on the team. Do not add an email field to places; contact email remains a team/contact concern.

## In the app

1. Open **Places**
2. Add a place with name, slug, address, city, coordinates, and tags
3. Upload a **cover** and **gallery** photos
4. Publish or hide it from the public catalogue

| Field | Notes |
| --- | --- |
| **Slug** | Stable within the team; used by the public detail endpoint |
| **Name / tagline / description** | Tagline and description are stored in the team locale |
| **Coordinates** | Latitude, longitude, optional altitude |
| **Address** | Street, postal code, city, country, timezone |
| **Tags** | Free-form labels such as `poi`, `viewpoint`, `playground` |
| **Contact** | Optional place-specific website and phone; not copied from the team |
| **Opening hours** | JSON: provider `periods` or weekday ranges |
| **Media** | `cover` (one), `gallery`, `audio`, `models` |
| **Visibility** | `public` plus optional `publishedAt` |
| **Booking** | `active` (branch operating), `bookable` (opts the place into resource booking), `primary` (default location), `canonicalBookingUrl` (public `/book/{placeSlug}` link), `mapsUrl` / `googleMapsUrl` / `appleMapsUrl` for location links, `currency` in place meta |
| **External listings** | Optional place meta keys `googlePlaceId`, `googleBusinessProfileUrl`, `applePlaceId`, `appleBusinessConnectUrl` exposed on place responses for Reserve with Google / Apple Business Connect setup (accounts and partner approvals remain external) |

## Opening hours vs. appointment availability

These are deliberately separate:

- **Place opening hours** say when the venue is open to visitors. They are display data and may come from Google.
- **Appointment policy availability** says when staff accepts bookings. It stays narrower: notice periods, buffers, slot intervals, blocked dates, holidays, capacity, and per-agent rules.

Opening hours are display data and are not copied into the appointment policy. Bookable availability is configured separately under [Appointments](/apps/appointments).

## API

| Method | Endpoint | Purpose |
| --- | --- | --- |
| `GET` | `/v1/places` | Places (`team`, `city`, `tag`, `search`, `limit`, `page`); team members with view access also receive hidden and scheduled places |
| `GET` | `/v1/discover/places` | Public discovery directory: published, active, bookable places of public teams (`city`, `category`, `cuisine`, `tag`, `search`, `limit`, `page`); no private contact or team data |
| `GET` | `/v1/places/{slug}` | One place; add `team` when slugs collide. Hidden and scheduled places are returned to team members with view access |
| `GET` | `/v1/places/providers` | Searchable import providers and labels (team-manage) |
| `GET` | `/v1/places/search?team={team}&provider={provider}&query={query}` | Search an external provider for a place to import (team-manage) |
| `POST` | `/v1/places/import` | Import a provider place by `provider` + `sourceId` (team-manage) |
| `PUT` | `/v1/teams/{team}/place-guides/{provider}` | Set or clear an editorial guide rating (team-manage, no UI) |
| `POST` | `/v1/places` | Create a place, optionally with an editable editorial `guide` (team-manage) |
| `PATCH` | `/v1/places/{id}` | Update fields, visibility, media, or editable `guide` (team-manage) |
| `DELETE` | `/v1/places/{id}` | Delete a place and its media attachments (team-manage) |

Providers are abstracted: the Places domain does not branch on `google`. Add a provider by implementing the provider contract and registering it; search, import and refresh then work for it.

Media is passed on create and update, not through a separate endpoint:

```json
{
  "cover": ["media_hashid"],
  "gallery": ["media_hashid_1", "media_hashid_2"],
  "audio": [],
  "models": []
}
```

An empty array on update clears that collection. Media must belong to the same team.

`POST /v1/places` and `PATCH /v1/places/{id}` accept an optional `guide` object for editable editorial guides (provider `falstaff`): rating, optional maxRating, guide label, optional name, URL and breakdown map. `PATCH` with `guide: null` clears it. Provider-managed Google guides cannot be written; only the given editable provider is changed, and the team's Google rating stays untouched.

Place responses expose `primary`, `active`, `bookable`, `canonicalBookingUrl`, `rating`, `reviewCount`, `reviews`, `reviewsSyncedAt`, `mapsUrl` / `googleMapsUrl` / `appleMapsUrl`, `cover`, `gallery`, `audio`, and `models`, plus the team summary. List and detail requests are permission-aware: team members with view access receive hidden and future-dated places; everyone else only sees published ones.

Team responses expose `place` (the team's primary place among its many places, including its Google guide, rating/reviews and opening hours) and `guides` (team-level editorial guides). This is what business profiles and physical meeting pages read. Set or clear it with `PATCH /v1/teams/{team}` and `place: '<place id>'` or `place: null`; the place must belong to the team.

## SDK

```ts
const places = await client.places.list({ team: 'hollabrunn-digital', city: 'Hollabrunn' })
const discovered = await client.places.discover({ city: 'Hollabrunn', category: 'food-drink', cuisine: 'italian', search: 'Cafe' })
const place = await client.places.get('koliskowarte', { team: 'hollabrunn-digital' })

await client.places.create({
  team: 'hollabrunn-digital',
  slug: 'koliskowarte',
  name: 'Koliskowarte',
  lat: 48.551522,
  lng: 16.108019,
  address: 'Kirchenwald, 2020 Hollabrunn',
  city: 'Hollabrunn',
  tags: ['poi', 'viewpoint'],
  cover: ['media_hashid'],
})

await client.places.update(place.id, { public: false, gallery: [] })

const providers = await client.places.providers()
const results = await client.places.search({ team: 'hollabrunn-digital', provider: 'google', query: 'Hauptplatz' })
await client.places.import({ team: 'hollabrunn-digital', provider: 'google', sourceId: results.data[0].sourceId })
```

List and detail requests use the same `list()` and `get()`; team members with view access receive hidden and scheduled places.

## Discovery & external listings

Public discovery only returns places that are **opted in** through existing visibility flags: the place must be `public`, published (`publishedAt` empty or past), `active` and `bookable`, and belong to a team with `public = true`. Toggle any of those flags to opt a place out. The response returns only public venue/card data (team slug/locale/city/category/cuisine/tags, place name/slug/address/coordinates/maps URL/rating/reviews/cover, canonical booking URL) — never place phone/website or private team data.

Place responses expose external listing references in `meta`: `googlePlaceId`, `googleBusinessProfileUrl`, `applePlaceId`, `appleBusinessConnectUrl`. The public booking page JSON-LD includes those as `sameAs` alongside `ReserveAction` using the canonical place booking URL. These fields prepare listings; Google Reserve partner approval and Apple Business Connect setup still happen in the venue's external accounts. See [Discover & external listings](/apps/discover).

## For agents (MCP)

Requires **Places** installed.

| Tool | Purpose |
| --- | --- |
| `list_place_providers` | List import providers |
| `search_place_providers` | Search a provider for a place to import |
| `import_place` | Import a provider place by key and source id |
| `list_places` | List team places; hidden included with team access |
| `get_place` | Load one place by slug |
| `create_place` | Create a place with coordinates, tags, visibility, booking/location flags, media IDs and optional editable `guide` |
| `update_place` | Update fields, publish/hide, change `active`/`bookable`/`currency`, replace media, or set/clear the editable `guide` |
| `delete_place` | Delete a place |

Media hashids are uploaded first (`media_upload`) and then passed to `create_place` / `update_place`. Both tools accept `active`, `bookable`, `currency` (ISO 4217) and an optional `guide` object (`provider: falstaff`, rating, guide label, optional maxRating/name/url/breakdown); `update_place` with `guide: null` clears it. Live schemas: `tools/list`. See [MCP](/protocols/mcp) and [SKILL.md](https://joai.ai/SKILL.md).

## Related

- [Native apps](/apps/)
- [Appointments](/apps/appointments)
- [Teams](/teams)
- [Public surfaces](/apps/public-surfaces)
- [MCP](/protocols/mcp)
