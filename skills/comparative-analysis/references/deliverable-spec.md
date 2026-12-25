# Comparative Analysis — Deliverable Section Specification

Blueprint for the 10 Deliverable sections placed immediately after `# {TICKER} vs Peers — Comparative Analysis` and `## Executive Summary`. Apply all precision, completeness, chart, and neutrality rules from [`../../../references/conventions.md`](../../../references/conventions.md). Use parallel per-company columns (`| Metric | {TICKER} | Peer 1 | Peer 2 | ... |`) in all comparative tables and format the leader in each quantitative metric row in **bold**.

## 1. `## Company Profiles`

Present a compact orientation table covering `{TICKER}` and every peer in `{COMPARE_TICKERS}` (adding one explicit sentence stating why the 2–4 direct peers were selected if comparison tickers were auto-selected):
- **Table**: `| Company | Description | Revenue Scale | Primary Focus |` with 1–2 factual sentences per company grounded in `get_overview`, financial scale, and business mix.

## 2. `## Financial Scorecard`

- **Relative Valuation & Total Return Table**: Side-by-side market and valuation benchmark across all peers (`| Metric | {TICKER} | Peer 1 | Peer 2 | ... |`) covering `Share Price`, `Market Cap`, `1Y Total Return %`, `% Off 52W High`, `Forward P/E`, `Trailing P/E`, `EV/EBITDA`, `EV/Sales`, `TTM FCF Yield %`, `Dividend Yield %`, and `Avg Street PT` (bolding relative valuation / return leaders).
- **Financial Scorecard Table**: Latest reported quarter side-by-side across all companies covering `Revenue`, `Revenue Growth (YoY %)`, `Gross Margin (%)`, `Operating Margin (%)` (and Non-GAAP / ex-amortization Operating Margin when acquisition intangibles amortization materially distorts GAAP comparability), `Net Margin (%)`, `EPS Diluted`, and `EPS Growth (YoY %)`, with the leader in each row in **bold** (footnote non-calendar fiscal-period alignment offsets or standalone vs. full-year Q4 share-count basis in clean English—never raw schema keys).
- **Commentary (2–4 sentences)**: Identify who leads on top-line growth vs. margin structure vs. valuation multiple (explicitly calling out any valuation-vs.-fundamentals dislocation), and where `{TICKER}` ranks across the group.

## 3. `## Growth Trajectory`

- **Chart**: Multi-series `mermaid` `xychart-beta` line chart `"Revenue Growth YoY (%)"` over the last 4–6 quarters plotting one `line` series per company (**double-check** that `*Series order: Line 1 = ..., Line 2 = ..., Line 3 = ...*` immediately below the chart matches the EXACT order of `line [...]` statements in the Mermaid block, and use consistent period labels `Q-5..Q0` across all charts/tables).
- **Table**: Parallel quarterly absolute revenue and `YoY %` growth table across the 4–6 quarter window (**bold** each quarter's growth leader).
- **Commentary (2–4 sentences)**: Assess whether each peer's growth is accelerating, steady, or decelerating, isolate organic vs. mix/M&A drivers where disclosed, and identify visible share shifts.

## 4. `## Profitability Comparison`

- **Chart**: Multi-series `mermaid` `xychart-beta` line chart `"Operating Margin (%)"` (or `"Gross Margin (%)"` when gross structure is the primary sector differentiator) across 4–6 quarters with one `line` series per company and a verified `*Series order: ...*` caption matching the exact `line [...]` order.
- **Table**: Multi-quarter parallel comparison of `gross margin %`, `operating margin %`, and `EBITDA margin %` (when calculable), marking each row's leader in **bold**.
- **Commentary (2–4 sentences)**: Contrast structural gross-margin advantages, cost intensity (asset-light vs. CapEx/R&D-heavy), acquisition amortization effects, and the pace of operating leverage across the group.

## 5. `## Operating Metrics`

- **Shared-Domain & Overlapping KPI Tables**: Parallel 4–6 quarter trend tables (`| Period / KPI | {TICKER} | Peer 1 | Peer 2 | ... |`, **bold** row leaders) for every active KPI disclosed by 2+ companies (`AI / Data Center revenue & growth`, `RPO/backlog`, `subscribers/users`, `comps`, `unit volumes`, `net retention`, `take rate`)—preferring high-signal shared domain comparisons over `N/R`-heavy sparse grids, or state in one explicit sentence when zero overlapping KPIs exist.
- **Company-Specific KPIs & Definition Nuances**: Concise table or structured list of material company-unique KPIs (≥3 quarters of history, noting discontinued metrics in plain English without leaking schema flags) alongside explicit notes on cross-company definitional differences.
- **Commentary (2–4 sentences)**: Evaluate relative customer momentum, monetization quality, and unit-economics leadership.

## 6. `## Balance Sheet Health`

- **Table**: Side-by-side capital structure and cash generation table (`| Metric | {TICKER} | Peer 1 | Peer 2 | ... |`, **bold** the strongest figure per row) covering `Cash & Equivalents (+ Short-Term Investments)`, `Total Debt`, `Net Debt`, `Net Debt / Trailing EBITDA` (`net_debt_to_ttm_ebitda`), `Operating Cash Flow (TTM)`, `Free Cash Flow (TTM = OCF - CapEx)` (`capex >= 0`), `FCF Margin (%)`, and `Return on Equity (%)`.
- **Commentary (2–4 sentences)**: Compare net cash cushions vs. leverage burdens, FCF conversion efficiency, and capital-return capacity (`buybacks + dividends` with `share_repurchases >= 0` and `dividends_paid >= 0`).

## 7. `## Management Credibility`

- **Guidance Accuracy Table**: `| Metric | {TICKER} Avg Beat/Miss | Peer 1 Avg Beat/Miss | Peer 2 Avg Beat/Miss | ... |` summarizing server-computed `scorecard` (`beat_rate`, `beat_or_met_rate`, `by_metric` `avg_beat_miss_pct`), `beat_miss_pct` (on dollar/per-share/per-unit/count/multiple metrics), and `beat_miss_abs` (percentage-point / bps delta on `"percent"` / `"bps"` metrics) vs. `midpoint` across completed guided periods (**bold** the most consistent outperformer per row; supplement with consensus-comparable Street `eps_surprise_pct` / `revenue_surprise_pct` from `get_earnings_calendar` and state in one sentence for any peer that does not issue quantitative guidance), paired with a side-by-side summary of current standing forward guidance.
- **Commentary (2–4 sentences)**: Contrast conservative "beat-and-raise" track records against tighter or missed guidance histories and explain what each management team's track record implies for standing forward ranges.

## 8. `## Competitive Positioning`

Synthesize cross-company earnings call commentary (`get_earnings_themes` and `search_earnings_transcripts`) across `Growth Outlook`, `Competitive Dynamics`, `Margin Trajectory`, `Capital Allocation`, and `Macro / Industry Outlook`:
- Include **1–2 direct speaker-attributed blockquotes per company**.
- Contrast where management teams agree on macro/demand trends vs. where strategic bets, pricing posture, or AI/CapEx priorities diverge.

## 9. `## Relative Strengths & Weaknesses`

Present a structured side-by-side synthesis matrix (`| Dimension | {TICKER} | Peer 1 | Peer 2 | ... |`) with concise data-cited assessments in every cell (e.g., `Leader — 28.4% YoY growth, accelerating`, `Laggard — 11.2% operating margin, high SBC`) across all 7 dimensions:
- `Revenue Growth`
- `Margin Profile`
- `Balance Sheet`
- `Cash Generation`
- `Guidance Credibility`
- `Competitive Position`
- `KPI Momentum`

## 10. `## Key Takeaways`

List **5–7** comparative, figure-cited bullets naming specific companies and exact differentials across growth, profitability, KPIs, balance sheet, and forward guidance (e.g., `{TICKER} leads on revenue growth at 28.4% YoY vs. 15.1% and 12.0%, while Peer X holds $5,507M net cash`).
