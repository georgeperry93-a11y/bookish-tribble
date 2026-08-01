# Cash gap calculator

A single-file, ungated calculator for recruitment agency owners. They enter worker
numbers, average weekly pay and client payment terms; it shows how much working
capital they are funding at any moment, and how much more they would need to add
another 50 workers.

`cash-gap-calculator.html` — no build step, no dependencies, no external requests.

## Embedding it in an existing site

The file works as a standalone page as-is. To drop it into an existing template,
copy three things across:

1. the `<style>` block
2. the `<div class="cgc"> … </div>` markup
3. the `<script>` block

Everything is scoped under `.cgc`, so it will not collide with the host page's
styles, and the script exposes nothing global except `window.CashGapCalculator`.

## Configuration

### Colours

Edit the custom properties in the `.cgc { … }` rule at the top of the stylesheet.
The gold is a single-hue ordinal ramp — `--cgc-gold` for the number that matters,
`--cgc-gold-deep` as its lower step, `--cgc-dim` as the de-emphasis grey. All three
were checked for contrast against `--cgc-surface`; if you re-tune the gold, keep
the deep step at or above roughly 3:1 on your surface so the "funding today" bar
stays visible.

### CRM

Edit `CGC_CONFIG.crm` near the top of the script. Two options:

**HubSpot Forms API** — create a form in HubSpot and paste in the IDs:

```js
hubspot: { portalId: "12345678", formGuid: "0a1b2c3d-…" }
```

The form's internal property names must match the payload field names below.

**Your own endpoint** — receives a JSON `POST`:

```js
endpoint: "https://yoursite.co.uk/api/cash-gap-lead"
```

Leave both blank and the calculator still works in full; the lead payload is
logged to the console instead of being sent.

### Payload fields

Contact: `firstname`, `company`, `email`

Qualification data: `cg_workers`, `cg_avg_weekly_pay`, `cg_pay_frequency_days`,
`cg_payroll_delay_days`, `cg_invoice_freq_days`, `cg_invoice_delay_days`,
`cg_debtor_days`, `cg_oncost_pct`, `cg_margin_pct`

Results: `cg_gap_days`, `cg_working_capital`, `cg_weekly_payroll`,
`cg_sales_ledger`, `cg_extra_workers`, `cg_extra_funding`

Provenance: `cg_source_url`, `cg_submitted_at`

Note that only the optional email step writes to the CRM. The calculator itself is
ungated — no email, no gate — which is what makes it shareable between agency
owners.

## The model

Every pound of payroll cost is funded from the day it leaves the agency's account
to the day the client's money arrives. In steady state, the amount being funded at
any moment is the daily cost outlay multiplied by the length of that gap:

```
days to pay workers = payPeriod / 2 + payrollDelay
days to cash in     = invoicePeriod / 2 + invoiceDelay + clientTerms
cash gap            = days to cash in − days to pay workers

working capital     = (workers × weeklyPay × (1 + onCosts)) / 7 × cash gap
```

Both ends are measured from the day the work is actually done, which is what makes
the pay-frequency effect show up correctly — an agency on monthly payroll holds its
cash considerably longer than one paying weekly. The `/2` terms are there because
work is spread across the period, so the average pound of work sits at its midpoint.

The sales ledger figure is invoiced-but-unpaid work at charge value
(`daily cost ÷ (1 − margin) × debtor days`), which is what a funder would lend
against. The advance rate used in the illustration is `CGC_CONFIG.advanceRate`,
default 90%.

Defaults: 25% employment on-costs (employer NI, pension, holiday), 8% gross margin,
5 days payroll delay, 3 days invoicing delay, weekly pay and weekly invoicing. All
are user-adjustable under "Fine tuning".

Where the client pays before payroll leaves, the gap is negative; the tool switches
to a cash-positive reading rather than plotting a negative bar.

## Other behaviour

- **Shareable URLs.** Inputs are written to the query string as they change, so a
  copied link carries the numbers with it. The "Copy link to share" button does this.
- **Print.** "Print or save as PDF" uses the browser's print dialogue against an
  ink-friendly light stylesheet. The dark theme is not printed.
- **Accessibility.** Both charts have text alternatives, the full figures are in a
  table view, no meaning is carried by colour alone, and the tooltips are reachable
  by keyboard.

## Before it goes live

The output is an estimate, not advice. The page carries a disclaimer saying so, and
that we are an introducer giving no advice. **Have whoever handles compliance read
that wording before publishing** — a tool that outputs a number can look a lot like
advice, and the disclaimer is the thing standing between the two.

The privacy notice link points at `/privacy` by default; change `CGC_CONFIG.privacyUrl`
to wherever yours actually lives.
