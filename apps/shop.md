# Shop

Shop is the commerce native app: catalog, orders, coupons, subscriptions, payments, delivery, and your public storefront. Install it under **Team settings → Apps**, then open **Shop** in the sidebar.

## Overview

- Manage **products**, **services**, **coupons**, and **subscriptions**
- Create **orders** and **quotes** (catalog lines and **custom** lines)
- Fulfill physical orders and handle **returns**
- Connect **payments**, shipping, pickup, inventory, and **kiosk**
- Run a public store on **[store.joai.ai](/apps/public-surfaces)**
- Agents get Shop MCP tools once the app is installed

## In the app

### Dashboard tabs

| Tab | What you do |
| --- | --- |
| **Orders** | List/filter orders; status badge + **Fulfill** for pickup/shipping (stepper dialog); status dropdown for invoices; paid / outstanding / canceled revenue summary; commission agreements |
| **Returns** | Team Retouren list (order, customer, status, date); approve / reject / receive / refund; create from the order menu |
| **Products** | Product catalog (variations, media, tags, structured details, store listing) |
| **Services** | Bookable/sellable services (shared with [Appointments](/apps/appointments)) |
| **Batches** | Shown when batch tracking is on: receive lots, inspect movements, adjust/transfer/block, and export a recall list |
| **Coupons** | Discount codes and gift vouchers (enable under Settings → Storefront first); list shows redemption count; open a coupon to see orders that used it and, for vouchers, issue/redeem codes |
| **Subscriptions** | Merchant view of customer subscriptions (cancel/resume) |
| **Tables** | Food & drink teams only — open orders by table |

Use **Open store** in the header to jump to the public storefront.

### Catalog

1. Open **Shop → Products** (or **Services**)
2. Create items with prices, SKUs/variations, media, tags, and a **tax rate** (defaults to the team default from Settings → Tax)
3. Toggle **list on store** / active vs hidden as needed
4. On **Services**, drag rows to set the order shown in your storefront and booking page (or set `order` via API / agents)
5. Set `priceDisplay` to `from` when the price is only a starting price (e.g. “ab 60 €”). Products with several distinct active variation prices show as from automatically; default is an exact price.
6. Optional editor surfaces:
   - **Variations** (e.g. color / size types)
   - **Volume pricing**
   - **Related products** (kiosk upsells)
   - **Product details** — reusable sections shown on the storefront (nutrition tables, ingredients, specs, care instructions, etc.). Each section has a key, title, and either label/value rows (`kv`) or a text block (`text`). Titles and values can be translated.
   - **Product configurator** (warp-backed options when configured)
   - **Booking details** on services (same configurator; set it via `settings.configurator` on `create_service` / `update_service`; phone-named/labeled fields are saved on the CRM contact when customers book)
   - **Stock** per product/variation when inventory is on
   - **Barcode** per variation (EAN/GTIN/UPC or your own code, unique per team; product search matches it exactly)
   - **External references** per variation (link icon in the variations table): the article ID of the same item in a till/POS, ERP, marketplace, supplier, or other system. Each external ID is unique per team and source, and a variation can have several

**Product sorting:** `GET /v1/products` accepts an ordered `sort` list such as `sort=availability:desc,name:asc`. Fields: `featured`, `name`, `price`, `availability`; append `:asc` or `:desc` to override the field default (`featured:desc`, `name:asc`, `price:asc`, `availability:desc`). Multiple keys apply in order, so pagination stays stable. The legacy values `price_asc`, `price_desc` and `name` still work.

**Volume pricing:** add quantity tiers with a minimum quantity and unit price. The storefront product page and cart apply the highest reached tier, re-price the line when the quantity changes, and keep order lines/checkout on the same tier.

**Product details** live in `meta.details` on the product (API / MCP / warps). Example:

```json
[
  {
    "key": "nutrition",
    "title": { "de": "Nährwerte", "en": "Nutrition" },
    "kind": "kv",
    "rows": [
      { "label": { "de": "Energie" }, "value": { "de": "350 kcal" } }
    ]
  },
  {
    "key": "ingredients",
    "title": { "de": "Zutaten" },
    "kind": "text",
    "text": { "de": "Maismehl, Wasser, Salz" }
  }
]
```

Pass `details: []` (MCP) or nested `meta.details: []` (API) to clear all sections. Warps send details via `payload:meta.details`.
**Tags:** first tag is the **category** (Shop → Products filter + storefront category chips); further tags are labels (e.g. Vegan). Category options for the Products filter come from `GET /v1/products/categories` (`categories` + `hasUntagged`). The Products list also filters by stock (`stock=out_of_stock|low_stock|in_stock|unlimited`; `low_stock` uses the team threshold, default 5), active state (`active=0|1`), and sorts via `sort=featured|name|price_asc|price_desc`. Product and service lists are paginated (`page` / `perPage`, with `meta.currentPage` / `meta.lastPage` / `meta.total`). Pass `all=1` for a single full-catalog response (capped).

[Kiosk](/kiosk) uses English lowercase product tags as categories — see the kiosk tag list.

### Gift vouchers

Coupons can be **discount codes** or **gift vouchers**. In the coupon form choose **Gift voucher**, set the voucher value, the validity in days (default 3 years) and the sale price, then choose **Digital** (emailed code) or **Printed** (physical card that is collected or shipped), and list it on the store if customers should be able to buy it.

- **Selling:** a voucher is an ordinary order line. Codes are issued automatically when the order is confirmed (after payment/approval) and emailed with a QR code. Codes can also be issued manually from the voucher edit page.
- **Redeeming:** open the voucher and use **Voucher codes** to look up or scan a code, redeem part of the balance or the full amount, and see the remaining balance and status. The Coupons screen also has a **Redeem voucher** button with QR scanning on web and mobile for quick counter use. Redemptions are recorded in the ledger.
- **Bookings:** customers can enter a voucher code when booking; the code is attached to the appointment for staff to redeem on site. In the appointment popup, staff can scan or look up one or more vouchers and redeem them against the booked service, up to the remaining service amount; any unused voucher balance stays on the voucher.
- **Lifecycle:** deactivate a voucher to stop selling it. A voucher that already has issued codes cannot be deleted (the ledger is preserved); users with issued codes can still redeem them.
- **Presentation:** the coupon cover image is shown on the store card, the voucher page and the voucher email when one is attached.
- **Wallet:** the voucher email links to a voucher page with **Add to Apple Wallet** / **Add to Google Wallet** buttons; the code remains the source of truth.
- **API:** list/issue codes with `GET|POST /v1/coupons/{coupon}/codes`; look up, redeem and void with `GET /v1/coupon-codes/{code}`, `POST /v1/coupon-codes/{code}/redeem` and `DELETE /v1/coupon-codes/{code}`.
- **Code expiry:** issued codes inherit the coupon expiry by default (vouchers also support `voucherValidityDays` from issue). The issue call accepts an optional exact `expiresAt` (ISO 8601 timestamp with timezone) or `validForMinutes` (relative minutes from issue) — do not send both. Either way the resulting code expiry is capped by the parent coupon’s `expiresAt`, so set the coupon expiry accordingly.

### Orders and quotes

Need a configurable client-facing scope before creating the quote? See [Client proposals](/apps/shop/proposals).

1. Open **Shop → Orders**
2. **New order** → pick a [contact](/apps/contacts), add lines, optionally send confirmation
3. Choose **Order** or **Quote**
4. Optionally price as **excl. VAT** (net)
5. For physical **Orders**, optionally set **Fulfillment**:
   - **Pickup** — choose an active location from Delivery settings
   - **Shipping** — pick a contact address and a rate from your shipping zones (quoted for that country/ZIP and line items). The contact needs an address first; configure zones under Shop → Settings → Delivery

The **Invoice recipient** supplies the buyer block on the invoice: its billing address (street, ZIP, city, country) is printed and determines VAT, and its name is used when the address has one. Set it during creation or editing when the invoice should go to another contact (for example, an accounting inbox). Without an invoice recipient the customer contact is used. An invoice is only issued when a billing address is on file: if the recipient has no street/ZIP/city/country, invoice creation and PDF delivery are blocked with a clear error instead of printing a name-only buyer block or a silent 0 % VAT invoice. Previews rendered before an address is added show **billing address missing** in the buyer block. The chosen recipient also receives invoice and confirmation emails.

**Customer emails:** Online checkout (card, Mollie, Stripe, …) sends the team-branded order confirmation only after payment. Offline / bank-transfer orders can confirm when placed, then send a payment-received note (with invoice) once paid. On a pending order, **Notify contact** sends a branded **confirmation** or **payment reminder** to the customer; the sender agent is optional. Without one the email goes out as the team via platform mail, with one the agent supplies the sender name. Agents can trigger the same flow from MCP via `joai-order-notify` (`type`: `confirmation` or `payment-reminder`), where the executing agent is used as sender. Each type can be sent once per hour per order.

**Payment reminders:** Opt in under **Shop → Settings → Payments → Payment reminders**. When enabled, unpaid pending shop orders (not quotes, marketplace purchases, or zero-total) get automatic customer emails on a payment-aware cadence — card/Mollie (and pickup with a reserved slot): **1 → 3 → 7 days**; bank transfer / offline: **3 → 7 → 14 days** — then stop. Already-old unpaid orders may get the first reminder soon after opt-in; later reminders still wait the full gap (not a same-day burst). Paying or canceling the order ends reminders. Manual payment reminders from the order menu count toward the same cap. Each reminder includes the invoice PDF when available (same as order confirmation), uses a guest pay link that works without login, and notifies **active team members** (push); the third/final reminder uses stronger “still unpaid — please follow up” copy.

Guest pickup checkout asks for a phone number so the shop can coordinate collection. Shipping checkout treats phone as optional. When a guest enters a phone, that number is stored on the matched CRM contact (by email) and is what Shop → Orders, fulfill dialogs, and board cards show. A later checkout with a different phone updates the contact. Leaving shipping phone empty does not clear a phone already on the contact. On order review, pickup checkouts let the customer pick an available **Abholzeit** from the team’s appointment calendar (same availability as `/book`). Placing the order books a real pickup appointment and embeds it on the order as `meeting` (with `scheduledAt`, timezone, status, …). That time appears on the customer confirmation email, the merchant order alert, and the delivery note. When Board (Planner) is installed, the order also creates a backlog item with notes, configurations, and the pickup deadline; fulfillment then moves that item forward only — Ready/Shipped → Review, Delivered → Done (never back from Done). After online payment, pickup and shipping orders are **confirmed**; they become **delivered** only when fulfillment or handover is completed.

Invoice and service orders without pickup/shipping stay **pending** until payment is recorded. Changing status to the closed state runs the paid path and shows as **paid** (not “delivered”). Pickup and shipping keep their fulfillment labels (“ready for pickup”, “picked up”, “delivered”).

For **pickup** (Abholung) and **shipping**, Shop → Orders stays calm: status badge plus a **Fulfill** action. The fulfill dialog walks payment → prepare → ready/shipped → collected/delivered with a packing checklist when marking ready or shipped, optional shipping tracking (carrier dropdown loaded from the API + tracking number; the API builds the carrier tracking link; after ship you can correct tracking in the same dialog; MCP `create_fulfillment` / `update_fulfillment` do the same from `carrierCode` + `trackingNumber`), and one primary button per step. Marking a shipping order shipped emails the customer with carrier, tracking number, and link when available. From the same dialog — and from the order menu / packing station on the order page — team managers can open a **delivery note** PDF (Lieferschein) via a signed URL — same visual language as invoices (logo, seller/customer blocks, footer), with order number, date, booked pickup appointment, customer contact, pickup place or shipping address, location instructions, physical line items with quantities, order notes, and handover signature lines — no prices, no customer number. Shipping orders also get a downloadable **shipping label** PDF (Versandetikett) — a compact 100×150 mm address label (from/to + order number). When marking shipped, merchants can opt in to open that label automatically (on by default). Weight and dimensions are not collected yet — they will appear when a carrier API needs them. Packing PDF links are merchant-only (not on guest order access). Carrier APIs are not required yet (manual logistics provider, swappable later). Agents can read `shippingLabelUrl` / `deliveryNoteUrl` from `joai-order-get` when acting as the team. Handoff (collected/delivered) only confirms — no re-checking items. Search orders by phone, order number, or name. Pickup-only shops use Neu / In Vorbereitung / Zur Abholung bereit / Abgeholt filters; mixed pickup+shipping lists use neutral Ready / Completed labels. The list shows time, phone, item quantities, and the concrete payment method (PayPal, card, bank transfer) when Mollie reports it. Mark **ready for pickup** on a paid order emails the customer (DE) with the order number, pickup place, and guest order link; the guest thank-you page shows the same pickup status through prepare → ready → picked up. Marking the fulfillment delivered sets the order to **delivered** (“picked up”) and emails the customer with the matching branded status email (delivered for shipping, collected for pickup). Cancelling an order emails the customer a branded cancellation notice, including pending and approved-but-unpaid orders; an optional cancellation reason from the cancel dialog is included when provided. Manual status jumps that skip steps are blocked; cancel remains available from the order menu.

**Post-checkout return:** Mark a brandless [Sites](/sites) record as type `shop` (with a public URL) so guest thank-you pages can send buyers back to that storefront. One shop site per team.

**Line items:**

| Type | How |
| --- | --- |
| **Product / service** | From catalog (inherits the catalog item’s tax rate) |
| **Custom** | Description + quantity + unit price + optional tax rate (no catalog row) |

Custom lines are for one-offs (repair, travel, materials). They appear on the order and invoice. Allowed only for authenticated team/agent create — **not** public checkout or [kiosk](/kiosk). Mixed VAT (e.g. food vs drink) is handled per line via tax rates — not order-level tags.

**Editing a pending order:** while an order is still pending, team managers can change line quantities and unit prices, rename custom lines, or add and remove lines via `PUT /v1/orders/{order}/items`. Totals, VAT and reserved stock are recalculated, and an already issued invoice is regenerated. Editing a confirmed, paid or otherwise closed order is rejected — fix the draft instead of cancelling and re-creating it.

Orders tab also surfaces **order revenue stats** (paid, outstanding, canceled/returned) and **commission agreements** where configured for the team.

### Invoices and payment QR codes

Invoices show **invoice date** and **service date** (Leistungsdatum). Service date defaults to the invoice date when unset; set it when supply/service happened on a different day.

Pending invoices include payment instructions in the notes:

| Team setup | What appears |
| --- | --- |
| **Bank only** (IBAN/BIC set, `payments.online` off or unset) | Bank transfer text + **SEPA transfer QR** (EUR) so customers can scan in their banking app |
| **Online payments** (`payments.online` on — requires payment setup) | Pay link + **link QR** to the order page (bank text still shown if configured) |

`payments.online` is opt-in: missing/unset means offline. The order number is always used as the payment reference in both the printed bank details and the SEPA QR. SEPA transfer QRs are EUR-only and skipped if the IBAN checksum is invalid. Paid invoices omit payment QR codes.

### Paying a pending order

On the customer order page (logged in or as a guest with the order link) the pay button follows what the shop has configured:

| Shop setup | What the pay button does |
| --- | --- |
| **Online payments only** | Opens the gateway checkout directly — no extra step |
| **Bank details only** (`payments.online` off) | Opens the bank transfer details: amount, reference, account holder, IBAN, BIC and the SEPA transfer QR |
| **Both** | Opens a picker with card and bank transfer |

Each option only appears when it is actually available: card when the shop takes online payments (or the order already carries a payable gateway), bank transfer when account holder, IBAN and BIC are set. With a single available method the button opens it directly — the gateway or the transfer details — and no picker appears. Turning card payments off therefore removes card checkout from pending orders too. Picking bank transfer shows the transfer details and nothing else; the order stays **pending** until the merchant records the incoming payment.

### Fulfillment and returns

For physical pickup or shipping orders after payment:

1. Open **Fulfill** on the order (list or order page)
2. Check off items in the dialog, then use the primary action (**ready for pickup** / **shipped**, then **collected** / **delivered**)

**Returns (Retoure):** A customer can request a return once the order is **paid** and at least one physical item is **delivered** or **picked up**. Eligibility is per item: only the delivered quantity not already in an open or completed return is offered. When items span multiple shipments, JoAi creates one return per fulfillment. The customer picks items and quantity and gives a reason — on the store order page, from **Your orders** (shown as *Retoure beantragen*), or on the order confirmation page (guests use the link from their email). The order page shows each return’s items, seller note, refund amount, and what to do next. A merchant can also open **Create return** from the order menu to log a return on the customer's behalf (reason, items, optional condition note); MCP `create_return` does the same and persists the return.

Shop → **Returns** lists all returns of the team with order, customer, reason, status, and date. Each return moves **requested → approved → received → refunded**, or can be **rejected** with an optional note for the customer. Approve, reject, receive, and refund use confirmation dialogs (not browser prompts). The customer is emailed when the return is **requested**, **approved**, **rejected**, **received**, and **refunded**. Refund amounts follow the returned line totals (including tax for net-priced orders) and are processed through the order’s payment provider when connected (e.g. Mollie). The same actions are available on the order row. Return receipt and inspection are separate from the refund: a refund never changes sellable stock. If returned goods are restocked, choose **Restock** with the original lot and returned quantity; otherwise choose **Scrap**. The original shipment and its lot stay on record after a return.

### Batch & MHD tracking (opt-in)

Batch tracking is off unless you enable it under **Shop → Settings → Inventory**. Existing shops and variants keep their flat stock or unlimited stock behavior.

1. Enable **Batch & MHD tracking** and set the **minimum remaining shelf life** in days. `0` means a lot stays sellable through its best-before day.
2. Open a product variation → **Inventory & bundle** and enable **Track this variant by batch**. A batch-managed variant then derives availability from lots only; the flat stock counter is not used and direct stock edits are rejected. Enabling is blocked while the variant still has open stock reservations, so reconcile opening balances and reservations first. Disabling is blocked while the variant still has lot stock or open reservations, so the same units cannot be counted twice.
3. Go to **Shop → Batches** to receive a lot by **SKU, lot code, MHD, stock pool, location, and quantity**. Missing or ambiguous MHDs are kept out of sellable stock. Once you verify the date on the label, enter it using the lot’s **Best before** action. This does not add stock.
4. Stock movements record who made the change and when. Receive each part of a split delivery into its own pool or location using the same production lot code. A transfer moves the entire balance at the source and requires an empty destination for that lot. A lot with open reservations cannot be moved until those reservations are released or fulfilled. Blocking a lot blocks all its balances and makes any packs assembled from it unavailable.
5. `Online only` stock is reserved for online orders. A pickup order can use stock at its collecting location or without a fixed location. Batch-managed products must go through shipping or pickup so staff can confirm the lots. The kiosk’s direct handover flow is not available for these products.
6. Checkout reserves the earliest eligible lot (FEFO) with a stable tie-break. Reservations are all-or-nothing; concurrent orders cannot oversell the last units. The product page shows the earliest MHD of the lots still available, and batch-managed variants and bundles show derived availability in the product list instead of unlimited stock.
7. In the packing dialog, choose how many units are in this shipment or pickup. Confirm the reserved quantities or enter the amounts you actually packed from each eligible lot. You can split quantities across lots or change the picks before pickup. JoAi deducts the confirmed lots at dispatch or physical handover, once. An order remains open until all quantities are delivered or collected. The order page, the fulfillment dialog and the delivery note show the lot and MHD used or reserved for every item.
8. Blocking a reserved lot, or a lot that is now too short-dated, blocks dispatch with an actionable reason until a valid replacement lot is picked.
9. **Recall export** (Shop → Batches → Recall export) lists only shipped/delivered quantities for a lot and can be downloaded as CSV. Reservations and cancelled shipments are excluded. Preassembled pack lots resolve the component lots that went into them. Orders created before batch tracking was enabled have no reliable lot evidence and are treated as untracked in recall results.

### Product bundles

A bundle is a normal sellable product variation with its own SKU and price plus a **Contents** list of existing product variants. Open the variation → **Inventory & bundle** → choose **Bundle type**. Bundle stock is derived from its components (assembled) or its finished lots (preassembled), so the flat stock field is not editable for bundles.

- **Assembled to order**: the physical component lots are reserved and deducted; packing records the component lots. A standalone sale and this bundle compete for the same component stock.
- **Preassembled**: enable batch tracking on the finished variant, then choose **Assemble finished lot** in its inventory settings. Enter the input lots and quantities you actually used. The finished lot uses the earliest input MHD unless you supply an earlier one. Selling the pack deducts the finished unit only; a component recall also finds affected pack orders.
- Fixed contents appear on every order. **Choice group** rows let the customer pick from a list; set **minimum/maximum choices** and an optional price delta per choice. Configured content is validated and priced on the server.
- Fixed digital components are included in the order without consuming stock or appearing on the packing list. If the component is a PDF, arrange delivery of the file separately.
- **Whole case from one lot** requires each case to draw a component’s full case quantity from one lot. Different cases in the same order can use different lots.
- The order snapshots the selected components, quantities, prices, tax class details, and fulfillment mode. Editing the bundle later does not change an existing order or packing list.
- Nested bundles are not supported in this release.

### SC-Line and BMD handoffs

SC-Line stock sync and BMD invoicing are **not enabled**. No live connector is implemented because the vendor interface and test environment are not verified yet. JoAi keeps stable internal lot/movement IDs and room for external SKU/location mappings so a connector can be added once the contract exists. Do not scrape the desktop UI, write to a vendor database, or add a guessed API.

When BMD is enabled in a future release, the target flow is: accepted order → BMD issues the invoice at the agreed trigger → JoAi imports the original PDF and external invoice number → JoAi shows it on the order and emails it once. BMD invoice status is tracked separately from payment and fulfillment; all JoAi invoice-number and PDF paths, including the order-confirmation fallback, must be bypassed in that mode.

Invoice-only orders still use the status control (including **paid** when closed).

### Settings

**Shop → Settings**:

| Tab | Use for |
| --- | --- |
| **General** | Currency, billing address, bank details for invoices, order notification emails |
| **Payments** | Online payments on/off; Stripe Connect / Mollie Connect; bank details |
| **Delivery** | Shipping zones & rates; fulfillment / pickup locations |
| **Tax** | VAT / tax rates for the catalog (default + reduced/special rates) |
| **Inventory** | Team-level stock tracking on/off and low stock threshold (default 5); optional batch/MHD tracking with a minimum remaining shelf life; then set stock or receive lots on products/variations |
| **Storefront** | [Kiosk](/kiosk) on/off; enable coupons; one-click **reorder** from order history (signed-in customers; unavailable lines are skipped); optional **custom legal page URLs** |

**Order notification emails** (General): optional list of addresses (e.g. `bestellung@shop.example`) that receive a merchant alert when a shop order is placed — paid online orders after payment, bank/offline orders when created. Separate from customer confirmations and team seats.

#### Legal pages and checkout disclosure

Every public storefront gets built-in legal pages at `/{locale}/{team}/legal/{terms|privacy|withdrawal|imprint}`.

**Automatic profile** (no extra settings):

1. Detect merchant country from invoice country → IBAN → timezone  
2. If EU/EEA/UK (or a generic `Europe/*` timezone) → built-in **14-day withdrawal** notice  
3. Otherwise → built-in **returns** notice (no statutory withdrawal claim)

Country-specific statutes (FAGG, BGB, …) belong in **custom legal URLs** under Shop → Settings → Storefront when needed. Genuss and similar shops can host their own texts there.

Checkout shows the matching notice and requires acceptance of terms, withdrawal/returns, and privacy before a paid order.

#### Tax rates

Teams start with a default VAT rate. Add more rates (e.g. reduced food VAT) under **Shop → Settings → Tax**, then assign them on products, services, or custom order lines. Lines without an assigned rate — including custom lines — use the team default, so invoices never silently fall back to 0 %. Invoices and order accounting break tax down by rate. Agents manage the same rates via `tax-class-list` / `tax-class-create` / `tax-class-update` / `tax-class-delete`, and pass `taxClassId` on product/service create/update or custom order lines.

#### Delivery details

**Shipping zones**

- Countries + optional postal-code rules
- Active flag and sort position

**Rates** (per zone)

- Price, free-shipping threshold, min/max order, weight limits, ETA days, active / position

**Fulfillment locations**

- Pickup / ship-from address and customer-facing instructions

Per-product **list on store** controls catalog visibility — there is no single global “hide store” switch on Storefront beyond kiosk/coupons.

Connect a payment account under **Payments** before online pay works. You can disconnect and reconnect accounts from the same place.

## Public surfaces

| Surface | Where |
| --- | --- |
| Store | `https://store.joai.ai/{locale}/{team}` |
| Kiosk | `https://store.joai.ai/{locale}/{team}/kiosk` |
| Booking (if Appointments) | store book URL / [Sites](/sites) |
| Bank transfer embed | `https://store.joai.ai/{locale}/{team}/embed` |
| Order / subscription portal | Pay; request returns (*Retoure beantragen*: items, qty, reason) once items are shipped or picked up; subscription **skip / pause / resume delivery** via portal (`create_portal_session`) |

### Bank transfer embed

Embed a SEPA bank-transfer QR for a public team: `https://store.joai.ai/{locale}/{team}/embed`. Requires complete EUR bank details (`bankAccountHolder`, `bankIban`, `bankBic`) under **Shop → Settings → General → Bank details**.

- No `amount` query: shows an amount input and generates/updates the SEPA QR live.
- `amount` query (e.g. `25` or `25.50`, max 2 decimals): fixed-amount mode, QR only.
- Optional `reference` query: encoded into the QR and shown in input mode (max 140 chars).
- If the team has a logo, it is shown in color in the center of the QR code.

It does not create an order or record a payment; the reference is for manual reconciliation.

```html
<iframe
  src="https://store.joai.ai/en/my-shop/embed?amount=25.00&reference=INV-123"
  title="Bank transfer"
  style="width:100%;max-width:360px;min-height:340px;border:0;"
  loading="lazy"
></iframe>
```

Full host map: [Public surfaces](/apps/public-surfaces).

## For agents (MCP)

Requires **Shop** installed. **Team** tools are for merchants; **customer** tools are for buyer flows (different MCP audience).

### Team (admin)

Shop admin UI and MCP tools require:

1. Sign-in on the correct environment (production `joai.ai`, or DevNet `devnet.joai.ai`)
2. An active team where you have **TeamManage** (Owner/Admin)
3. **Shop** installed on that team (**Team settings → Apps**)

If those are missing, the UI shows a permission lock and APIs return 403.

| Tool | Purpose |
| --- | --- |
| `create_product` / `update_product` / `delete_product` | Products; `create_product` accepts `stock`, optional `taxClassId`, optional `priceDisplay` (`exact` / `from`), and optional `details` sections; `update_product` accepts optional `details` (pass `[]` to clear) and `priceDisplay` |
| `create_product_variation` / `update_product_variation` | Variations; both accept `stock` (units available, `null` = unlimited) and `barcode` (unique per team; omit it to keep the current barcode, pass `null` to remove it on update) |
| `add_product_variation_external_reference` / `update_product_variation_external_reference` / `remove_product_variation_external_reference` | Link a variation to its article ID in another system (`source`: `pos`, `erp`, `marketplace`, `supplier`, `other`; `externalId` unique per team and source) |
| `find_product_variation` | Find one variation by `barcode`, or by `source` + `externalId` (checked first, then the barcode) |
| `create_service` / `update_service` / `delete_service` / `list_services` | Services (also with Appointments); create/update accept optional `taxClassId`, `order` (display sort, lower = earlier), `priceDisplay` (`exact` / `from`), and `settings.configurator` (booking detail fields; pass `[]` to disable) |
| `tax-class-list` / `tax-class-create` / `tax-class-update` / `tax-class-delete` | Team VAT rates (list first to resolve `taxClassId`) |
| `create_order` | Order or quote — catalog and/or **custom** lines; optional `invoiceContactId`; custom lines may pass `taxClassId` |
| `update_order` | Status, dates, or invoice recipient; clear `invoiceContactId` to use the customer |
| `notify_order` (`joai-order-notify`) | Send branded order confirmation to the customer contact as the executing agent (same path as Shop **Notify contact**) |
| `list_orders` / `delete_order` | List or delete orders (`list_orders` is paginated — use `page` / `perPage`, max 50, and read `meta.lastPage` for more); `list_orders` accepts `couponId` to show redemptions for a coupon |
| `create_coupon` / `update_coupon` / `delete_coupon` / `list_coupons` | Coupons and gift vouchers (`list_coupons` includes `redemptionCount` for team members). Coupon create/update accept `type` (`discount`/`voucher`), `voucherValidityDays`, `price` (sale price in cents), `digital`, and a translatable `name`; for vouchers `amount` is the voucher value. |
| `issue_coupon_codes` / `list_coupon_codes` / `lookup_coupon_code` / `redeem_coupon_code` / `void_coupon_code` | Coupon code lifecycle: issue one or more unique codes for a discount coupon or voucher (optionally email voucher codes), optionally set per-issue expiry with `expiresAt` (exact ISO timestamp) or `validForMinutes` (relative minutes, not both; capped by the parent coupon expiry), list codes with balances/status, look up a code, redeem all or part of the balance, and void a code. |
| `create_fulfillment` / `update_fulfillment` / `list_fulfillments` | Fulfillment |
| `list_returns` / `update_return` | Returns (merchant list and updates; also shown in Shop → Returns) |

Shipping zones / fulfillment locations are configured in the UI (no dedicated MCP tools today).

Set `stock` on a variation to track units available: a positive number caps orders at the remaining units, `0` marks it out of stock, and `null` means unlimited stock. `update_product` and `update_product_variation` only change the fields you pass, so a partial update never clears price, stock, visibility, or media; pass `stock: null` explicitly to restore unlimited stock.

**Custom line** (`unitPrice` = cents; optional `taxClassId` from `tax-class-list`):

```json
{
  "items": [
    {
      "type": "custom",
      "name": "On-site repair",
      "quantity": 1,
      "unitPrice": 8500,
      "taxClassId": "TAXCLASSHASH"
    }
  ]
}
```

### Customer

| Tool | Purpose |
| --- | --- |
| `list_products` | Browse catalog |
| `place_checkout_order` / `create_checkout_snapshot` / `quote_checkout_shipping_rates` | Checkout |
| `list_checkout_fulfillment_locations` | Pickup / location options |
| `pay_order` / `get_order` | Pay and inspect |
| `create_return` | Start a return (paid order, shipped/delivered items) |
| `list_subscriptions` / `show_subscription` / `cancel_subscription` / `resume_subscription` | Subscriptions |
| `list_addresses` / `store_address` | Addresses |
| `create_portal_session` | Customer portal (including subscription delivery management) |

Live schemas: `tools/list`. See [MCP](/protocols/mcp) and [SKILL.md](https://joai.ai/SKILL.md).

## Tips

- Install Shop before expecting commerce MCP tools
- Use custom lines for one-offs; catalog for repeatable sellables
- Prefer [contact find-or-create](/apps/contacts) — never duplicate buyers
- Pair Smart Links table QR with kiosk (`?table=` / `lid=`) — see [Smart Links](/apps/smart-links)

## Courses

Shop products can be linked to one or more [Courses](/apps/courses). A paid or confirmed order automatically creates a course enrollment for the buyer contact (or matched/created contact from the buyer email). Canceled or returned orders revoke enrollments sourced from that order; manual enrollments remain active. Linking happens in the course editor via **Linked Shop products** or `productIds` on the Courses API.

## Related

- [Native apps](/apps/)
- [Public surfaces](/apps/public-surfaces)
- [Kiosk](/kiosk)
- [Contacts](/apps/contacts)
- [Appointments](/apps/appointments)
- [Campaigns](/campaigns)
- [Smart Links](/apps/smart-links)
- [Courses](/apps/courses)
