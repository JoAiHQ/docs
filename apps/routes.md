# Routes

Routes is the ordered-tour native app. A route is a team-owned sequence of places from [Places](/apps/places).

Install **Routes** under **Team settings → Apps**. Routes depends on Places for its place picker, and its MCP tools require both apps installed.

## What it does

- Builds ordered routes through a team’s places
- Stores the day, duration, travel mode and localized notes for each place on a route
- Keeps route media, tags, translations and publication state
- Attaches reusable [challenges](/apps/challenges) to each route place, shared or per audience
- Exposes public route data and ordered places to apps and agents

The route response contains a `places` array. Each entry includes its route-specific ID, position and metadata, plus the current place profile with its address, coordinates, cover and Google guide. The route-specific ID is distinct from the place ID and remains stable while the place is on the route.

## API

| Method | Endpoint | Purpose |
| --- | --- | --- |
| `GET` | `/v1/routes` | Routes (`team`, `city`, `tag`, `search`, `limit`, `page`); team members with view access also receive hidden and scheduled routes |
| `GET` | `/v1/routes/{slug}` | One route with ordered places; hidden and scheduled routes are returned to team members with view access |
| `POST` | `/v1/routes` | Create a route |
| `PATCH` | `/v1/routes/{route}` | Update route fields, visibility, media or the complete ordered `places` list |
| `DELETE` | `/v1/routes/{route}` | Delete a route and its place assignments |

Route, place and route-entry identifiers are hashids. Write endpoints require team-manage permission and a place from the same team. List and detail requests are permission-aware: with a valid session or agent key, team members with view access receive hidden and scheduled routes; everyone else gets only published routes.

## Challenges on a route place

Challenges are reusable [challenge](/apps/challenges) records. Author them in the Challenges app, publish the version you want to play, then include their IDs in each place entry when updating the route.

`places` is the complete ordered route state. Included places are kept or updated, omitted places are removed, and the array order becomes the route order. Send every place you want to keep, plus `expectedUpdatedAt` from `GET /v1/routes/{slug}`. A stale value is rejected so an old edit cannot remove places.

Each place accepts `challenges` as an ordered array of challenge hashids shared by everyone, or an object containing complete `kids` and `adults` arrays. Each array has 1–20 challenges. Set `challenges` to `null` to clear it. Omitting the `places` key leaves the route places untouched; sending `[]` clears them.

Challenge IDs are included on each route place for route managers through `get_route`. Challenge content and evaluation are excluded from public route responses. Answers, image targets and facts stay on the JoAi server, which evaluates every submission. A consumer that needs its own progress and reward creates a challenge context per route place (for example `route.<routeId>.place.<routePlaceId>`) and completes it after all required challenges pass.

## SDK

```ts
const routes = await client.routes.list({ team: 'hollabrunn-digital', city: 'Hollabrunn' })
const routeResponse = await client.routes.get('kellergassen-route', { team: 'hollabrunn-digital' })
if (!routeResponse.ok || !routeResponse.data) throw new Error('Route unavailable')
const route = routeResponse.data

const places = route.places.map((entry) => ({
  placeId: entry.place!.id,
  day: entry.day,
  durationMinutes: entry.durationMinutes,
  legMode: entry.legMode,
  notes: entry.notes?.en ?? null,
  meta: entry.meta,
  challenges: entry.challenges ?? null,
}))

places.unshift({
  placeId: 'new_place_hashid',
  day: 1,
  durationMinutes: 30,
  legMode: 'walk',
  notes: 'Start at the main square',
  challenges: ['challenge_hashid'],
})

await client.routes.update(route.id, {
  expectedUpdatedAt: route.updatedAt,
  places,
})
```

## MCP

Requires **Routes** and **Places** installed.

| Tool | Purpose |
| --- | --- |
| `list_routes` | List routes; hidden included with team access |
| `get_route` | Load one route with its places (hidden routes included with team access) |
| `create_route` | Create a route |
| `update_route` | Update fields, visibility, media or the complete ordered place list, including challenges |
| `delete_route` | Delete a route |

Live schemas: `tools/list`. See [MCP](/protocols/mcp) and [SKILL.md](https://joai.ai/SKILL.md).

## Related

- [Native apps](/apps/)
- [Places](/apps/places)
- [Appointments](/apps/appointments)
- [Teams](/teams)
