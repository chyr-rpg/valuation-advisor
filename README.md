# Valuation Advisor

**Valuation Advisor** is a Windows desktop application for institutional-style equity valuation and fundamental financial modeling. Given a public stock ticker (or audited financial PDFs for a private company), it builds a full 3-statement financial model, estimates intrinsic value via multi-horizon DCF and comparable-company multiples, and exports a **live, formula-linked Excel workbook** alongside an **institutional Word research report**.

> **Software Distribution Repository:** This public repository hosts official desktop builds, release notes, checksums, and usage documentation for **Valuation Advisor**. The application source code is maintained privately.

---

## Download (Windows x64)

Download the latest release from the [Releases page](https://github.com/chyr-rpg/valuation-advisor/releases):

- **Installer (`ValuationAdvisor-Setup-0.9.7rc3.exe`)** — Recommended for most users. Installs per-user (no administrator rights required) and adds a **Valuation Advisor** shortcut to the Start menu.
- **Portable ZIP (`ValuationAdvisor-0.9.7rc3-Windows-x64-portable.zip`)** — Extract the entire archive to a folder and launch `ValuationAdvisor.exe`. Keep the accompanying `_internal` folder beside the executable.

### Verify Download Checksum (Recommended)

Both builds are currently unsigned. Before running, verify the SHA-256 checksum against `SHA256SUMS.txt` from the same release in PowerShell:

```powershell
Get-FileHash .\ValuationAdvisor-Setup-0.9.7rc3.exe -Algorithm SHA256
Get-FileHash .\ValuationAdvisor-0.9.7rc3-Windows-x64-portable.zip -Algorithm SHA256
```

---

## Quick Start

> **Bring Your Own API Key (No Keys Bundled):** Neither the Windows installer nor the portable ZIP includes any API keys, credentials, or personal settings. Every user must enter their own settings in the app before running valuations.

1. **Configure Settings (first run):**
   - **SEC EDGAR Contact (Required for all live valuations):** Open **Settings** and enter your own name and email address as your SEC EDGAR User-Agent (required by the SEC for XBRL filing downloads; free, no SEC API key needed).
   - **LLM API Key (Required for AI Agent features):** To use the AI agent features — AI filing review, AI assumption adjustments, AI tag mapping, AI peer suggestions, and AI narrative Word reports — you must configure **your own OpenAI-compatible LLM API key** (along with Base URL and Model ID, e.g., SenseNova, OpenAI, DeepSeek, or another OpenAI-compatible provider) in **Settings**.
   - **Deterministic Mode (No LLM API key required):** Without an LLM API key, you can still run full deterministic 3-statement financial models, DCF valuations, peer multiples, and live-formula Excel workbooks using SEC EDGAR data.
2. **Run a Valuation:**
   - **Listed company:** Enter one or more ticker symbols (plus optional peer tickers), select your desired options (Excel workbook, Word report, AI review), and click **Run valuation**.
   - **Private company:** Switch to *Private company (PDF reports)*, select the company's annual report / audited financial statement PDFs, choose listed peers for beta estimation, and optionally set a size premium or marketability discount.
3. **Review Outputs:**
   - Workbooks and reports are saved by default to `%LOCALAPPDATA%\ValuationAdvisor\outputs` (configurable via *Change...* or the `VALUATION_ADVISOR_HOME` environment variable).
   - Every setting, cache, and output stays inside `%LOCALAPPDATA%\ValuationAdvisor`; uninstalling removes only the program files.

---

## Key Capabilities

- **3-Statement Live-Formula Excel Model:** Standalone Revenue, Cost, Depreciation & Capex, Tax, Working Capital, Debt, and Equity schedules linked into Income Statement, Cash Flow Statement, and Balance Sheet tabs with live Excel formulas.
- **Multi-Horizon DCF & Peer Multiples Triangulation:** FCFF DCF with CAPM-derived WACC, terminal value checks, and comparable-company multiples presented side by side without silent blending.
- **Filing Evidence & Audit Checks:** Automatic historical EBIT reconciliation against reported SEC operating income, XBRL tag provenance, filing evidence links, and accounting review checks.
- **Scenario, Reverse DCF & Sensitivity Analysis:** Coherent operating scenarios, market-implied Reverse DCF (with full-model verification including partial first years after interim balance sheets), and WACC / terminal-growth sensitivity tables.
- **Word Research Report Export:** Optional `.docx` initiation-style research memo with tables, charts, valuation bridges, and source disclosures.
- **Private Company Support:** Extracts financial tables from audited PDF reports for private-company DCF and peer-relative analysis.

---

## Methodology, Outputs & Sample Walkthrough

- **[Methodology (`docs/METHODOLOGY.md`)](docs/METHODOLOGY.md)** — How Valuation Advisor analyzes equities, models bottom-up **Revenue Drivers**, maps operating drivers and valuation methods across 25+ industries, calibrates Bear / Base / Bull scenarios, and audits optional AI inputs.
- **[Outputs Guide (`docs/OUTPUT_GUIDE.md`)](docs/OUTPUT_GUIDE.md)** — Walkthrough of the Desktop App & `Adjust inputs` sandbox, every live-formula Excel workbook tab (including Scenario Switches `1–7`), the institutional Word report structure, and Private Company PDF mode.
- **[Sample Output — Alphabet Inc. (`examples/GOOGL_EXAMPLE.md`)](examples/GOOGL_EXAMPLE.md)** — Worked example showing real Bear / Base / Bull valuation tables, bottom-up Revenue Drivers build, peer multiples, WACC × terminal-growth sensitivity, verified filing quotes, and charts.
- **[Changelog (`CHANGELOG.md`)](CHANGELOG.md)** — Release history and build notes.

---

## System Requirements

- **OS:** Windows 10 / Windows 11 (64-bit)
- **Internet:** Required for SEC EDGAR XBRL filings and market price downloads (works offline once cached)
- **Optional:** Microsoft Excel (for viewing/editing live-formula `.xlsx` workbooks) and Microsoft Word / LibreOffice Writer (for `.docx` reports)

---

## Feedback & Issues

Please open an issue in this repository's [Issues](https://github.com/chyr-rpg/valuation-advisor/issues) tab to report bugs, feature requests, or installation problems.

---

## Disclaimer

Valuation Advisor is analytical software provided for educational and research purposes only. It is not produced by a registered investment adviser or research analyst and does **not** constitute investment, financial, legal, or tax advice. Always verify source filings and model assumptions independently before making any investment decision.
