# Appointments

Appointments is the booking native app: availability, capacity, requests, and a public booking page. Install it under **Team settings → Apps**, then open **Appointments** in the sidebar.

## Overview

- Configure **booking policy** (hours, capacity, buffers, notice windows, features)
- Manage **appointment requests** (approve / decline) and upcoming meetings
- Offer a **public book** page for customers
- Share **services** with [Shop](/apps/shop) when both are installed
- Agents check availability and book over **MCP**
- A booking-details field named or labeled like phone/mobile/Telefon is saved onto the CRM contact (matched by email or existing phone; never overwrites a phone already on file)

## In the app

### Home

- **New appointment** — team members can book a slot for one or more CRM contacts, choosing an active team member as staff, service, and an available time; staff bookings skip customer notice/approval rules and are confirmed immediately
- **Calendar & vouchers** — switch between calendar and list views, filter by staff member, drag appointments to reschedule, block time, and open an appointment to preview the service, contacts, and vouchers. Staff can scan or look up gift vouchers and redeem one or more codes against the booked service up to its remaining price
- **Staff calendars** — staff are active accepted team members (users), not agents. Availability, time blocks, and booking capacity are tracked per staff member. The **booking agent** stays the team’s automation and routing identity for appointments: meetings are still recorded on that agent, while `staff` records the team member assigned to the appointment
- **Upcoming meetings** — join video when configured, cancel, open contact, open [meeting summary](/apps/meeting) when linked
- **Request queue** — approve or decline pending requests (teams with booking resources can assign a resource on approve)
- **Resource board & reports** — every team can switch to the **Board** and **Reports** views when resource booking is in use; food & drink teams see the same generic resource board with restaurant-oriented labels

### Settings / policy

1. Open **Appointments → Settings**
2. Pick the **location (place)** first when the team has multiple places; settings, resources, blocks and reports are scoped to that place. Without an explicit selection the team’s primary bookable place is used.
3. Workspace uses pill tabs across Availability, Booking, Resources and Notifications, grouped section cards and a sticky save bar that shows unsaved changes and saved confirmation; set timezone, weekly hours, capacity, buffers, min notice, max days ahead, slot interval
4. **Resources** tab (all teams): enable **resource booking**, configure areas, resources, spatial map coordinates, booking periods, occupancy, turnover buffers, group limits, pacing, availability blocks, deposits and waitlist automation
5. Optional features: video/conference, service selection, payment at booking, require approval (plan-gated)
6. **Booking agent** — which agent owns booking automations and is recorded on booked meetings; when unset, the team’s first agent is used
7. Notification email for the team; optional **cancellation notice** and **closing line** shown in customer appointment emails
8. Master **online booking** switch (disables the public page without uninstalling)
9. **Appearance** — choose the public booking page theme and preview it before saving

Customer appointment emails use the team logo and branding accent colour. They greet recipients by first name and include the date/time, service, location, the optional cancellation notice and the optional closing line (with a localized default used until customized). Cancelled appointments include a rebook link back to the team’s booking page. Reminder presets include 30 min, 1 h, 2 h, 6 h, 12 h, 24 h and 48 h, with custom reminder offsets. The booking page and MCP tools continue to work with the booking agent; staff endpoints in the app require `staffId` (a team member hashid) for staff availability, booking, and time blocks.

Capacity can be limited **per booking** or **per person**. Booking themes change the public page’s surfaces, typography, spacing, and accent treatment without changing the flow; existing teams stay on the default theme until changed.

### Booking resources (all teams)

Resource booking is a generic system available to every team (salons, studios, courts, rooms, equipment, restaurants, clinics). Food & Drink teams keep restaurant-flavoured labels, but the model, API, board and reports are identical. All resource settings are scoped to a **place**; teams without places fall back safely.

- **Resource mode** — real areas and resources (`kind`, label, min/max capacity, active flag, optional linked team member, join groups). Bookings are allocated to fitting resources and impossible groups are refused instead of overbooking a headcount counter.
- **Spatial resource map** — every area stores normalized `x`, `y`, `width`, `height` coordinates (0–1) plus a floor `level` (integer, default `0`); every resource stores normalized coordinates, a `shape` (`rectangle`, `round`, `booth`, `bar`, `custom`) and `rotation` in degrees (`0`–`359`). The Resources tab includes a pointer/touch drag, resize and rotate editor with shape-aware rendering, zoom/pan controls, multi-floor tabs and a **Reset positions** action, and the Board renders the same map with live occupancy, floor tabs, zoom/pan and an explicit **Edit layout** mode that drags/resizes/rotates and saves through the existing `PUT /appointments/resources` endpoint for team managers. Position, shape, rotation and floor edits persist through the layout endpoint.
- **Booking periods & occupancy** — named windows per weekday with start, end, last booking time, slot interval, occupancy duration and max group size. Policy-level defaults use `bookingPeriods`, `occupancyMinutes`, `occupancyMinutesByGroupSize`, `turnoverBufferMinutes`, `maxGroupSize`, `pacingIntervalMinutes` and `pacingMaxGuests`.
- **Multi-resource planner & service requirements** — services can require combinations of resource kinds (e.g. practitioner + room + equipment) via `service_resource_requirements` (`resourceKind` or `resourceId`, `quantity`, `required`, `matchMode`). The planner allocates all required resources atomically, and user-linked resources conflict across every resource assigned to the same team member.
- **Safe allocations** — booking, reschedule, approval, waitlist conversion and status restore run in a row-locked transaction; cancel/no-show/completion release resources for reuse. Overlapping blocks reject new allocations.
- **Availability blocks** — block a resource (`resourceId`) or an entire area (`areaId`) for a date/time range; blocks are place-scoped and skipped by the allocator.
- **Required intake forms** — link Forms (warps with `form=true`) to a service as required intake forms. Each booking exposes completion state per form; form submission through the booking context marks the booking form complete automatically, and a manual completion endpoint is available.
- **Deposits** — configure policy deposit fields (`depositEnabled`, `depositMinGroupSize`, `depositAmount`, `depositHoldMinutes`, `depositForfeitOnNoShow`, `depositRefundWindowHours`) and optional per-service overrides via the service `booking_deposit` meta. A deposit booking is created as `pending_payment`, holds resources until payment, and returns a payment URL/order. Expiry releases the resources. The payment webhook confirms the booking, sends confirmation and links the order/invoice; no-shows can forfeit the deposit; refunds use the existing order refund flow. The Board shows payment/deposit status badges.
- **Public booking page** — group-size chips, next-14-days date strip, booking-period time chips, phone + notes, deposit redirect to payment, and a waitlist form when no resource is free. The page is generated per place with canonical `/book/{placeSlug}` links, JSON-LD (`Restaurant` or `LocalBusiness` plus `ReserveAction`), Open Graph/Twitter metadata, Google/Apple Maps links and social share buttons. See [Discover & external listings](/apps/discover) for the owned discovery directory and the manual Reserve with Google / Apple Business Connect plumbing.
- **Guest self-service & waitlist** — waitlist join responses and confirmation email/SMS include a manage URL. Opening the public page with `?waitlist={entry}&token={token}` lets the guest view status, accept an offer, decline it or cancel the waiting entry. Offers auto-expire when `waitlistAutoOffer` is enabled and expire stale entries every 5 minutes.
- **Board** — today’s bookings with live statuses (`confirmed`, `pending_payment`, `arrived`, `completed`, `no_show`, `cancelled`), realtime updates with one-minute fallback refresh, spatial map, auto/manual resource assignment, walk-in booking, search, editable booking details and the waitlist queue with offer expiry badges. Optional `place` scopes the board to a location.
- **Special hours & Place sync** — date-specific one-off periods or all-day closures in `specialHours` override weekly booking periods. The primary/selected Place `opening_hours` can be mapped to weekly `bookingPeriods` and date-specific `specialHours`; call `POST /v1/teams/{team}/appointments/policy/sync-place?place=...` or enable `syncHoursFromPlace`.
- **Reporting** — the Reports view shows bookings, guests, average group size, no-show and cancellation rates, resource occupancy, booking-period breakdown, source breakdown and daily breakdown for a date range, scoped by `place`.
- **Marketing & reputation reuse** — booking guests can be tagged as contacts and reused with existing [Reviews](/apps/reviews), [Campaigns](/apps/social) and Contacts; there is no separate booking marketing engine.

API endpoints (all accept `place` as slug or ID where relevant; defaults to the primary bookable place):

| Endpoint | Purpose |
| --- | --- |
| `GET/PUT /v1/teams/{team}/appointments/resources` | Areas & resources layout, capacities, kinds, users, join groups, floor `level`, resource `shape`, `rotation` and spatial coordinates |
| `GET/POST/DELETE /v1/teams/{team}/appointments/resource-blocks` | List, create and delete resource/area availability blocks (`POST` uses `areaId` or `resourceId`, `startsAt`, `endsAt`) |
| `GET /v1/teams/{team}/appointments/board?date=YYYY-MM-DD&place=...` | Booking board day view (bookings, resources, areas, waitlist, place) |
| `GET /v1/teams/{team}/appointments/report?from=...&to=...&place=...` | Operational booking report |
| `POST /v1/teams/{team}/appointments/bookings` | Host/walk-in booking (`guestName`, `groupSize`, `scheduledAt`, optional `serviceSlug`, `resourceId`, `place`, `notify`) |
| `PATCH /v1/teams/{team}/appointments/bookings/{meeting}/status` | `confirmed`, `arrived`, `completed`, `no_show` |
| `PATCH /v1/teams/{team}/appointments/bookings/{meeting}/resources` | Assign resources (`resourceIds`) or auto-assign with `[]` |
| `PATCH /v1/teams/{team}/appointments/bookings/{meeting}/details` | Update guest contact, phone, notes and group size (reallocates resources) |
| `PATCH /v1/teams/{team}/appointments/bookings/{meeting}/forms/{form}` | Mark a required intake form complete for a booking |
| `GET/PUT /v1/services/{service}/resource-requirements` | Service resource requirements (multi-resource planner), optional `place` |
| `GET/PUT /v1/services/{service}/forms` | Required intake forms for a service (`forms: [{id, required}]`) |
| `POST /v1/meetings/reschedule/{code}` | Public guest reschedule via the join link code |
| `POST /v1/agents/{agent}/appointments/waitlist` | Public waitlist entry (`groupSize`, optional `place`); returns `manageUrl` |
| `GET /v1/agents/{agent}/appointments/waitlist/{entry}?token=...` | Public waitlist status/offer details (manage or offer token) |
| `POST /v1/agents/{agent}/appointments/waitlist/{entry}/accept` / `.../decline` / `.../cancel` | Guest accepts/declines an offer or cancels a waiting entry |
| `PATCH /v1/teams/{team}/appointments/waitlist/{entry}` / `POST .../convert` | Host waitlist handling |
| `POST /v1/teams/{team}/appointments/policy/sync-place?place=...` | Sync weekly/special hours from the selected/primary Place |

`blockedDates` / holidays may exist on the policy payload for agents/API; special hours are managed in the Resources tab. A pending payment hold is represented by booking status `pending_payment` and `paymentStatus: pending` with `paymentUrl`, `paymentAmount`, `paymentHoldExpiresAt`, `orderId`, `invoiceId` and `invoiceUrl` fields on the booking.

## Public surfaces & sharing

### Booking page

From **Appointments**, use **Booking page** (opens the storefront book URL). Online booking must be enabled in Settings.

| URL | Purpose |
| --- | --- |
| `https://store.joai.ai/{locale}/{team}/book` | Full booking page for the primary place (store chrome) |
| `https://store.joai.ai/{locale}/{team}/book/{placeSlug}` | Canonical booking page for a specific place (resource booking, location metadata, maps and share links) |
| `https://store.joai.ai/{locale}/{team}/book/{serviceSlug}` | Pre-select a service |
| `https://store.joai.ai/{locale}/{team}/book/embed` | **Embed** — same flow, no store header/footer/cart |

Add `?place={placeSlug}` to preselect a place on any book URL. Place pages emit JSON-LD (`Restaurant` for food & drink teams, otherwise `LocalBusiness`) with `ReserveAction`, Open Graph/Twitter metadata, Google and Apple Maps links, and social share actions. Reserve with Google / Apple Maps listings still require the venue’s own Google Business Profile or Apple Maps Connect account; the repo exposes the metadata/links and cannot configure external accounts.

Example:

```
https://store.joai.ai/en/my-shop/book
https://store.joai.ai/en/my-shop/book/haircut
https://store.joai.ai/en/my-shop/book/embed
```

### Theme preview

Append `?theme=classic|soft|editorial` to a book URL to preview another booking theme without changing the team settings. Preview URLs are sent with `noindex`, so they can be shared with clients safely; the default remains the team's saved theme.

### Pinned booking notice
A published **news** update with the prop `pinned=true` becomes a dismissible notice at the top of the booking page (the newest pinned update wins). Use it for payment notes, cancellation rules or seasonal announcements.

```
create_update({
  team: "my-shop",
  type: "news",
  title: "Wichtig",
  body: "Termine können bis 24 Stunden vorher kostenlos storniert werden.",
  status: "published",
  props: { pinned: "true" }
})
```

### Booking categories

The booking page groups services when the team setting `public.booking.categories` contains an ordered JSON array:

```json
[
  { "key": "neu", "label": "Neu bei uns?" },
  { "key": "akne", "label": "Unreine Haut & Akne" },
  { "key": "anti-aging", "label": "Anti-Aging" }
]
```

Tag a service with `booking:<key>` for every category it belongs to (multiple tags are allowed, so a service can appear in more than one group). Services without a matching tag appear under “More services”. Without the setting, the list stays flat.

### Embed on your website

Use the embed URL in an iframe so customers book without leaving your site:
```html
<iframe
  src="https://store.joai.ai/en/YOUR-TEAM/book/embed"
  title="Book an appointment"
  style="width:100%;min-height:720px;border:0;"
  loading="lazy"
  allow="payment *"
></iframe>
```

Notes:

- Replace `en` / `YOUR-TEAM` with your locale and team slug
- The embed path hides store navigation, cart, and footer (`/book/embed`)
- Give the iframe enough height for calendar + form steps
- Keep **online booking** on; if disabled, the public/embed pages stop accepting bookings
- For a fully branded multi-page booking app (not just an iframe), use [Sites](/sites)

### Other ways to share

| Method | Notes |
| --- | --- |
| Direct link | Share `/book` or `/book/{service}` |
| [Smart Links](/apps/smart-links) | Short tracked URL to the book page |
| [Sites](/sites) | Appointment brand site on `sites.joai.ai` |
| Website Widget | Agent **chat** embed ([Website Widget](/integrations/embed)) — not the calendar booking UI |

See [Public surfaces](/apps/public-surfaces).

## Roles and permissions

Appointments uses the existing team role and permission system with category-specific presets. Owners and admins always have full access. Other team members can be assigned a preset that matches the team category — for example **Host**, **Waiter**, **Reception**, **Practitioner**, **Instructor**, **Technician**, **Finance** or **Viewer**.

| Permission | Grants |
| --- | --- |
| `appointments-view` | View board, calendar, lists, resources and settings read endpoints |
| `appointments-manage` | Create/edit/cancel bookings, assign resources, complete forms, handle requests |
| `appointments-checkin` | Arrival, completion, no-show, restore status changes |
| `appointments-waitlist` | Update waitlist entries and convert them to bookings |
| `appointments-reports` | Booking report view |
| `appointments-settings` | Resources/layout, policies, blocks, time blocks and service requirements |

The host board shows actions based on the active role's permissions; API endpoints enforce the same capabilities. Roles are team-wide in this version — location/resource scoping is not part of the role presets.

## Guest preferences and win-back automation

Guest preferences reuse the **Contacts** custom properties (`props`), not a separate table. Reserved keys:

- `allergies`
- `dietary`
- `accessibility`
- `seating`
- `preferred_language`

The contact editor exposes these as guest preference fields while keeping arbitrary custom properties. Preference changes are recorded as contact update activities with `propChanges`, and the host board and edit-booking dialog display them as badges so front-of-house staff see allergies and seating requests immediately. Appointment hosts can also edit them in the contact profile.

Win-back journeys reuse **Automations** with booking triggers:

- `booking_completed`
- `booking_cancelled`
- `booking_no_show`
- `booking_waitlist_promoted`

Add a **Wait** step and a `joai-contact-message-send` action for recipes such as “We miss you”, rebook after cancellation, no-show follow-up, or waitlist follow-up. Booking triggers enroll the guest contact once per booking or waitlist occurrence, and respect existing marketing opt-out, consent, suppressions and agent approval/channel configuration.

## For agents (MCP)

Requires **Appointments** (service tools also work when **Shop** is installed).

| Tool | Purpose |
| --- | --- |
| `get_appointment_policy` / `update_appointment_policy` | Policy scoped by `team` and optional `place`, including availability, `active`, `serviceSelectionEnabled`, `paymentEnabled`, `bookingCapacity`/`bookingCapacityUnit`, `requireApproval`, notifications/reminders, `resourceMode`, `bookingPeriods`, occupancy, turnover buffer, group limits, pacing, special hours, waitlist automation, deposit fields and Places hours sync |
| `check_appointment_availability` | Free slots; pass `groupSize` and optional `place` for resource fit |
| `book_appointment` | Book a confirmed slot; pass `groupSize`, optional `place` and `configuration` (phone, notes) for resource bookings |
| `reschedule_appointment` / `cancel_appointment` | Change or cancel |
| `create_appointment_request` / `update_appointment_request` / `list_appointment_requests` | Request queue |
| `get_booking_board` | Board day: bookings, resources, areas, waitlist and place (optional `date`, `place`) |
| `create_booking` | Host/phone/walk-in booking (`groupSize`, `scheduledAt`, optional `serviceSlug`, `resourceId`, `place`, `team`, `notify`) |
| `update_booking_details` | Update guest contact, phone, notes and group size (reallocates resources) |
| `update_booking_status` | `confirmed`, `arrived`, `completed`, `no_show` |
| `assign_booking_resources` | Assign resources (`resourceIds`) or auto-assign the best fit |
| `join_waitlist` / `update_waitlist_entry` / `convert_waitlist_entry` | Waitlist capture (group size, place, manage URL), host conversion and automatic offer handoff |
| `get_booking_layout` / `update_booking_layout` | Areas, resources, kinds, shapes, rotation, floor levels, capacities, join groups, linked users and spatial coordinates |
| `list_resource_blocks` / `create_resource_block` / `delete_resource_block` | Block or unblock a resource or area for a date/time range |
| `get_booking_report` | Operational report: bookings, guests, no-shows, cancellations, occupancy, booking periods, sources and days |
| `list_services` / `create_service` / `update_service` / `delete_service` | Bookable services; create/update accept `priceDisplay` (`exact` / `from`) and `deposit` (pass `null` on update to clear it) |
| `get_service_resource_requirements` / `update_service_resource_requirements` | Place-scoped resource requirements for a service (replaces the list; `[]` clears it) |
| `get_service_forms` / `update_service_forms` | Link/unlink required intake forms for a service (`forms: [{id, required}]`) |

Resource agent flow:

1. `get_booking_layout` (with `place`) to resolve resource IDs, kinds and areas when needed
2. `check_appointment_availability` with `groupSize` and `place`
3. Confirm the exact slot with the guest
4. `book_appointment` with exact `scheduledAt`, `groupSize`, `place` and optional `configuration` (`{"phone":"...","notes":"..."}`)
5. For a deposit booking, return the `paymentUrl` to the guest
6. If no resource fits, `join_waitlist`; when a resource frees, the guest receives an automated offer and manage link. On the day use `get_booking_board`, `update_booking_status`, `assign_booking_resources` and `convert_waitlist_entry`

Typical agent flow:

1. Resolve attendees via CRM (`joai-contact-find-or-create` / list) and pass `contactIds` — prefer that over free-text `attendeeName`
2. Check availability with a **tight** window when a time is already agreed (`windowStart` = that time, `windowEnd` = start + duration). Only use a broad day/range when the user is still flexible
3. Confirm a slot with the user
4. Book with the same `contactIds`
5. If booking cannot complete, create an appointment request

Live schemas: `tools/list`. See [MCP](/protocols/mcp) and [SKILL.md](https://joai.ai/SKILL.md).

## Tips

- Set policy before sharing or embedding the book URL
- Use services with clear durations when you also bill via [Shop](/apps/shop)
- Keep notification email on for team awareness
- Prefer `/book/embed` for iframes; use [Sites](/sites) when you need a full branded web app
- When chatting about a specific time (“Wed 7.10 at 11”), do not expand the availability window to midnight→next day
- Book with the exact `startAt` from availability (includes a numeric offset). Do not invent a trailing `Z` for a local wall-clock time
- Add a string field named or labeled like phone/mobile/Telefon to a service’s booking details when you want the customer’s number on the contact after they book

## Related

- [Native apps](/apps/)
- [Public surfaces](/apps/public-surfaces)
- [Shop](/apps/shop)
- [Sites](/sites)
- [Contacts](/apps/contacts)
- [Meetings](/apps/meeting)
