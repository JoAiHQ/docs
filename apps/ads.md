# Ads

Ads is the paid-ads control plane. Install it under **Team settings → Apps**; the sidebar entry and matching MCP tools become available to team managers.

## Overview

- Connect ad accounts with OAuth (Meta, Google Ads, TikTok Ads, LinkedIn Ads) or manual credentials. Credentials are encrypted and never returned.
- Create campaigns per market, creatives with media, and concept experiments with budgets, decision dates and audiences.
- Launch, pause and change budgets only through policy guardrails and audit actions.
- Reconcile platform metrics with first-party conversions from JoAi orders and completed bookings.
- Build retargeting audiences from website/event data, contact segments, customer lists and lookalikes.

Providers: Meta is available; Google Ads, TikTok Ads and LinkedIn Ads are beta; OpenAI Ads is experimental. `list_ad_providers` returns the active capabilities, credential fields, placements and objectives.

## How it fits into JoAi

Ads is built on top of first-party event tracking and domain events:

- Store and client-site page events flow through `POST /v1/tracking/events` into `AdEvent` rows. Domain names are normalized in the Ads listener: `product_viewed` / `service_viewed` → `view_content`, `cart_item_added` → `add_to_cart`, `checkout_started` → `initiate_checkout`.
- Completed JoAi orders (`OrderExecutedEvent`) and bookings (`BookingCompletedEvent`) create qualified purchase and booking `AdConversion` rows with visitor/click/UTM attribution.
- New contacts feed first-party lead events with hashed identities.
- Client-site tracking events feed retargeting only. Use the authenticated `record_ad_conversion` tool for external or offline qualified conversions.
- JoAi Analytics is a separate cookie-free site-traffic module; Ads does not read or write its dashboard.

Client sites hosted by the shared clients host automatically receive the first-party Ads tracker when the team has the `ads` feature. Conversion/tracking markup is optional:

- `data-joai-ad-event="lead|booking|purchase|view_content|add_to_cart|initiate_checkout"`
- optional `data-joai-ad-value-cents`, `data-joai-ad-currency`, `data-joai-ad-content`

## Guardrails

- The team ad policy controls auto-pilot level, daily/monthly caps, scale step, change interval, killed experiments, banned words and the kill switch.
- Launching checks kill switch, caps, banned words, future decision date, provider capabilities and synced audiences.
- Budget changes enforce the scale step, change interval and caps. Pausing remains available during a kill switch.
- Money and visibility actions always require MCP approval.
- Every launch, pause, budget change, policy change and audience sync is recorded as an `AdAction`.

## Local simulation

For local or sandbox work, enable `meta.simulated = true` on an ad account or set `ADS_SIMULATE=true` in the API environment. `SimulatedAdsAdapter` produces deterministic platform IDs, metrics and audience syncs without external HTTP calls.

## Operations

- Run the Ads migrations before deploying.
- Keep queue workers and the scheduler running for hourly account sync, audience refresh, OAuth token refresh and kill-switch pausing.
- `FEATURE_TRACKING` must be enabled for storefront and client-site page events to enter the tracking endpoint.
- Keep `APP_KEY` stable; ad-account credentials are encrypted with it.
- Configure provider OAuth credentials and callback URLs (`/v1/ads/oauth/{provider}/callback`) before enabling OAuth in the UI: `META_APP_SECRET`, `GOOGLE_ADS_CLIENT_ID` / `GOOGLE_ADS_CLIENT_SECRET` / `GOOGLE_ADS_DEVELOPER_TOKEN`, `TIKTOK_ADS_CLIENT_ID` / `TIKTOK_ADS_CLIENT_SECRET`, `LINKEDIN_CLIENT_ID` / `LINKEDIN_CLIENT_SECRET`.
- Before live spend, smoke-test OAuth connect, launch, pause, budget change, metrics sync and audience sync against a real provider account in staging with low caps and the kill switch available.

## MCP

Use `skill://ads/SKILL.md` for the full agent workflow and tool list.
