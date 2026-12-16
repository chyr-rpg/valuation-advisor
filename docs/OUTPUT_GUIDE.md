# Outputs Guide — Desktop App, Excel Workbook & Word Report

Every run in **Valuation Advisor** produces synchronized outputs across three formats so you can inspect high-level conclusions quickly, audit or customize every cell in Excel, and share an institutional-style research memo in Word.

---

## 1. Desktop Application Result View & Live Sandbox

When a valuation finishes, the desktop app displays:

- **Sidebar Summary Card:** Shows the ticker, market price, Base value for each active approach (`DCF`, `RevDrv` for Revenue Drivers DCF, and `Mult` for Peer Multiples), the lead rating (`BUY / HOLD / SELL`), and an explicit `[AI fallback]` tag if an optional AI step did not complete.
- **Main Bear / Base / Bull Table:** Displays all three valuation approaches side by side — **DCF (AI-reviewed inputs or code)**, **DCF (Revenue Drivers)**, and **Multiples (peers)** — each with Bear, Base, Bull per-share values, `% vs market price`, 12-month implied targets/values, and a driver assumptions breakdown (`final-year revenue`, `year-1 & years 3-5 growth`, `long-run margin`, `capex`, `WACC`, `terminal growth`).
- **Three Detail Columns:**
  1. *DCF by Horizon (5 / 10 / 15 years)* + Historical Data Check reconciliation counts
  2. *Multiples by Method* (Bear / Base / Bull per multiple and peer list)
  3. *AI Review of DCF Inputs* (every accepted or rejected input change with reason)
- **Diagnostic Sections:** Readiness QA checks, sector fit notes, TTM update summary, Reverse DCF market-implied summary, and analytical comparison modules.
- **Interactive `Adjust inputs` Window:** Click **Adjust inputs** on any completed listed-company run to tweak growth stages, margins, capex, WACC components, terminal growth, or included peers — recalculating **DCF**, **DCF (Revenue Drivers)**, and **Multiples** live without re-downloading filings or making new AI calls. You can also import edits directly from an Excel workbook (**Load inputs from workbook...**) and export a new adjusted `.xlsx`.

---

## 2. Live-Formula Excel Workbook (`<TICKER>_model.xlsx`)

Every workbook contains real, live Excel formulas (never hardcoded outputs) and is recalculated cleanly so values are immediately readable.

### Core Model & Valuation Tabs

| Tab | What It Contains | How Analysts Use It |
|---|---|---|
| **`Valuation Summary`** | Readiness QA status; Bear / Base / Bull table for **DCF**, **DCF (Revenue Drivers)**, and **Multiples (peers)**; live 12-month targets & rating; driver assumptions and filing evidence; cross-checks (code inputs, Street consensus, mid-cycle); Football Field table & chart. | Start here for the executive valuation picture. The DCF base, target, and rating update live when you edit the `Inputs` tab. |
| **`Inputs`** | One-stop editable control panel (yellow cells) pre-filled with the active forecast inputs alongside the code's own reference inputs, edit-status flags (`as produced` / `EDITED`), live WACC, and live DCF value per share. | Edit any yellow cell in Excel to stress-test growth, margins, capex, beta, tax rate, or terminal growth and watch the DCF recalculate instantly. |
| **`Assumptions`** | Full historical derivation formulas (growth, COGS %, OpEx %, Capex %, AR/Inventory/AP days), Base Case fade schedule, WACC/CAPM inputs, and the live **Active** rows (`=CHOOSE(Scenario Switch, ...)`) that drive the `Model` tab. | Audit exactly how historical actuals translate into forward drivers. |
| **`Scenarios`** | Holds the master **`Scenario Switch`** cell plus all operating scenario paths (`1–7`). | Flip one cell to drive the entire `Model` and `Valuation` tabs across scenarios (see Switch table below). |
| **`Model`** | Full 3-statement financial model across historical + 15 forecast years: Revenue schedule, Cost schedule, PP&E / Capex / D&A, Amortization, Working Capital, Debt & Interest, Income Statement, Cash Flow Statement, Balance Sheet (with balance check), and Ratio Analysis. | Trace every dollar from segment/company revenue to EBIT, Net Income, FCFF, and ending cash/debt. |
| **`Revenue Drivers`** | Historical and forecast revenue, growth, mix %, and operating income/margin by Business Segment, Product/Service, and Geography; `Members' revenue (sum)` + `Other / eliminations` = `Total revenue`; segment EBIT build; and a live **`DCF VALUATION ON REVENUE DRIVERS`** Bear/Base/Bull summary block. | Inspect segment mix shifts or edit blue segment growth/margin cells to see bottom-up impacts. |
| **`Valuation`** | WACC/CAPM build-up, unlevered FCFF schedule, mid-year & partial-year discount factors, H-model terminal value, multi-horizon comparison (`5 / 10 / 15 years`), cash/debt/non-operating equity bridge, and fair value per share. | Audit every component of Enterprise Value and Equity Value per share. |
| **`Bank Valuation`** *(banks, brokers, insurers, utilities)* | Excess-return (residual income) equity valuation model projecting book equity, ROE vs. cost of equity, payout ratio, and terminal excess-return value. | Replaces FCFF DCF for balance-sheet and regulated-rate-base sectors. |
| **`Multiples`** | Peer metric table, 25th/median/75th percentile multiples, target TTM & forward consensus metrics, implied per-share values by method, and a Peer Football Field chart. | Compare market relative pricing against intrinsic DCF value. |
| **`Market-Implied`** | Reverse DCF Growth × Operating Margin value grid and solved growth/margin required to match the current share price, alongside Street consensus estimates. | See exactly what expectations are priced into the stock today. |
| **`Sensitivity`** | Business-driver shocks (`-40%` to `+40%` on Revenue, Net Income, and FCF) plus the 5×5 **WACC × Terminal Growth** valuation matrix. | Quantify sensitivity to operating execution vs. discount-rate shifts. |
| **`Financial Analysis` & `Business Analysis`** | 5-year historical ratio panel vs. peer medians (DuPont decomposition, profitability, returns, liquidity, leverage), Earnings Quality scores (Beneish, Piotroski, Sloan accruals), Capital Allocation breakdown, and filing-sourced moat/industry analysis. | Fundamental quality check independent of valuation multiples. |
| **`Checks`** | Full QA check table (`PASS` / `REVIEW` / `FAIL`), historical EBIT-vs-reported reconciliation, balance-sheet checks, and input provenance ledger. | Verify accounting integrity and audit readiness before relying on outputs. |

### Live Excel Scenario Switch (`Scenarios` Tab)

Change a single cell (**`Scenario Switch`** on the `Scenarios` tab) to recalculate the entire `Model` and `Valuation` tabs live:

| Switch | Scenario Loaded Into `Model` & `Valuation` |
|---:|---|
| **`1`** | Mechanical code Base Case |
| **`2`** | Headline DCF Bull Case operating path |
| **`3`** | Headline DCF Bear Case operating path |
| **`4`** | **`Inputs` tab** *(default on open — AI-reviewed or editable analyst inputs)* |
| **`5`** | **`Revenue Drivers` Base (live)** — references `Revenue Drivers` `Implied total revenue growth` by live Excel formula (`Model` Total Revenue ties 1:1 to summed segment revenue) |
| **`6`** | **`Revenue Drivers` Bull** operating path |
| **`7`** | **`Revenue Drivers` Bear** operating path |

### Extended Analytical & Research Tabs
Workbooks also include read-only research and audit tabs for deeper institutional review — covering **Filing Evidence** (direct SEC filing provenance), **Disclosure Analysis**, **Industry Review**, **Operating Economics & Cycle**, **Accounting Review**, **Revenue Outlook**, **Cost Structure**, **Reinvestment & Cash**, **Competitive Fade**, **Financing & WACC**, **Terminal Economics**, **Specialist Valuation**, **Coherent Scenarios**, **Conditional Distributions** *(labelled exploratory)*, **Reverse DCF**, **Workbench**, and **Report & Monitoring**.

---

## 3. Institutional Word Research Report (`<TICKER>_report.docx`)

Tick **Analyst report (Word)** to generate an initiation-of-coverage research memo combining code-generated tables/charts with evidence-checked prose:

- **Page 1 — The Decision Page:** Lead rating (`BUY / HOLD / SELL`), 12-month target, share price, upside, expected total return, risk grade; valuation comparison table (**DCF**, **DCF (Revenue Drivers)**, **Peer multiples**, plus downturn stress / mid-cycle cross-checks); key market data; 12-month share price vs. index chart; and Key Financials (last actual + 2 forecast years vs. consensus).
- **Sections 1–7 — The Investment Argument:**
  1. *Investment View* (rating, three business-grounded thesis pillars, principal risk)
  2. *What the Market Is Missing* (model vs. consensus & price-implied expectations)
  3. *Business and Segment Economics* (revenue engine, segment table & stacked chart, industry forces, moat)
  4. *Forecast and Earnings Bridge* (revenue → EBIT → net income → GAAP vs. Normalized EPS → FCFF, plus segment profit bridge)
  5. *Valuation* (DCF assumptions, **DCF (Revenue Drivers) assumptions**, WACC × terminal growth matrix, driver sensitivity, Football Field chart, and peer multiples challenge)
  6. *Scenarios and Catalysts* (Bear / Base / Bull values across all methods, business stories, upcoming catalysts)
  7. *Key Risks and Conclusion*
- **Appendices A1–A10 — Reproduce & Challenge:** DCF build-up & 12-month forward DCF bridge, detailed scenario assumptions & verified quotes, AI input-change audit table, Reverse DCF grid, 5-year historical ratio panel & earnings quality scores, peer benchmarking & moat scorecard, Street view, optional Sum-of-the-Parts, QA readiness report, and rating definitions/disclosures.
- **Draft Protection:** If a material check fails or AI narrative generation is incomplete, the report is automatically saved with a **`_DRAFT`** suffix and a red `DRAFT -- NOT FOR CIRCULATION` banner on Page 1.

---

## 4. Private Company Mode (PDF Financial Statements)

Switch the desktop app to **Private company (PDF reports)** to upload audited annual financial statement PDFs:
- Extracts Income Statement, Balance Sheet, and Cash Flow figures directly from the PDFs, verifies every number against its source page, and checks internal accounting identities before building the model.
- Uses user-selected listed peers to derive bottom-up industry beta and comparable multiples, with optional **Size Premium** and **Marketability Discount (DLOM)** controls.
- Outputs whole-company equity value in a live-formula Excel workbook with a dedicated **`PDF Extraction`** audit tab.
