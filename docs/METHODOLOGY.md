# Equity Analysis & Valuation Methodology

**Valuation Advisor** is designed around an institutional equity research principle: **valuation numbers are only as credible as the business economics, accounting integrity, and filing evidence behind them.** Rather than producing a black-box "fair value" score, the application builds a fully transparent, formula-linked financial model from official SEC filings (or audited PDF statements for private companies) and evaluates each company through independent, non-averaged valuation lenses.

---

## 1. Core Valuation Philosophy

1. **Never Silently Average Methods:** Discounted Cash Flow (DCF), Bottom-Up Revenue Drivers DCF, and Peer Multiples are presented **side by side** — each with its own **Bear / Base / Bull** scenarios and 12-month implied values. When methods diverge materially (e.g., more than ~30%), the software flags the gap and diagnoses *which assumptions separate them* rather than blending them away.
2. **One Transparent Lead Rating:** Only the primary method selected for the company's sector and evidence profile carries a `BUY / HOLD / SELL` rating and 12-month target. Secondary methods serve as explicit challenges and cross-checks.
3. **Full 3-Statement Consistency:** Every DCF projection flows through an integrated 3-statement model (Income Statement, Cash Flow Statement, and Balance Sheet) with live Excel formulas — ensuring capex drives PP&E and depreciation, working-capital days drive cash conversion, and debt/cash balances tie out across every forecast year.
4. **Evidence Before Extrapolation:** Operating assumptions are anchored on historical SEC actuals, year-to-date interim filings, segment disclosures, and (when AI review is enabled) filing quotes verified directly against source text.

---

## 2. How Valuation by Revenue Drivers Works

A common weakness of top-down DCF models is treating a multi-business company as a single blended growth rate. When a fast-growing, high-margin division (such as cloud infrastructure or enterprise software) expands inside a slower legacy business, the company's consolidated growth rate and operating margin naturally shift over time due to **business mix**.

Valuation Advisor models this directly through its **Revenue Drivers** engine:

### Step-by-Step Segment Build
1. **XBRL Segment Extraction:** Parses official SEC 10-K (and interim 10-Q) XBRL dimensional tables across up to three reporting axes: **Business Segments**, **Products & Services**, and **Geographies**.
2. **Automatic Hierarchy & Double-Count Filtering:** Detects and removes parent subtotal rows (so sub-segments are never double-counted) and resolves recast figures from the latest filing so historical series stay apples-to-apples.
3. **Primary Forecast Axis Selection:** Automatically selects the highest-coverage primary operating breakdown (typically Business Segments, falling back to Products/Services or Geography when appropriate).
4. **Per-Segment Growth & Margin Trajectories:**
   - Each reporting segment begins from a disciplined starting growth rate (balancing multi-year CAGR against latest-year momentum so one-off cyclical spikes or resegmentations do not distort the forecast) and fades toward long-term equilibrium using the company's stage profile.
   - Where interim year-to-date (YTD) segment actuals are available, Year 1 incorporates the already-reported months plus the implied run-rate for the remainder of the year.
   - Where segment operating income is disclosed, segment operating margins build consolidated operating profit (EBIT) directly alongside corporate/unallocated costs and acquired-intangible amortization.
5. **Reconciliation to Consolidated Revenue:** The residual between the sum of reported segments and consolidated revenue (`Other / eliminations`) preserves its base-year structural share so the bottom-up total ties cleanly to consolidated GAAP revenue:
   $$\text{Implied Total Revenue}_t = \sum_{i} \text{Segment Revenue}_{i,t} + \text{Other / Eliminations}_t$$
6. **Dedicated Bear / Base / Bull Valuation & Live Excel Link:**
   - Valuation Advisor computes a standalone **`DCF (Revenue Drivers)`** valuation across **Bear / Base / Bull** scenarios using the segment-summed revenue path paired with the headline margin, reinvestment, and WACC framework.
   - Inside the exported Excel workbook, flipping **`Scenarios` → `Scenario Switch`** to **`5` (Base live)**, **`6` (Bull)**, or **`7` (Bear)** drives the entire `Model` and `Valuation` tabs live from the `Revenue Drivers` sheet — editing any blue segment growth input recalculates consolidated revenue, EBIT, free cash flow, and DCF value per share in real time.

---

## 3. Identifying Drivers & Valuation Methods Across Industries

Different businesses create value through fundamentally different economic engines. A bank's deposits and loan book cannot be valued with an unlevered free-cash-flow DCF; a regulated utility's rate-base capex makes near-term FCF negative even while shareholder equity compounds steadily; and a semiconductor or commodity producer extrapolated from peak-cycle margins will overstate intrinsic value.

Valuation Advisor classifies companies using SEC industry codes (SIC), filing business descriptions, and segment labels across **25+ industry families**, mapping each business to its natural operating drivers and appropriate valuation framework:

### Sector Valuation Routing

| Sector Class | Primary Valuation Method | Why & Additional Cross-Checks |
|---|---|---|
| **General Operating Companies** (Tech, Software, Consumer, Industrials, Healthcare Services, Telecom, Retail) | **15-Year 3-Statement FCFF DCF** + **DCF (Revenue Drivers)** + **Peer Multiples** | Free cash flow to the firm captures growth, margin mix, reinvestment intensity, and return on invested capital. |
| **Banks, Broker-Dealers & Risk-Bearing Insurers** | **Excess-Return (Residual Income) Equity Model** + **Equity Multiples (`P/E`, `P/B`, `P/TBV`)** | The balance sheet *is* the operating business (loans, deposits, policy reserves), making capex, working capital, and enterprise value meaningless. Equity value equals common book equity plus the present value of returns above the cost of equity. |
| **Regulated Utilities** | **Excess-Return Equity Model** + **Peer Multiples (`P/E`)** | Regulators set allowed ROE on the rate base; heavy infrastructure capex is recovered in rates while keeping FCFF negative. |
| **Real Estate Investment Trusts (REITs)** | **P/FFO & Equity/NAV Cross-Checks** alongside DCF | Accounting property depreciation overstates economic wear, so Funds From Operations (FFO) and cap-rate economics are surfaced directly. |
| **Cyclicals** (Semiconductors, Autos, Steel, Airlines, Chemicals) | **FCFF DCF** + **Mid-Cycle Normalized Margin Cross-Check** | Highlights how much of today's valuation depends on above-cycle peak margins versus through-the-cycle medians. |
| **Oil & Gas / Mining** | **DCF with Cyclical Caution & Commodity/Reserve Context** | Flags commodity-price sensitivity and finite reserve depletion risks prominently on the summary and report. |
| **Pre-Profit Biotech / Early-Stage** | **Caution Flag + Pipeline / Optionality Framing** | Flags when reported losses cannot support a standard cash-flow extrapolation and surfaces optionality / sum-of-the-parts analysis on request. |

### Industry Operating Driver Framework (25+ Families)

When identifying business drivers from SEC filings and segment tables, Valuation Advisor maps each segment or company to industry-specific unit economics:

| Industry Family | Primary Revenue Drivers | Key Operating & Health KPIs |
|---|---|---|
| **Cloud Infrastructure** | Consumption volume × Price per unit | Remaining performance obligations (backlog), data-center capex & capacity |
| **Enterprise Software (SaaS)** | Paid seats × Revenue per seat | Net dollar retention, ARR, R&D and sales efficiency |
| **Digital Advertising** | Impressions / paid clicks × Price per impression | User engagement, ad load, traffic acquisition costs |
| **Semiconductors** | Units shipped × Blended ASP | Inventory days, fab utilization, foundry/supply commitments |
| **Marketplaces & Payments** | GMV / Payment volume × Take rate | Order frequency, active merchants, transaction count |
| **E-Commerce & Subscriptions** | Active buyers / subscribers × Frequency / ARPU | Retention, churn, customer acquisition cost, fulfillment leverage |
| **Consumer Electronics** | Unit shipments × ASP | Installed base, replacement cycle, attach rate of services |
| **Retail & Restaurants** | Store / location count × Sales per store (or traffic × ticket) | Comparable-store sales, lease obligations, franchise mix |
| **Consumer Packaged Goods** | Unit volume × Net realized price (price/mix) | Input cost inflation, gross margin stability, brand reinvestment |
| **Aerospace & Defense** | Contract backlog × Conversion rate | Book-to-bill ratio, program margins, working capital advances |
| **Industrials & Automotive** | Production capacity / deliveries × Utilization × Price/ASP | Order intake, operating leverage, capital intensity |
| **Airlines & Hotels** | Available seat miles / room nights × Load factor / occupancy × Yield / RevPAR | Fuel or labor cost per unit, fleet/property capex |
| **Telecom** | Subscribers × ARPU | Churn, spectrum & network capex intensity |
| **Banking & Brokerage** | Average earning assets × Net interest margin (or volume × fee yield) | Credit loss provisions, CET1 capital, efficiency ratio, ROE |
| **Insurance** | Policies in force × Premium per policy | Combined ratio (loss + expense ratio), investment float yield |
| **Asset Management** | Average AUM × Fee rate | Net inflows/outflows, market appreciation, operating margin |
| **Pharma & Biotech** | Treated patients × Net realized drug price | Patent cliff timing, clinical trial phase & approval probability |
| **Healthcare Services** | Patient volume × Reimbursement rate | Medical loss ratio / labor cost ratio |
| **Oil, Gas & Mining** | Production volume / ore throughput × Realized commodity price (× grade/recovery) | Lifting / cash cost per unit, proved reserves, reserve life |
| **Utilities & Real Estate** | Rate base × Allowed ROE / Rentable area × Occupancy × Rent per unit | Capital recovery rate, capitalization rate, AFFO payout |

---

## 4. Accounting Integrity, Cash Flows & Discounting

Before running a single valuation formula, the engine enforces several institutional safeguards:

- **Automatic Historical EBIT Reconciliation:** Compares standardized `Revenue − COGS − Operating Expenses` against SEC-reported `Operating Income`. Any discrepancy (such as separately disclosed restructuring, R&D classification, or other operating income) is reconciled and logged explicitly on the **`Checks`** tab.
- **Partial First-Year & Interim Balance-Sheet Alignment:** Valuations performed mid-year use the **latest quarterly balance sheet** (cash, debt, diluted shares, non-operating investments) and discount only the **remaining fraction of Year 1 cash flows** after the balance-sheet date — preventing double-counting of cash already earned and sitting on the balance sheet.
- **Full Non-Operating Equity Bridge:** Moves cleanly from Enterprise Value to Equity Value:
  $$\text{Equity Value} = \text{Enterprise Value} + \text{Cash \& Marketable Securities} - \text{Total Debt} + \text{Signed Non-Operating Adjustments}$$
  including equity-method investments, preferred stock, minority interest, pension deficits, and dilutive securities where disclosed.
- **Cost of Capital (CAPM WACC):** Uses live 10-year US Treasury yields (30-day average), implied S&P 500 equity risk premium, Blume-adjusted regression beta cross-checked against unlevered/relevered peer bottom-up beta, and market-capitalization weights.
- **Terminal Value Discipline:** Applies a fading **H-model** terminal value (normalizing terminal capex toward sustainable reinvestment and verifying terminal ROIC vs. WACC) and reports a dedicated **Terminal Economics** cross-check alongside a **5×5 WACC × Terminal Growth** sensitivity grid.

---

## 5. Bear / Base / Bull Calibration, Reverse DCF & Peer Multiples

### Operating Bear / Base / Bull Scenarios
- **Bear** and **Bull** cases isolate **operating business outcomes** (revenue growth, operating margins, and reinvestment intensity) at calibrated lower and upper bounds derived from historical volatility, filing evidence, and consensus ranges.
- **WACC and terminal growth are held fixed at Base** inside the operating Bear/Bull cases so discount-rate convexity is never double-counted; discount-rate sensitivity lives transparently in its own `WACC × Terminal Growth` matrix.

### Reverse DCF (Market-Implied Expectations)
- Solves for the revenue growth and operating margin required to justify the current market share price — verified directly against the **complete 3-statement financial model** (including partial first-year cash flows and equity bridge adjustments) rather than a shortcut formula.
- Produces a full **Growth × Operating Margin** grid highlighting every combination that meets or exceeds today's market price.

### Evidence-Chosen Peer Multiples
- Selects comparable peers either via AI business-model matching (optional) or SEC industry code and revenue scale, plus any user-specified tickers.
- Evaluates trailing and forward multiples (`EV/Revenue`, `EV/EBITDA`, `EV/EBIT`, `P/E`, `P/B`, `P/FCF`, `Forward EV/Revenue`, `Forward P/E`, and `P/FFO` for REITs), excluding distorted or negative-metric methods automatically.
- Constructs **Bear / Base / Bull** peer valuations by positioning the target against weaker peers, its own fundamental rank, and stronger peers on growth, margin, and return metrics — and applies segment-level sum-of-the-parts multiples for multi-business companies when supported.

---

## 6. Evidence-Gated AI Research Assistant (Optional BYOK)

When a user supplies their own OpenAI-compatible LLM API key and ticks **AI analyst**, the AI acts as a **structured, code-audited research analyst**:

1. **Filing-Grounded Review:** Reads extracted 10-K/10-Q MD&A, risk factors, segment notes, earnings releases, and optional user-uploaded Investor Relations PDFs to propose forward segment growth, margin, capex, tax, and WACC adjustments.
2. **Hard Code Guardrails:** Every AI-proposed number is checked by deterministic code:
   - Quotes cited by the AI are verified verbatim against the filing text (`[quote verified]`).
   - Unquoted aggressive assumptions are capped to historical and consensus evidence bands.
   - Year 1 growth, margins, and capex must fit actual year-to-date reported results.
3. **Blind Self-Check:** A second pass reviews the resulting DCF diagnostics, ROIC on new capital, terminal value share, and peer divergence without seeing the first pass's prose arguments, confirming or revising assumptions.
4. **Dual-Class Consistency & Transparent Fallbacks:** Dual-class share tickers sharing the same SEC CIK (e.g., `GOOG` / `GOOGL`) reuse the same-day cached AI review automatically. If an AI provider fails or hits a rate limit, the app displays a **prominent warning banner** making it unmistakable that mechanical code-only inputs are shown instead.
5. **Readiness & Publication Gate:** Every valuation receives an objective QA status (`decision-ready`, `screen-grade`, or `draft`) based on data completeness, accounting reconciliation, scale plausibility, and AI check completion.
