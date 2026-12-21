# Discover & external listings

JoAi owns the consumer discovery directory on the storefront and exposes the public booking signals needed for external listings. External partner accounts are not created automatically — this page explains what works today and what still requires outside approval.

## Owned discovery directory

The storefront publishes a public, SEO-indexed directory at:

```
https://store.joai.ai/{locale}/discover
```

It lists bookable restaurants, studios and venues with public online booking. Visitors can filter by search text (name/address/city), city, cuisine and category, and each card links to the venue's public booking page (`/{locale}/{team}/book/{placeSlug}`). Pages emit localized metadata, `ItemList` / `Restaurant` / `LocalBusiness` JSON-LD with `ReserveAction`, and are included in the storefront sitemap (`/sitemap.xml`).

### API

`GET /v1/discover/places` — public, no authentication required.

| Query | Purpose |
| --- | --- |
| `city` | Case-insensitive city filter |
| `category` | Team category slug (e.g. `food-drink`) or place category |
| `cuisine` | Matches cuisine metadata/tags on the place or team |
| `tag` | Matches place or team tags |
| `search` | Matches place name/slug/address/city and team name/slug |
| `limit`, `page` | Pagination (`limit` default 24, max 100) |

Response entries include: `placeSlug`, localized `name`, `address`, `postalCode`, `city`, `country`, `lat`, `lng`, `mapsUrl`, `googleMapsUrl`, `appleMapsUrl`, `rating`, `reviewCount`, `reviews`, `reviewsSyncedAt`, `cover`, `teamSlug`, `teamName`, `locale`, `category`, `placeCategory`, `cuisine`, `tags`, `canonicalBookingUrl` and `bookingPath`. Private contact fields (phone, website, billing/team secrets) are never included.

### Visibility / opt-in rule

A place appears in discovery only when **all** of these hold:

- the place is `public` and published (`publishedAt` is empty or in the past)
- the place is `active` and `bookable`
- the owning team is `public = true`

Disable any flag to remove the venue from discovery. Cuisine values come from place `meta.cuisine` / `meta.cuisines` (string or array) and team public setting `public.cuisine` / `public.cuisines`; tags combine place and team tags.

### SDK

```ts
const directory = await client.places.discover({
  city: 'Hollabrunn',
  category: 'food-drink',
  cuisine: 'italian',
  search: 'Cafe',
  page: 1,
  limit: 24,
})
```

## Reserve with Google / Apple Maps plumbing

What the repository supports today:

- Place API responses include `canonicalBookingUrl`, `googleMapsUrl`, `appleMapsUrl`, `mapsUrl`, and whitelisted `meta` keys: `googlePlaceId`, `googleBusinessProfileUrl`, `applePlaceId`, `appleBusinessConnectUrl`.
- The public booking page (`/book/{placeSlug}`) emits `Restaurant` (food & drink) or `LocalBusiness` JSON-LD with a `ReserveAction` pointing at the canonical booking URL (`urlTemplate` appends `date={date}`), `hasMap`, address/geo and `sameAs` external listing URLs.
- The public booking flow handles real availability, bookings, waitlist, deposits and waitlist self-service at the canonical booking URL.

What is **not** included and cannot be automated from code:

- JoAi is not a Google Reserve booking partner and does not ship a Google Reserve booking server adapter with credentials.
- Apple Maps / Apple Business Connect booking actions require the venue's Apple Business Connect account and Apple partner approval.

### Place meta setup

Store the external account references on the Place via `PATCH /v1/places/{id}` (or `update_place` via MCP):

```json
{
  "meta": {
    "googlePlaceId": "ChIJ...",
    "googleBusinessProfileUrl": "https://g.page/your-venue",
    "applePlaceId": "apple-place-id",
    "appleBusinessConnectUrl": "https://businessconnect.apple.com/..."
  }
}
```

The booking page JSON-LD will include these URLs in `sameAs`.

### Google (Reserve with Google) — manual steps

1. Claim or create the venue's **Google Business Profile** at a verified business location; complete verification and set the correct address, phone and opening hours.
2. Add `googlePlaceId` (Place ID) and `googleBusinessProfileUrl` to the Place meta above.
3. For a **Book** action link on the profile, add the venue's canonical booking URL (`https://store.joai.ai/{locale}/{team}/book/{placeSlug}`) as the appointment/booking link. This is the no-partner deep-link setup.
4. Full **Reserve with Google** (native date/time booking inside Google Search/Maps) requires Google's Reserve partner approval and a Google-approved booking partner integration (availability + booking endpoints that satisfy Google's booking server contract). JoAi does not provide that partner credential; register as/with a Google Reserve partner, get approved, and build/maintain the adapter against this team's public booking/availability APIs. Do not enable commission/booking endpoints without that approval.

### Apple (Apple Business Connect / Apple Maps) — manual steps

1. Create/claim the venue in **Apple Business Connect** (formerly Apple Maps Connect) and verify the location and brand.
2. Add `applePlaceId` and `appleBusinessConnectUrl` to the Place meta above.
3. Set the venue's website/booking action to the canonical booking URL where Business Connect allows a custom action link.
4. Native **Apple Maps booking/showtime actions** require Apple Business Connect partner approval and Apple's integration onboarding. There is no self-serve public API to publish arbitrary third-party booking endpoints; apply through Apple's partner program and implement the approved adapter outside this repo once approved.

### Why no fake integration is shipped

Faking Google Reserve or Apple Maps booking APIs would misrepresent availability and violate the partners' terms. The repo therefore ships the durable discovery directory, canonical booking URLs, structured data and place meta fields, while external listings stay explicit, credentialed work in the venue's own accounts.
