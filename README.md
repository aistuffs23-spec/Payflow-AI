# PayFlow AI — Payment Intelligence & Optimization Workbench

A fully self-contained, single-file payment analytics platform for merchants, fintech teams, and payment operators. Upload your transaction data, analyze your full payment economics, simulate optimization scenarios, and get AI-powered recommendations — all in the browser, no backend required.

---

## What It Does

Most merchants and payment teams know their effective fee rate is "somewhere around 2–3%" but cannot answer:

- Which card types are driving the most interchange cost?
- What is my actual authorization success rate, and why are payments declining?
- How much are refunds and chargebacks *really* costing (including irrecoverable fees)?
- What happens to my P&L if I shift 15% of credit volume to debit?
- Is Stripe costing more than Adyen for my specific transaction mix?
- Which countries, categories, or customer segments are my biggest margin leaks?

PayFlow AI answers all of these — from your own data, with deterministic calculations and optional LLM-powered explanations.

---

## Quick Start

1. **Open `payment-optimizer.html`** in any modern browser (Chrome, Firefox, Safari, Edge)
2. The tool loads automatically with a **15,000-row demo dataset** (Full Year 2025, GlobalMerch Inc.) so every feature works immediately
3. Navigate the seven tabs to explore your payment economics
4. To use your own data: go to **Import Data** → upload a CSV or XLSX file

No installation. No server. No API key required for core functionality.

---

## Features

### 7 Tabs — Full Payment Intelligence Workflow

#### 1. Overview — Payment Economics Dashboard
High-level KPIs updated in real time from your dataset:

| KPI | Description |
|---|---|
| Total Volume | GMV of all approved transactions |
| Total Fees | Interchange + network + gateway combined |
| Effective Fee % | Total fees as a percentage of GMV |
| Auth Success Rate | Approved / total payment attempts |
| Average Order Value | Volume / approved transactions |
| Decline Rate | Declined / total attempts |
| Refund Losses | Irrecoverable fees on refunded transactions |
| Chargeback Losses | Full transaction + fees + dispute costs |

Three additional bar-chart panels show: **Decline Reason Breakdown**, **Gateway Auth Rate Comparison** (colour-coded green/amber/red), and **Payment Method Mix**.

---

#### 2. Import Data — Upload Your Transactions
- **CSV and XLSX** both supported, up to 20,000+ rows
- **Auto-column detection** — 26 field names recognised automatically
- **Manual mapping UI** — override any auto-detected mapping
- **Chunked processing** — 2,000 rows per async chunk, no UI freeze
- **Data preview** — first 5 rows shown before processing
- **Built-in sample dataset** — click *⚡ Load Sample Dataset (15k rows)* to instantly load a comprehensive demo
- **Download sample** — export the demo dataset as XLSX or CSV with all 26 fields

Supports messy headers, missing optional columns, and mixed TRUE/FALSE/1/0/yes/no boolean formats.

---

#### 3. Configure Fees — No JSON Required
Edit all fee assumptions through tables and form fields:

**Card Type Interchange Rates** — 22 card products pre-configured to 2025 industry standards:
- Visa Debit (Reg. E): **0.05%** (Durbin-regulated)
- Visa Credit (Rewards): **1.65%**
- Amex (Corporate): **2.89%** (highest in market)
- ACH (Debit Pull): **0.25%**

**Network Assessment Fees** — published Visa/MC/Amex schedule rates:
- Visa Base II: 0.14% + $0.0195/txn
- Mastercard Assessment: 0.13% + $0.025/txn

**Gateway / Processor IC+ Markup** — above interchange and network:
- Stripe: 0.30% + $0.30
- Adyen: 0.12% + $0.13
- Checkout.com: 0.15% + $0.15

**Global Assumptions**: cross-border fee %, FX fee %, refund processing fee, chargeback fee, investigation cost, merchant currency, merchant country.

All changes take effect immediately on clicking **Save & Recalculate**.

---

#### 4. Analysis — Deep Cost Breakdown
Sortable tables (click any column header to sort ascending/descending) and doughnut charts:

- **By Card Type** — volume, fees, effective rate, transaction count
- **By Gateway** — full comparison table: eff. fee %, auth rate, refund rate, chargeback rate, avg auth latency, avg settlement days
- **By Network** — Visa/MC/Amex/Discover/ACH fee split
- **By Country** — fees, effective rate, cross-border transaction count by issuer country
- **By Merchant Category** — all 12 categories ranked by cost
- **Decline Reason Breakdown** — bar chart with counts and percentages
- **Refund & Chargeback Analysis** — rates, volumes, and total losses

Effective rate % is colour-coded: green (< 2%), amber (2–3%), red (> 3%).

---

#### 5. Simulator — Scenario Modelling
Four built-in scenarios with real savings estimates computed from actual transaction data:

| Scenario | What It Models |
|---|---|
| **Shift Card Mix** | Move X% of credit volume to debit + Y% to ACH. Savings based on actual interchange rate differential across your real transactions |
| **Reroute Gateway** | Move X% of traffic from Gateway A to Gateway B. Savings computed transaction-by-transaction from actual gateway fee components |
| **Reduce Refunds** | Model impact of reducing refund rate by X%. Applied to actual refund loss figures |
| **Reduce Chargebacks** | Model impact of reducing chargeback rate by X%. Applied to actual chargeback loss figures |

Each scenario shows: new total fees, new effective fee %, estimated savings (with ▲/▼ delta), transactions moved, volume rerouted.

**Gateway rerouting note:** Savings are computed from the actual gateway fee component on each individual transaction being moved — not an approximation from average rates. This is why a Checkout.com → Adyen rerouting correctly shows real savings despite small rate differences when applied to high volume.

---

#### 6. AI Copilot — Natural Language Analysis

Two operating modes:

**⚡ Local Mode** (no API key needed)
- Deterministic rule-based responses grounded in your computed summaries
- Instant, no network calls
- Covers 15+ question patterns

**🔌 LLM Mode** (paste your API key)
- Supported providers: **Anthropic Claude**, **OpenAI GPT-4**, **Google Gemini**
- Your full payment data summary is injected as system context
- Every answer references actual numbers from your dataset
- Graceful fallback to local mode if the API call fails

**Available models:**

| Provider | Models |
|---|---|
| Anthropic | Claude Sonnet 4.5, Claude Opus 4.5, Claude Haiku 4.5 |
| OpenAI | GPT-4o, GPT-4o Mini, GPT-4 Turbo |
| Google | Gemini 1.5 Pro, Gemini 1.5 Flash |

**Example questions the copilot handles:**
- *"Which card types cost the most?"*
- *"What is my authorization success rate?"*
- *"Why are payments being declined?"*
- *"Which segment causes the most chargebacks?"*
- *"How can I reduce payment costs by 5%?"*
- *"Which gateway has the highest fees?"*
- *"Should I switch to Adyen from Stripe?"*
- *"Which countries have the highest effective rates?"*

API keys are stored in browser memory only — never persisted to disk or sent anywhere except the provider's official API endpoint.

---

#### 7. Agent Workflows — One-Click Automated Analyses
Six pre-built intelligence workflows. When an LLM API key is configured, each workflow sends the full analysis to the LLM for deeper narrative. Otherwise, the local deterministic engine runs the analysis.

| Workflow | What It Produces |
|---|---|
| **Find Margin Leaks** | Top 6 cost segments ranked by total loss: card types, gateways, categories |
| **Reduce Fees by Target %** | Three ranked scenarios (card mix, routing, disputes) with real dollar estimates |
| **Refund Hotspot Detection** | Top card types, categories, and gateways by refund count and rate |
| **Chargeback Hotspot Detection** | CB breakdown by category, card type, and transaction size bucket |
| **Routing Optimization** | Gateway comparison sorted by effective rate with recommended rerouting and local acquiring opportunities |
| **Full Economics Summary** | Complete P&L view of payment costs: volume, fee breakdown, disputes, total cost % of GMV, top 3 opportunities |

---

## Built-in Demo Dataset

The tool ships with a **15,000-transaction synthetic dataset** (GlobalMerch Inc., Full Year 2025) that auto-loads on page open. It is designed to demonstrate every feature and simulator scenario at full potential.

**Distribution matches real industry benchmarks:**

| Dimension | Distribution |
|---|---|
| Card brands | Visa 45% · Mastercard 35% · Amex 15% · Discover 3% · ACH 2% |
| Gateways | Stripe 50% · Adyen 40% · Checkout.com 10% |
| Payment methods | Card CNP 55% · Card CP 15% · ACH 10% · Apple Pay 9% · Google Pay 6% · BNPL 5% |
| Authorization rate | ~94% approved · ~6% declined |
| Decline reasons | Insufficient funds 40% · Issuer decline 30% · Fraud suspected 15% · Auth failure 10% · Other 5% |
| Refund rate | ~4–5% of approved transactions |
| Chargeback rate | ~0.4% of approved transactions |
| Geography | 21 countries · US 32% · GB 11% · DE 7% · CA 6% · AU 5% · FR 5% · SG/AE 4% each · IN/BR 3% each + 11 others |
| Seasonality | Q4 peak (1.55×), January dip (0.72×), realistic monthly curve |

**Regional modifiers for realistic hotspot detection:**
- LATAM: 1.4× chargeback multiplier (higher fraud exposure)
- EU Fashion: 1.3× refund rate (liberal return policies)
- Asia-Pacific Gaming: 1.2× chargeback rate

**Dataset fields (26 columns):**

```
transaction_id   order_id          customer_id        date
amount           currency          payment_method     card_type
card_brand       network           gateway            acquirer
issuer_country   merchant_country  cross_border       fx_applied
authorization_status  decline_reason   captured       refund
chargeback       fee_paid          merchant_category  customer_segment
auth_latency_ms  settlement_days
```

---

## Uploading Your Own Data

The importer accepts **CSV** and **XLSX** files. Minimum required columns: `amount`, `gateway` or `card_type`. Everything else enhances the analysis.

**Auto-detected column names** (any variation works):

| PayFlow Field | Recognised as |
|---|---|
| `transaction_id` | transaction_id, txn_id, id, trans_id |
| `amount` | amount, transaction_amount, total, value, amt |
| `gateway` | gateway, processor, acquirer, payment_gateway |
| `card_type` | card_type, card, card_brand, payment_type |
| `authorization_status` | authorization_status, auth_status, status, captured |
| `decline_reason` | decline_reason, decline_code, failure_reason |
| `cross_border` | cross_border, is_cross_border, international |
| `auth_latency_ms` | auth_latency_ms, latency, response_time_ms |

Boolean fields accept: `TRUE/FALSE`, `true/false`, `1/0`, `yes/no`.

The **fee engine** works in two modes:
- If `fee_paid` is present: uses actual fees for observed analysis
- If `fee_paid` is absent: computes fees from the configured rate tables in the Fees tab

---

## Fee Calculation Model

```
Processing Fee =
    Interchange Fee          (card type × amount)
  + Network Assessment Fee   (network % × amount + fixed/txn)
  + Gateway IC+ Markup       (gateway % × amount + fixed/txn)
  + Cross-Border Fee         (0.60% if cross_border = TRUE)
  + FX Conversion Fee        (1.00% if fx_applied = TRUE)

Refund Cost =
    Original Processing Fee
  + Refund Processing Fee    ($0.50 default, configurable)

Chargeback Cost =
    Transaction Amount
  + Original Processing Fee
  + Chargeback Fee           ($25.00 default, configurable)
  + Investigation Cost       ($15.00 default, configurable)
```

All parameters are configurable in the **Configure Fees** tab. Changes apply retroactively to the full dataset on save.

---

## Exporting Data

From the Import Data tab:

- **⬇ Sample XLSX** — exports the full 15k demo dataset as a 3-sheet Excel workbook:
  - *Transactions* — all 26 columns with auto-filter
  - *Analytics Summary* — pre-computed breakdown by gateway, card, country, category
  - *Field Dictionary* — documentation for every column
- **⬇ Sample CSV** — same dataset as flat CSV, all 26 columns

Both formats export the **complete dataset** (no row limit).

---

## Technical Details

| Attribute | Detail |
|---|---|
| Architecture | Single HTML file — no build step, no dependencies to install |
| Runtime | Browser only — no server, no backend, no data leaves your machine |
| File size | ~170 KB |
| Chart library | Chart.js 4.4.0 (CDN) |
| Excel library | SheetJS 0.18.5 (CDN) |
| Fonts | Space Mono, DM Sans, Syne (Google Fonts) |
| Max dataset size | Tested to 20,000 rows without freezing (chunked async processing) |
| Browser support | Chrome 90+, Firefox 88+, Safari 14+, Edge 90+ |
| Data privacy | All processing is local. No data is transmitted anywhere (except LLM API calls if you configure one) |

---

## Industry Benchmarks Used

| Metric | Benchmark | Source |
|---|---|---|
| Effective fee rate (cards, US) | 1.5–3.5% | Published interchange schedules |
| Visa regulated debit (Durbin) | 0.05% + $0.21 | Durbin Amendment cap |
| Amex OptBlue (corporate) | 2.89% | Amex published rates |
| Cross-border assessment | 0.60% | Visa/MC international service assessment |
| FX conversion spread | 1.00% | Typical acquirer FX markup |
| Authorization rate (global CNP) | ~94% | Industry average for card-not-present |
| Chargeback monitoring threshold | 0.9% | Visa Dispute Monitoring Program |
| Refund rate (eCommerce) | 1–3% | Industry average; Fashion up to 30% |
| Gateway IC+ markup (Stripe) | 0.30% + $0.30 | Published/negotiated mid-market rate |
| Gateway IC+ markup (Adyen) | 0.12% + $0.13 | Enterprise pricing > $10M GMV |
| ACH interchange equivalent | 0.25% | Nacha operator fee |

---

## Who This Is For

**Multi-gateway merchants** processing $5M–$500M annually who want to understand their cross-gateway economics in one view rather than reconciling three separate processor dashboards.

**SaaS companies** with a mix of credit cards, corporate cards, ACH, and international payments — where the difference between card types and rails can represent hundreds of thousands of dollars annually at scale.

**Fintech and payments teams** who need to model routing decisions, present business cases for gateway changes, or benchmark their effective rate against industry standards.

**Finance and treasury teams** who receive a single "payment processing fees" line item and need to decompose it into interchange, network, gateway, cross-border, and dispute components.

**Anyone negotiating with Stripe or Adyen** — this tool gives you the exact data you need to walk into a negotiation knowing your volume, transaction mix, effective rate, and how much you'd save at their competitor's rates.

---

## Limitations and Disclaimers

- Interchange rates are representative of common card products. Visa and Mastercard each publish hundreds of rate categories — actual rates depend on MCC code, card BIN, authorization type, and settlement timing. This tool is for directional analysis, not billing reconciliation.
- The Durbin Amendment (US regulated debit) has a fixed component ($0.21/txn) not fully reflected in the percentage-only display. For small transaction sizes, regulated debit can be more expensive per dollar than credit.
- Amex interchange applies to OptBlue program merchants. Direct Amex agreements are negotiated differently.
- This tool does not constitute financial, legal, or payments advisory services. Validate any material decisions against your actual processor statements.

---

## License

MIT — use freely, modify as needed, no attribution required.

---

*Built with Chart.js · SheetJS · Google Fonts · Anthropic / OpenAI / Google AI APIs (optional)*
