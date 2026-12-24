# Fundamental Deep Dive — Deliverable Section Specification

Blueprint for the 14 Deliverable sections placed immediately after `# {TICKER} — Fundamental Deep Dive` and `## Executive Summary`. Apply all precision, completeness, chart, and neutrality rules from [`../../../references/conventions.md`](../../../references/conventions.md).

## 1. `## Company Overview & Business Model`

Write 2–3 concise paragraphs grounded in SEC filings, transcripts, and `get_overview` describing:
- Core products/services sold, target customer cohorts, and end markets.
- Revenue and pricing mechanics (subscription/recurring, consumption, transaction take-rate, hardware/unit sales, licensing).
- Value proposition and competitive dynamics.

## 2. `## Financial Profile`

- **Table**: 8–12 quarter income statement trend (oldest to newest through the anchor quarter from deduplicated `series="quarterly"` `MappedStatementPivot` / standardized data with `include_derived=True`, bridging the latest quarter from the earnings `8-K` when `10-Q`/`10-K` filing is pending) covering `revenue`, `gross profit`, `operating income`, `net income`, `EPS (diluted)`, and `EBITDA` (when reported), with YoY `%` growth rows/columns for every quarter and a 1-line footnote whenever Q4 diluted shares/EPS reflect `shares_basis="fy_weighted_average"` rather than `"q_standalone"` (or `is_comparative=True` / `derivation_note`).
- **Chart**: `mermaid` `xychart-beta` line chart `"Quarterly Revenue (USD M)"` across the displayed quarters (and optionally a separate `"Operating Income (USD M)"` or `"Gross & Operating Margin (%)"` chart — never plot multi-billion Revenue and much smaller Operating Income on the same y-axis).
- **Commentary (2–4 sentences)**: Explain whether top-line growth is accelerating or decelerating, primary revenue drivers, operating leverage inflection points, and bottom-line flow-through.

## 3. `## Revenue Architecture`

- **Table**: 6–8 quarter segment revenue breakdown with every disclosed operating segment and material sub-segment showing exact revenue, YoY `%` growth, and `%` of total revenue (plus segment operating income/margin table when disclosed, RPO / deferred revenue schedule when disclosed, and a separate geographic revenue table when disclosed; state in one sentence if segments or geographies are not disclosed).
- **Chart**: Include a `mermaid` `xychart-beta` `bar` chart `"Segment Revenue Mix (USD M)"` when 3+ segments are disclosed.
- **Commentary (2–4 sentences)**: Analyze structural mix shifts across segments/geographies (recurring vs. transactional, high-margin software/services vs. hardware) and margin implications.

## 4. `## Operating KPIs & Unit Economics`

- **Tables**: 6–8 quarter history covering every material operational KPI (≥3 quarters of history, listing sparse 1–2 quarter disclosures as concise bullets and explicitly flagging discontinued KPIs via `is_discontinued` and `last_reported_period`) grouped by business category (growth, engagement, monetization, capacity/efficiency).
- **Charts**: `mermaid` `xychart-beta` line charts for the 2–3 most decisive company-specific KPIs.
- **Unit Economics subsection**: Dedicated trend table for per-unit metrics (`ARPU`, `GPU`, `ASP`, `LTV/CAC`, cost per unit) when disclosed, or one explicit sentence stating per-unit metrics are not disclosed.
- **Commentary (2–4 sentences)**: Explain KPI momentum, inflection points, and alignment vs. management targets.

## 5. `## Profitability Evolution`

- **Table**: 8+ quarter margin progression covering `gross margin %`, `operating margin %`, `net margin %`, `EBITDA margin %` (when calculable), and `FCF margin %`.
- **Chart**: `mermaid` `xychart-beta` line chart `"Gross Margin (%)"` and (when gross and operating margins differ by >20 pp, on a separate chart so OpMargin swings stay legible) `"Operating Margin (%)"` — whenever a chart has 2+ series, add a 1-line legend immediately below the mermaid block (`*Series order: Line 1 = ..., Line 2 = ...*`).
- **Commentary (2–4 sentences)**: Evaluate gross-margin drivers, OpEx operating leverage (cost growth vs. revenue growth), and structural margin trajectory.

## 6. `## Cash Flow & Capital Allocation`

- **Table**: 8+ quarter cash flow summary covering `operating cash flow (OCF)`, `CapEx`, `free cash flow (OCF - CapEx)`, `D&A`, `stock-based compensation (SBC)`, `dividends paid`, `share repurchases`, `acquisitions`, and `CapEx % of revenue` (honoring unsigned positive standardized outflow conventions where `capex >= 0`, `dividends_paid >= 0`, `share_repurchases >= 0`, and `debt_repayment >= 0`. For deposit-taking Banks/Financials where GAAP OCF/CapEx/FCF are not meaningful, replace dead `N/A` rows with a quarterly **CET1 / RWA / Capital Return Waterfall** covering Net Income, Dividends, Buybacks, RWA growth, and CET1 ratio).
- **Commentary (2–4 sentences)**: Assess FCF conversion, CapEx intensity trend, capital allocation priorities, exact `(buybacks + dividends) / FCF %` payout ratio, and SBC burden relative to GAAP/non-GAAP profitability.

## 7. `## Balance Sheet & Capital Structure`

- **Table**: Multi-quarter summary covering `cash & equivalents`, `short-term investments`, `total debt (short + long-term)`, `net debt`, `stockholders' equity`, `net debt / trailing EBITDA` (`net_debt_to_ttm_ebitda`), and `debt / equity` (for deposit-taking Banks/Financials, omit meaningless `net debt` and `net debt / EBITDA` in favor of `CET1 ratio`, `SLR`, `LCR`, `Total Deposits`, `Loans`, `ACL / Loans`, and `TBVPS`).
- **Commentary (2–4 sentences)**: Assess liquidity buffer, leverage trajectory, footnote debt maturity/refinancing profile, and working capital signals (receivables, inventory, payables).

## 8. `## Management & Governance`

- **Governance, Compensation, Shareholder Votes & Ownership**: Summarize key executives and board composition/independence (`get_board_members`), named executive compensation structure, Item 402(v) `compensation_actually_paid`, and peer alignment (`get_executive_compensation`, `get_compensation_benchmarks`), major beneficial holders from the DEF 14A proxy table (`get_beneficial_ownership`), 5%+ activist/passive Schedule 13D/13G filings and Item 4 purpose disclosures (`get_beneficial_ownership_filings`), quarterly Form 13F-HR/A institutional ownership concentration and QoQ position changes (`get_institutional_holdings`), post-meeting Item 5.07 shareholder proposal and per-director `nominee_votes` tallies (`votes_for`, `votes_against`, `vote_outcome` from `get_voting_proposals`), and audit/non-audit fee structure (`get_auditor_fees`).
- **12-Month Insider Activity Table**: Concise executive rollup plus at most the **top 10–15 most material** open-market `Bought`/`Sold` trades and notable option exercises (`Date | Insider | Title | Type | Shares | Price | Total Value | 10b5-1 Plan`, or 1-sentence absence note if zero transactions occurred), deduplicating companion Form 4 Table I + Table II option-exercise rows and omitting routine zero-dollar RSU awards/gifts, mandatory `is_tax_withholding` sell-to-cover rows, and tiny routine 10b5-1 trims in favor of one aggregate summary sentence.
- **Commentary (2–4 sentences)**: Synthesize incentive alignment, institutional/activist ownership shifts, shareholder voting signals, and insider trading patterns factually.

## 9. `## Guidance Track Record`

- **Table**: Compact **Beat-Rate Summary Scorecard** by metric plus a focused comparison table covering the **last 4–6 completed guided quarters** and active standing forward guidance (`Period | Metric | Guided Range | Actual | Beat/Miss vs Midpoint (% or pp/bps) | Direction`), supplemented by consensus-comparable Street EPS/revenue surprises where informative (or 1-sentence absence note if management does not issue quantitative guidance).
- **Commentary (2–4 sentences)**: Quantify management's historical beat/miss tendency (conservative vs. aggressive), average beat/miss magnitude, and changes in guided metrics over time.

## 10. `## Strategic Priorities & Competitive Position`

Synthesize cross-quarter narrative themes (`get_earnings_themes` and transcripts across 3–4 quarters) covering:
- **Strategic Focus**: Primary growth levers and product/market investments.
- **Competitive Differentiation**: Claimed moat tested against segment, KPI, and margin evidence.
- **Evolving Narrative**: Consistency vs. shifts in management tone and analyst Q&A pushback across the last 3–4 calls, supported by **3–4 direct speaker- and quarter-attributed blockquotes**.

## 11. `## Risk Assessment`

Categorize specific, filing- and disclosure-backed risks across:
- **Business Model Risks** (including customer, supplier, or geographic revenue concentration when disclosed)
- **Financial Risks** (leverage, liquidity, FX, non-GAAP reconciliation adjustments, SBC/restructuring add-backs)
- **Regulatory & Legal Risks** (material proceedings from `get_legal_disclosures` and `10-K`/`8-K` filings)
- **Competitive Risks** (share shifts, pricing pressure, technological substitution)

Highlight any newly added or materially updated `10-K` risk factors, material non-earnings `8-K` events (`get_eight_k_categories`), and related-party disclosures (or state absence in one sentence).

## 12. `## Valuation & Scenario Analysis`

- **Valuation & Capitalization Snapshot**: Present current share price, 1Y total return, 52-week range, Market Cap (reconciled against `Price × Diluted Shares`), Enterprise Value (reconciled against `Market Cap + Total Debt − Cash and Short-Term Investments`, noting non-recourse debt separately when applicable — **omit EV, Net Debt, EV/EBITDA, and vendor Gross/Operating Margin for deposit-taking Banks/Financials**, leading instead with `P/TBV`, `ROTCE`, `CET1`, `NIM`, and `Efficiency Ratio`), Trailing and Forward P/E, EV/EBITDA (non-banks), P/FCF and FCF yield (computed from reconciled `TTM FCF / Market Cap`), annualized current dividend yield (`Annualized Current DPS / Spot Price`, not stale trailing yield), average Street PT, and Street Buy/Hold/Sell rating dispersion. For OEMs with captive finance arms (e.g., Caterpillar Financial, Deere Financial, CarMax Auto Finance), compute Industrial-Only EV using **industrial-only cash and industrial-only debt** (never subtracting consolidated cash from industrial debt) and frame Industrial EV/EBITDA plus FinCo P/B. Whenever a non-recurring cash or earnings item exceeds approximately 5% of TTM FCF or Net Income (e.g., breakup fees, tariff recoveries, legal settlements), include an explicit **Underlying (Ex-One-Offs)** row in FCF Yield, Payout Ratio, and Trailing P/E.
- **Peer Valuation Comps Table**: Benchmark `{TICKER}` side by side against 3–4 direct public rivals (`Ticker | Market Cap | Forward P/E | EV/EBITDA | Gross Margin | Operating Margin | Revenue Growth` for non-banks, or `Ticker | Market Cap | P/TBV | Forward P/E | ROTCE | Efficiency Ratio | CET1` for banks, reconciling any `{TICKER}` margin or multiple against the report tables rather than printing contradictory vendor figures).
- **Normalized Earnings Power / Scenario Sensitivity Table**: Present a factual, neutral Bear / Base / Bull operating scenario table (`Scenario | Key Operating, Interest, and Dilution Assumptions | Implied Revenue, Margin, and Diluted EPS | Implied Multiple at Current Price`) on the **same GAAP vs. Non-GAAP basis** as the benchmark Forward P/E (deducting interest expense and using sector-native drivers: `ROTCE, P/TBV, rate, and credit losses` for banks, `multi-year CAGR and pipeline/LOE bridge` for biopharma, `Brent USD/bbl times refining margin and dividend/buyback coverage` for energy)—without issuing buy/sell ratings or price targets.
- **Commentary (2–4 sentences)**: Synthesize what expectations are priced into current multiples relative to peers and historical earning power. When the stock trades more than 25% below its 52-week high, add 2–3 sentences explaining the primary drawdown drivers from filings, transcripts, and news (explicitly noting if external news was not surveyed).

## 13. `## Bull Case / Bear Case`

The sole section in the report where explicit bull/bear thesis framing appears:
- **Bull Case**: 3–4 specific arguments citing exact historical growth rates, margin trends, KPI inflections, or capital-return metrics.
- **Bear Case**: 3–4 specific arguments citing exact deceleration signals, margin/SBC pressures, competitive/concentration exposures, legal overhangs, or balance-sheet constraints.

## 14. `## Key Metrics Summary`

Compact monitoring table of **10–15** decisive metrics spanning income statement, operating KPIs, cash flow, balance sheet, and valuation (`Metric | Current Value | Trend | Why It Matters`).
