# Changelog

## v0.9.7rc3 (2026-12-16) — Windows x64 Pre-release

Engine version: `0.9.7-headless.32`

### Highlights
- **DCF (Revenue Drivers) Bear / Base / Bull:** Generates bottom-up segment-driven DCF valuations (Bear / Base / Bull + 12-month values) alongside **DCF (AI-reviewed inputs)** and **Multiples (peers)** across the desktop app, `Adjust inputs` sandbox, Excel workbook (`Valuation Summary`, `Revenue Drivers`, and Football Field), and Word research report.
- **Live Excel Scenario Switches (`5 / 6 / 7`):** Flip `Scenarios` **Scenario Switch** to `5` (`Revenue Drivers Base live`), `6` (`Bull`), or `7` (`Bear`) to drive the `Model` and `Valuation` tabs directly from summed segment revenue on `Revenue Drivers`.
- **Dual-Class AI Cache Sharing & Fallback Banner:** Dual-class tickers sharing the same SEC CIK (e.g., `GOOG` / `GOOGL`) reuse the same-day cached AI review automatically, and the desktop app displays a prominent warning banner whenever AI Analyst fails or hits a provider capacity limit and falls back to mechanical code-only inputs.
- **Windows x64 Builds (Zero Bundled Secrets):** Per-user Windows installer (`ValuationAdvisor-Setup-0.9.7rc3.exe`) and standalone portable archive (`ValuationAdvisor-0.9.7rc3-Windows-x64-portable.zip`), accompanied by `SHA256SUMS.txt`. No API keys or `.env` files are included.
- **Reverse DCF Accuracy & Specialist Hygiene:** Verifies solved market-implied growth and margin roots directly against the complete 3-statement model (including partial first-year cash-flow timing after interim balance sheets), applies signed non-operating equity bridge adjustments once, excludes missing historical capex observations from uncertainty residuals rather than coercing to zero, and clearly labels exploratory uncertainty outputs.
- **Self-Contained Defaults:** Packages required configuration defaults and historical archives directly inside the Windows distribution (`%LOCALAPPDATA%\ValuationAdvisor`).
