# Staff

The Staff app is JoAi's workforce module for shifts, time clock entries, absences and leave balances. It is the backend for the **JoAi Staff** companion app and the Team → Staff admin screens in the PWA.

## What it does

- Schedule work shifts per team member (not appointment availability — that stays in [Appointments](/apps/appointments)), with overlap and approved-absence conflict checks.
- Recurring/bulk shift scheduling, reusable shift templates, open-shift claiming and staff-requested shift swaps with manager approval.
- Staff clock in/out and start/end breaks from JoAi Staff; entries are idempotent on a client UUID, so offline replays cannot duplicate punches, and every punch is tied to a branch place (explicit selection or the covering shift's place).
- Timesheets summarize worked minutes, break minutes, scheduled minutes, variance, overtime, rounding rules and absence/holiday counts, with daily/weekly/monthly rollups and CSV exports for timesheets, absences and holidays.
- Staff request vacation, sick leave and other absence types with overlap validation; absence types can require a document, and requests support private attachments (upload or download). Managers approve or reject with comments in the PWA.
- Approved absences count against per-absence-type leave balances and block that staff member's appointment availability. Team settings configure carryover expiry (`MM-DD`), rounding and weekly overtime thresholds.
- Pending time corrections can be withdrawn before a manager decides them.
- Per-team settings: annual vacation days default, workdays, holidays, timezone, rounding, overtime threshold and carryover expiry; per-member and per-absence-type entitlement/carryover overrides.

## In the app

- Install **Staff** under **Team settings → Apps** (`NativeApps.Staff = 'staff'`).
- Open **Staff** in the sidebar:
  - Overview — worked time, scheduled shifts, pending absences/corrections.
  - Global date range, member and place filters drive shifts, timesheets, entries, absences, corrections and CSV exports.
  - Shifts — create/edit/cancel/delete work shifts per member, place and open-shift assignment, recurring patterns, templates, and shift swap approvals with comments.
  - Timesheets — scheduled/worked variance, overtime, weekly/monthly rollups, corrections with detail dialogs and comments, time entries with edit dialogs and CSV exports (timesheets, absences, holidays).
  - Absences — approve/reject/cancel requests with manager comments, detail dialogs, document downloads and view/edit per-type leave balances.
  - Settings — leave defaults, rounding, overtime threshold, carryover expiry, timezone, workdays, holidays, absence types (including required documents, sort order and edit dialog) and shift templates.

## Native app

**JoAi Staff** (`ai.joai.staff`, scheme `joaistaff`) is the frontline self-service app:

- Today: clock in/out (tagged with the selected place), break, live timer, next shift, pending requests with absence/correction cancellation; offline outbox sync does not let one failed entry block later entries.
- Schedule: own work shifts, team absences with manager comments, request absence, real per-type leave balances.
- Me: this week's hours, time correction requests with date/time picker, past-day entry selection, entry time overrides and withdrawal, per-type balances, logout (stored sessions unlock with biometrics on launch).
- Native shell: hosted JoAi login handoff, biometric unlock for stored sessions, push notification registration, and all six app locales (en/de/es/fr/it/ro).
- Top team/place badge: shows the active team logo and, next to it, the selected place name (from `GET /v1/teams` and `GET /v1/places?team={slug}`, falling back to the team name when no place exists). A dropdown chevron appears only when the member has more than one team or the active team has more than one place; the picker lists teams and places. Switching persists the selection, reloads shifts and keeps queued offline punches tagged with their team. When there is only one team and one place the badge is static without a chevron.
- No appointment list or guest check-in — that is the Appointments native app.

Push devices use the shared install registry: `POST /v1/installs` upserts a native device with `pushProvider` `apns`/`fcm`, `pushProviderRef` as the native token, `platform`, `appBundleId` `ai.joai.staff` (or `ai.joai.challenges`), `pushStatus`, `locale` and `version`; signing out calls `POST /v1/installs/opt-out` with `pushStatus: opted_out`.

## API

All routes are under `/v1` and require the `auth.api` bearer token. Team-scoped calls pass `X-Team: {slug}`.

### Self-service (`staff/me/*`)

| Method | Path | Description |
| --- | --- | --- |
| `GET` | `/v1/staff/me/profile` | Current staff member, team and role |
| `GET` | `/v1/staff/me/today` | Current shift, clock state, next shift, pending requests, leave balance and worked minutes |
| `GET` | `/v1/staff/me/shifts` | Own shifts (`from`, `to`) |
| `GET` | `/v1/staff/me/timesheet` | Own entries, payroll summary and rollups (`from`, `to`, optional `placeId`) |
| `POST` | `/v1/staff/me/time-entries` | Clock in/out, break start/end (`type`, `clientUuid`, optional `occurredAt`, `placeId`, `note`); falls back to the covering shift's place |
| `POST` | `/v1/staff/me/time-corrections` | Request a correction for an entry (optional `placeId`) |
| `DELETE` | `/v1/staff/me/time-corrections/{correction}` | Withdraw a pending correction |
| `GET`/`POST` | `/v1/staff/me/absences` | List or request absence (`absenceTypeSlug`/`absenceTypeId`, dates, half-days, note, `documentUrl` or multipart `document`); rejects overlapping requests and enforces `requiresDocument` |
| `POST` | `/v1/staff/me/absences/{absence}/document` | Upload/attach a private absence document |
| `GET` | `/v1/staff/me/absences/{absence}/document` | Download the absence document (owner or manager) |
| `DELETE` | `/v1/staff/me/absences/{absence}` | Cancel a pending absence |
| `GET` | `/v1/staff/me/leave-balances` | Own balances per absence type (`year`) |
| `GET` | `/v1/staff/me/absence-types` | Active absence types (defaults created lazily) |
| `GET` | `/v1/staff/me/open-shifts` | Open shifts that can be claimed (`from`, `to`) |
| `POST` | `/v1/staff/me/open-shifts/{shift}/claim` | Claim an open shift (conflict/absence checked) |
| `GET`/`POST` | `/v1/staff/me/shift-swaps` | List or request a shift swap |
| `DELETE` | `/v1/staff/me/shift-swaps/{swap}` | Cancel a pending swap request |

### Manager (`teams/{team}/staff/*`, TeamManage)

| Method | Path | Description |
| --- | --- | --- |
| `GET`/`POST` | `/v1/teams/{team}/staff/shifts` | List/create work shifts (supports `open` shifts and `placeId`); conflicts with overlapping shifts/approved absences are rejected |
| `POST` | `/v1/teams/{team}/staff/shifts/bulk` | Create recurring shifts (`weekdays`, `until`/`count`), returns created and skipped conflicts |
| `PATCH`/`DELETE` | `/v1/teams/{team}/staff/shifts/{shift}` | Update/delete a shift |
| `POST` | `/v1/teams/{team}/staff/shifts/{shift}/cancel` | Cancel a shift |
| `GET`/`POST` | `/v1/teams/{team}/staff/shift-templates` | List/create reusable shift templates |
| `PATCH`/`DELETE` | `/v1/teams/{team}/staff/shift-templates/{template}` | Update/delete a template |
| `POST` | `/v1/teams/{team}/staff/shift-templates/{template}/apply` | Apply a template to members over a date range |
| `GET` | `/v1/teams/{team}/staff/shift-swaps` | List swap requests (`status`) |
| `POST` | `/v1/teams/{team}/staff/shift-swaps/{swap}/approve` | Approve swap (reassigns shifts, optional comment) |
| `POST` | `/v1/teams/{team}/staff/shift-swaps/{swap}/reject` | Reject swap (optional comment) |
| `GET` | `/v1/teams/{team}/staff/time-entries` | List time entries (`from`, `to`, `userId`, `placeId`) |
| `PATCH`/`DELETE` | `/v1/teams/{team}/staff/time-entries/{entry}` | Correct/delete an entry (including `placeId`) |
| `GET` | `/v1/teams/{team}/staff/timesheets` | Per-member payroll summaries (`scheduledMinutes`, `varianceMinutes`, `overtimeMinutes`, `absenceDays`, `holidayDays`, daily/weekly/monthly `rollups`) and entries |
| `GET` | `/v1/teams/{team}/staff/timesheets/export` | CSV export (GET or POST): `kind=timesheets|absences|holidays`, `placeId` |
| `GET`/`POST`/`PATCH`/`DELETE` | `/v1/teams/{team}/staff/absence-types` | Manage absence types (`requiresDocument`) |
| `GET` | `/v1/teams/{team}/staff/absences` | List absences (`status`, `from`, `to`, `userId`) |
| `POST` | `/v1/teams/{team}/staff/absences/{absence}/approve` | Approve pending absence with optional `comment` |
| `POST` | `/v1/teams/{team}/staff/absences/{absence}/reject` | Reject pending absence with optional `comment` |
| `DELETE` | `/v1/teams/{team}/staff/absences/{absence}` | Cancel a pending absence |
| `GET` | `/v1/teams/{team}/staff/time-corrections` | List correction requests |
| `POST` | `/v1/teams/{team}/staff/time-corrections/{correction}/approve` | Approve correction (applies type/time/place change) with optional `comment` |
| `POST` | `/v1/teams/{team}/staff/time-corrections/{correction}/reject` | Reject correction with optional `comment` |
| `GET`/`PATCH` | `/v1/teams/{team}/staff/settings` | Team staff settings (`roundingMinutes`, `weeklyOvertimeThresholdMinutes`, `carryoverExpiry`, workdays, holidays, timezone) |
| `GET` | `/v1/teams/{team}/staff/leave-balances` | Per-member balances including `types` per absence type (`year`, `absenceTypeId`/`absenceTypeSlug`) |
| `PUT` | `/v1/teams/{team}/staff/members/{memberId}/leave-balance` | Set entitlement/carryover for a year and absence type |

## SDK

Use `client.staff` (`StaffResource`):

```ts
await client.staff.listShifts(team.slug, { from, to })
await client.staff.createShift(team.slug, { userId, startsAt, endsAt, placeId })
await client.staff.createShiftsBulk(team.slug, { userId, startsAt, endsAt, weekdays: [1, 3], until })
await client.staff.approveAbsence(team.slug, absenceId, 'Approved')
await client.staff.timesheet(team.slug, { from, to, placeId })
await client.staff.meToday()
await client.staff.meClock({ type: 'clock_in', clientUuid, placeId })
await client.staff.meCancelTimeCorrection(correctionId)
```

The Rust SDK exposes the same resource methods (`joai_sdk::resources::StaffResource`).

## Auth for native apps

Native apps use the existing JoAi login handoff: open `https://joai.ai/login?redirect=joaistaff://auth&team={team}`, the API appends a single-use `token`, and the app exchanges it at `POST /v1/auth/verify`. `joaistaff://` and `joaichallenges://` are allowed native redirects alongside `joai://` and `tauri://`. Store the resulting bearer token in Keychain/Keystore and protect it with biometrics.

## MCP

Staff endpoints are not exposed as MCP tools yet. `staff` is registered in `NativeApp` and `FeatureAccess` so it can be plan-gated and installed per team.

## Related

- [Appointments](/apps/appointments) — bookings, availability and guest check-in
- [JoAi Staff native app](../apps/) — companion app source lives in `joai--apps`
