# Kingsway tools

Two single-file tools. No build step, no dependencies.

| File | Who it is for |
|---|---|
| `cash-gap-calculator.html` | Public. Ungated lead tool for staffing agency owners. |
| `baseline-savings-ledger.html` | Internal. Captures the client baseline at discovery and evidences the saving at review. |

Both are built on the same tokens — `#181F24` paper, `#212A30` card, `#C9A961`
gold, Barlow Condensed over IBM Plex Sans — so they read as one system.

## Cash gap calculator

A single-file, ungated calculator for staffing agency owners. They enter worker
numbers, average weekly pay and client payment terms; it shows how much working
capital they are funding at any moment, and how much more they would need to add
another 50 workers.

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

The palette is sampled from kingswaypayroll.co.uk and set as custom properties in
the `.cgc { … }` rule at the top of the stylesheet:

| Token | Value | Where it comes from on the site |
|---|---|---|
| `--cgc-plane` | `#1A1F23` | main section background |
| `--cgc-surface` | `#22292F` | panel / card |
| `--cgc-band` | `#111419` | the near-black header band |
| `--cgc-gold` | `#C3AA6B` | "FRIDAY.", the hero button |
| `--cgc-gold-lift` | `#E1C478` | the header CTA, small labels |
| `--cgc-ink` | `#FFFFFF` | headings |
| `--cgc-ink-2` | `#A9AFB2` | body copy |

Two chart-only steps are derived rather than sampled: `--cgc-gold-deep` (`#8E7A44`),
the lower step of the same gold for the "funding today" bar, and `--cgc-dim`
(`#697386`), the de-emphasis grey on the timeline. Both were checked against the
card surface — the deep gold clears 3.5:1, and gold-vs-grey separates at ΔE 20.8
under simulated colour-blindness, so the two timeline segments never merge. If you
re-tune the gold, re-check those two.

### Type

`--cgc-font` and `--cgc-font-head` are set to a best guess at the site's families
(a grotesque for body, a condensed face for the heavy uppercase headings). **Set
these to the families the site actually loads** — once embedded, the webfonts are
already on the page and it will pick them up with no extra requests.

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

- **Book a call.** `CGC_CONFIG.bookACallUrl` points the button at your booking page
  and appends the visitor's figures as query parameters (`workers`, `weekly_pay`,
  `terms`, `gap_days`, `working_capital`), so the call opens with their numbers
  already on the screen. Set it to `""` to hide the button.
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

---

## Baseline & savings ledger

Internal onboarding tool. Records what the client was paying and how long it was
taking on the day we met them, then evidences the change at each review. Data stays
in the browser tab; Export writes a JSON client file, Import reopens it.

### A blank is not a zero

The "Where they are now" fields start empty, not at zero, and every figure that
depends on them — annual saving, hours given back, working capital freed, the
whole Now column and the review script — stays a dash until at least one of them
is filled in.

This matters because those fields previously defaulted to `0`, which the maths
could not tell apart from "genuinely costs nothing now". Filling in only the
baseline, exactly as Step 3 instructs, produced a headline reading **£55,673
annual saving — 100% of their baseline cost**, and generated a client-facing
script claiming it, before anything had changed. The true figure on the same
inputs, once the new arrangement had run, was £21,212.

### Two things left as they are

Worth a decision, but not changed:

- **Pay queries may double-count.** "Hours per week spent on payroll internally"
  plausibly already includes time spent handling pay queries, which are then
  costed again on their own line. If so, the baseline total is overstated. Either
  reword the hours question to exclude query handling, or drop the separate line.
- **Form labels are not associated with their inputs.** No `for`/`id` pairing, so
  clicking a label does not focus the field and screen readers do not announce it.
  Fine for internal use, worth fixing before it goes anywhere near a client.
