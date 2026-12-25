# Staff

The Staff app is JoAi's workforce module for shifts, time clock entries, absences and leave balances. It is the backend for the **JoAi Staff** companion app and the Team → Staff admin screens in the PWA.

## What it does

- Schedule work shifts per team member (not appointment availability — that stays in [Appointments](/apps/appointments)).
- Staff clock in/out and start/end breaks from JoAi Staff; entries are idempotent on a client UUID, so offline replays cannot duplicate punches.
- Timesheets summarize worked minutes, break minutes and entry counts per member; CSV export is available for payroll handoff.
- Staff request vacation, sick leave and other absence types; managers approve or reject in the PWA.
- Approved absences count against annual leave balances and block that staff member's appointment availability.
- Per-team settings: annual vacation days default, workdays, holidays, timezone; per-member leave entitlement/carryover overrides.

## In the app

- Install **Staff** under **Team settings → Apps** (`NativeApps.Staff = 'staff'`).
- Open **Staff** in the sidebar:
  - Overview — worked time, scheduled shifts, pending absences/corrections.
  - Shifts — create/cancel/delete work shifts per member.
  - Timesheets — summaries and time entries, CSV export.
  - Absences — approve/reject requests and view leave balances.
  - Settings — leave defaults, workdays, holidays, absence types.

## Native app

**JoAi Staff** (`ai.joai.staff`, scheme `joaistaff`) is the frontline self-service app:

- Today: clock in/out, break, live timer, next shift, pending requests; offline outbox sync.
- Schedule: own work shifts, team absences, request absence, leave balances.
- Me: hours, time correction requests, balances, logout (stored sessions unlock with biometrics on launch).
- Native shell: hosted JoAi login handoff, biometric unlock for stored sessions, push notification registration, and all six app locales (en/de/es/fr/it/ro).
- Top team/place badge: shows the active team logo and, next to it, the selected place name (from `GET /v1/teams` and `GET /v1/places?team={slug}`, falling back to the team name when no place exists). A dropdown chevron appears only when the member has more than one team or the active team has more than one place; the picker lists teams and places. Switching persists the selection, reloads shifts and keeps queued offline punches tagged with their team. When there is only one team and one place the badge is static without a chevron.
- No appointment list or guest check-in — that is the Appointments native app.

Push devices use the shared install registry: `POST /v1/installs` upserts a native device with `pushProvider` `apns`/`fcm`, `pushProviderRef` as the native token, `platform`, `appBundleId` `ai.joai.staff` (or `ai.joai.fit`), `pushStatus`, `locale` and `version`; signing out calls `POST /v1/installs/opt-out` with `pushStatus: opted_out`.

## API

All routes are under `/v1` and require the `auth.api` bearer token. Team-scoped calls pass `X-Team: {slug}`.

### Self-service (`staff/me/*`)

| Method | Path | Description |
| --- | --- | --- |
| `GET` | `/v1/staff/me/profile` | Current staff member, team and role |
| `GET` | `/v1/staff/me/today` | Current shift, clock state, next shift, pending requests, leave balance |
| `GET` | `/v1/staff/me/shifts` | Own shifts (`from`, `to`) |
| `GET` | `/v1/staff/me/timesheet` | Own entries and worked/break totals |
| `POST` | `/v1/staff/me/time-entries` | Clock in/out, break start/end (`type`, `clientUuid`, optional `occurredAt`, `note`) |
| `POST` | `/v1/staff/me/time-corrections` | Request a correction for an entry |
| `GET`/`POST` | `/v1/staff/me/absences` | List or request absence (`absenceTypeSlug` or `absenceTypeId`, `startsOn`, `endsOn`, optional half-days, note, documentUrl) |
| `DELETE` | `/v1/staff/me/absences/{absence}` | Cancel a pending absence |
| `GET` | `/v1/staff/me/leave-balances` | Own leave balance (`year`) |
| `GET` | `/v1/staff/me/absence-types` | Active absence types (defaults created lazily) |

### Manager (`teams/{team}/staff/*`, TeamManage)

| Method | Path | Description |
| --- | --- | --- |
| `GET`/`POST` | `/v1/teams/{team}/staff/shifts` | List/create work shifts |
| `PATCH`/`DELETE` | `/v1/teams/{team}/staff/shifts/{shift}` | Update/delete a shift |
| `POST` | `/v1/teams/{team}/staff/shifts/{shift}/cancel` | Cancel a shift |
| `GET` | `/v1/teams/{team}/staff/time-entries` | List time entries |
| `PATCH`/`DELETE` | `/v1/teams/{team}/staff/time-entries/{entry}` | Correct/delete an entry |
| `GET` | `/v1/teams/{team}/staff/timesheets` | Per-member timesheet summaries and entries |
| `GET` | `/v1/teams/{team}/staff/timesheets/export` | CSV export (GET or POST) |
| `GET`/`POST`/`PATCH`/`DELETE` | `/v1/teams/{team}/staff/absence-types` | Manage absence types |
| `GET` | `/v1/teams/{team}/staff/absences` | List absences (`status`, `from`, `to`, `userId`) |
| `POST` | `/v1/teams/{team}/staff/absences/{absence}/approve` | Approve pending absence |
| `POST` | `/v1/teams/{team}/staff/absences/{absence}/reject` | Reject pending absence |
| `GET` | `/v1/teams/{team}/staff/time-corrections` | List correction requests |
| `POST` | `/v1/teams/{team}/staff/time-corrections/{correction}/approve` | Approve correction (applies change) |
| `POST` | `/v1/teams/{team}/staff/time-corrections/{correction}/reject` | Reject correction |
| `GET`/`PATCH` | `/v1/teams/{team}/staff/settings` | Team staff settings |
| `GET` | `/v1/teams/{team}/staff/leave-balances` | Leave balances for all members |
| `PUT` | `/v1/teams/{team}/staff/members/{memberId}/leave-balance` | Set entitlement/carryover for a year |

## SDK

Use `client.staff` (`StaffResource`):

```ts
await client.staff.listShifts(team.slug, { from, to })
await client.staff.createShift(team.slug, { userId, startsAt, endsAt })
await client.staff.approveAbsence(team.slug, absenceId)
await client.staff.meToday()
await client.staff.meClock({ type: 'clock_in', clientUuid })
```

The Rust SDK exposes the same resource methods (`joai_sdk::resources::StaffResource`).

## Auth for native apps

Native apps use the existing JoAi login handoff: open `https://joai.ai/login?redirect=joaistaff://auth&team={team}`, the API appends a single-use `token`, and the app exchanges it at `POST /v1/auth/verify`. `joaistaff://` and `joaifit://` are allowed native redirects alongside `joai://` and `tauri://`. Store the resulting bearer token in Keychain/Keystore and protect it with biometrics.

## MCP

Staff endpoints are not exposed as MCP tools yet. `staff` is registered in `NativeApp` and `FeatureAccess` so it can be plan-gated and installed per team.

## Related

- [Appointments](/apps/appointments) — bookings, availability and guest check-in
- [JoAi Staff native app](../apps/) — companion app source lives in `joai--apps`
