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
- **Request queue** — approve or decline pending requests (food & drink teams may assign a **table** on approve)

### Settings / policy

1. Open **Appointments → Settings**
2. Set timezone, weekly hours, capacity, buffers, min notice, max days ahead, slot interval
3. Optional features: video/conference, service selection, payment at booking, require approval (plan-gated)
4. **Booking agent** — which agent owns booking automations and is recorded on booked meetings; when unset, the team’s first agent is used
5. Notification email for the team; optional **cancellation notice** and **closing line** shown in customer appointment emails
6. Master **online booking** switch (disables the public page without uninstalling)
7. **Appearance** — choose the public booking page theme and preview it before saving

Customer appointment emails use the team logo and branding accent colour. They greet recipients by first name and include the date/time, service, location, the optional cancellation notice and the optional closing line (with a localized default used until customized). Cancelled appointments include a rebook link back to the team’s booking page. Reminder presets include 30 min, 1 h, 2 h, 6 h, 12 h, 24 h and 48 h, with custom reminder offsets. The booking page and MCP tools continue to work with the booking agent; staff endpoints in the app require `staffId` (a team member hashid) for staff availability, booking, and time blocks.

Capacity can be limited **per booking** or **per person**. Booking themes change the public page’s surfaces, typography, spacing, and accent treatment without changing the flow; existing teams stay on the default theme until changed.

`blockedDates` / holidays may exist on the policy payload for agents/API; there is no dedicated holidays UI in the product today.

## Public surfaces & sharing

### Booking page

From **Appointments**, use **Booking page** (opens the storefront book URL). Online booking must be enabled in Settings.

| URL | Purpose |
| --- | --- |
| `https://store.joai.ai/{locale}/{team}/book` | Full booking page (store chrome) |
| `https://store.joai.ai/{locale}/{team}/book/{serviceSlug}` | Pre-select a service |
| `https://store.joai.ai/{locale}/{team}/book/embed` | **Embed** — same flow, no store header/footer/cart |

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

## For agents (MCP)

Requires **Appointments** (service tools also work when **Shop** is installed).

| Tool | Purpose |
| --- | --- |
| `get_appointment_policy` / `update_appointment_policy` | Policy |
| `check_appointment_availability` | Free slots |
| `book_appointment` | Book a confirmed slot |
| `reschedule_appointment` / `cancel_appointment` | Change or cancel |
| `create_appointment_request` / `update_appointment_request` / `list_appointment_requests` | Request queue |
| `list_services` / `create_service` / `update_service` / `delete_service` | Bookable services; create/update accept `priceDisplay` (`exact` / `from`) |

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
