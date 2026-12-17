# Accounting

JoAi bookkeeping is a per-team double-entry journal. It is built to replace ProSaldo step by step, starting with revenue bookings from JoAi orders. Install the **Accounting** app under **Settings → Apps & integrations**. The page, API endpoints, and agent tools are only available while the app is installed on the team.

## Double-entry journal

Every booking is a journal entry with debit and credit lines. The sum of debits always equals the sum of credits. Final entries are immutable: they cannot be edited or deleted. To correct a booking, create a reversal entry; the reversal swaps every debit and credit and links back to the original.

VAT is stored on its own journal line, so one document can carry multiple tax rates.

## Cash vs accrual

Set the team setting `bookkeeping.method`:

- `cash` (default) — revenue is booked when payment is received. The invoice is the receipt; the booking date is the payment date.
- `accrual` — the invoice is booked to receivables on the invoice date. Payment clears the receivable later.

## Order revenue

Order revenue books itself. When an order becomes paid — confirmed, processing, shipped or delivered — JoAi books its invoice net and VAT to the ledger: in cash mode on the payment date, in accrual mode on the invoice date against receivables. The booking uses the order currency, tax breakdown, contact, and invoice date. Teams without the Accounting app are untouched.

Automatic bookings are tagged `automation` and are idempotent: an order keeps its first booking. A canceled or fully refunded order — the return flow marks it `returned` — is reversed automatically with a linked reversal entry, booked in the period of the cancellation. A partially refunded order stays booked at its full amount until you book a credit note for the refunded share.

You can still book a single order by hand, for example when a booking failed against a locked period.

## Rounding

VAT is taken exactly from the JoAi invoice tax breakdown, per rate and per document. When an order is converted to EUR or the converted bucket amounts do not add up to the document total by one cent, the difference is posted to the last revenue line. Debits and credits therefore always balance while the invoice VAT remains the source of truth.

## Bank accounts and statement import

Each bank account stores its IBAN, BIC, currency, provider, opening balance and the linked ledger account (for example `BA`). Imported bank lines are the source of truth for E/A bookings.

Supported statement formats:

- N26 CSV export
- CAMT.053 XML from most Austrian banks
- Generic CSV with a reusable column mapping saved on the bank account

Every import creates a bank import record with imported, skipped and duplicate counts. Re-importing the same file or overlapping date ranges is safe: rows are deduplicated by the bank's external ID, or by a stable hash plus occurrence index when the bank provides no ID.

Importing raw bank data never touches the ledger and does not need approval. Matching and booking bank lines are a later step.

## VAT summary

The VAT summary aggregates final bookings by tax code into Austrian UVA fields, including total turnover (`000`), 20% (`022`), input VAT (`060`), and reverse charge (`057`/`066`).

## Period locks

Lock a month or quarter to prevent new entries or reversals. A locked period rejects every booking whose booking date falls inside it.

## Assets and Anlagenverzeichnis

The **Assets** page under Accounting keeps the fixed asset register (Anlagenverzeichnis). Each asset belongs to a category — hardware, furniture, machinery, vehicles, software or low-value assets (GWG) — which provides the default useful life, depreciation method and ledger accounts. Accounts are snapshotted on the asset when it is created, so later config changes never rewrite history. Amounts are in cents and EUR.

An asset stores its acquisition date, cost, residual value, useful life, vendor and optional invoice document. Imported assets carry an opening book value, remaining useful life and a depreciation start date. An optional link to the acquisition journal entry shows whether the purchase is already booked; the asset register never books acquisitions itself.

### Depreciation (AfA)

Depreciation is straight-line and prorated by months; the acquisition month counts in full, following Austrian practice. Open **Depreciation run** for a fiscal year first: the preview lists one row per asset, the total and any blockers, for example a locked year or a missing ledger account. Nothing is written until you confirm.

Booking creates **one balanced journal entry per fiscal year** — debit the depreciation expense account (`AFA`) and credit each asset's asset account — dated 31 December. Booking the same year again is a no-op. If the year is already booked, reopen it: the entry is reversed with a linked reversal, the rows return to planned and the next booking creates a new run. A locked year cannot be booked or reopened.

Low-value assets (category `gwg`, method `none`) are listed in the register with a book value of 0 and are not included in depreciation runs. The GWG category is only accepted up to the configured threshold (default €1,000 net acquisition cost); v1 uses immediate write-off and does not offer the optional four-year spreading.

### Disposal

Dispose an asset from its detail page or with the agent. Preview first: the preview shows the final pro-rata depreciation, book value, VAT (when a standard or exempt tax code is passed), gain or loss and the proposed journal lines. **Proceeds are entered gross, including VAT**; the VAT is extracted from the proceeds using the selected tax code. Booking puts the final depreciation and the write-off in one entry and stops future depreciation. Sale proceeds need a bank or cash account. A disposal cannot be reversed.

### Asset register

The **Asset register** page shows the Anlagenspiegel (movements by category: opening cost, additions, disposals, closing cost, accumulated depreciation, year depreciation, closing book value) and the Anlagenverzeichnis per asset for a fiscal year. It is computed from booked depreciation and finalised only after the year's depreciation is booked. Reconciliation compares the register's closing book values with the ledger asset accounts and the year's booked depreciation with the depreciation expense account.

Export the register as CSV or print it to PDF. The CSV includes each asset's acquisition date, disposal date, useful life, residual value, acquisition cost, movements and closing book value for the Anlagenverzeichnis. To move from ProSaldo, import a CSV of your asset register (number, name, category, acquisition date, cost, useful life, opening book value, remaining useful life). Preview the rows first, deselect anything you do not want, and import the confirmed rows; duplicate numbers and invalid rows are skipped.

## Agent tools

Accounting tools are available to agents only when the Accounting app is installed on the team.

Read tools:

- `list_ledger_accounts`
- `list_tax_codes`
- `list_ledger_entries`
- `get_ledger_entry`
- `get_trial_balance`
- `get_vat_summary`
- `list_fixed_assets`
- `get_fixed_asset`
- `preview_depreciation_run`
- `preview_disposal`
- `get_asset_register`

Write actions run through approval-backed warps:

- `create_ledger_account`
- `create_ledger_entry`
- `create_ledger_revenue_entry_for_order`
- `reverse_ledger_entry`
- `lock_ledger_period`
- `create_fixed_asset`
- `update_fixed_asset`
- `book_depreciation_run`
- `dispose_fixed_asset`

Review the line preview before approving a booking. After approval the entry is final. For depreciation and disposals, always preview first; the preview and the booked result share one payload, and blockers (such as a locked year) disable booking.

## Related

- [Native apps](/apps/)
- [Billing & plans](/billing)
- [Shop](/apps/shop)
- [MCP](/protocols/mcp)
