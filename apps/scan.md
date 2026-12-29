# JoAi Scan

JoAi Scan is the universal scanner companion — one native app for **Smart Links QR**, **product barcodes/GTIN**, **stock movements**, **loyalty stamps**, **form check-ins** and **place visits**. It reuses the existing Smart Links, Shop/Products, Loyalty, Forms (Warps) and Places APIs through the official SDK.

## What it does

- **Auto or manual mode:** detects product barcodes, Smart Links (including `/v/{variation}` QR codes), loyalty pass URLs, form URLs and place URLs automatically; mode chips let the operator force a specific lookup.
- **Smart Links:** resolves the short URL to the link or variation, shows destination, status and scan count, and opens the destination.
- **Products & stock:** looks up a variation by barcode, shows product/variant, SKU, barcode/GTIN, price, flat stock and available stock, and adjusts flat stock by −1/+1 through the product variation update endpoint. Batch-tracked variants are read-only and point to Shop batches.
- **Loyalty:** scans a member pass URL/contact ID, shows current points, tier and reward readiness, and stamps a visit through the loyalty stamp endpoint.
- **Forms:** resolves a form QR/URL through the Warps API, reads the collect fields from the form definition, submits single-field check-ins directly or opens the hosted form for multi-field check-ins.
- **Places:** resolves a place QR/URL/slug, shows address, city, rating and reviews, opens maps and records a local visit in the device activity history.
- **Activity & Me:** local scan/action history with clear action, profile, team/place switcher, push registration and biometric session unlock.

## Native app

**JoAi Scan** (`ai.joai.scan`, scheme `joaiscan`) shares the native shell conventions of Staff and Challenges:

- Hosted login handoff (`joaiscan://auth`), single-use token exchange and credential-store session.
- `joaiscan://scan?code=...` accepts codes from a native camera/barcode bridge, hardware scanner or Shortcuts; the app resolves the code immediately.
- Team and place switcher with logo + place label, persisted selection.
- Push registrations use the shared installs registry (`POST /v1/installs`, `appBundleId: ai.joai.scan`) and opt out on logout.
- Biometric unlock for stored sessions and all six locales (`en`, `de`, `es`, `fr`, `it`, `ro`).
- Theme `scan` (blue/cyan palette) with the shared Liquid Glass design system on iOS and flat parity on Android.

## App configuration

- `apps/scan/app.json`: slug `scan`, bundle IDs `ai.joai.scan`, scheme `joaiscan`, theme `scan`, native apps `scan`, `smart-links`, `shop`, `loyalty`, `forms`, `places`.
- Native app registry: `NativeApp::Scan = 'scan'` with `TeamView` feature access.
- Snapshot scenes: `default`, `smart_link`, `product`, `loyalty`, `form`, `form_submitted`, `place`, `activity`, `me`, `locked`, `login`, `team_picker`.

## Related

- [Smart Links](/apps/smart-links)
- [Shop](/apps/shop) — products, variations, barcodes and stock
- [Loyalty](/apps/loyalty) — members, rewards and stamping
- [Forms](/apps/forms) — public forms and submissions
- [Places](/apps/places)
- [Staff](/apps/staff) · [Challenges](/apps/challenges) — sibling native apps
