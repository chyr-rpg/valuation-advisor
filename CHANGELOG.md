# Changelog

## v0.9.7rc3 (2026-12-15) — Windows x64 Pre-release

Engine version: `0.9.7-headless.32`

### Highlights
- **Windows x64 Builds:** Per-user Windows installer (`ValuationAdvisor-Setup-0.9.7rc3.exe`) and standalone portable archive (`ValuationAdvisor-0.9.7rc3-Windows-x64-portable.zip`), accompanied by `SHA256SUMS.txt`.
- **Formula-Linked Excel & Word Reporting:** Live 3-statement Excel workbooks, filing evidence links, accounting review, scenario/sensitivity tabs, and institutional Word memo export.
- **Reverse DCF Accuracy:** Verifies solved market-implied growth and margin roots directly against the complete 3-statement model, including partial first-year cash-flow timing after interim balance sheets.
- **Specialist Valuation & Uncertainty Hygiene:** Applies signed non-operating equity bridge adjustments once, excludes missing historical capex observations from uncertainty residuals rather than coercing to zero, clearly labels quick uncertainty outputs as exploratory, and shows AI usage telemetry as unavailable when unmeasured.
- **Self-Contained Defaults:** Packages required configuration defaults and historical archives directly inside the Windows distribution (`%LOCALAPPDATA%\ValuationAdvisor`).
