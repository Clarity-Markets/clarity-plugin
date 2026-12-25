# Earnings Review — Deliverable Section Specification

Blueprint for the 11 Deliverable sections placed immediately after `# {TICKER} — {period_label} Earnings Review` and `## Executive Summary`. Apply all precision, completeness, chart, and neutrality rules from [`../../../references/conventions.md`](../../../references/conventions.md).

## 1. `## Quarter Summary`

Open with a 1-line **Market Reaction & Valuation Snapshot** (share price, post-earnings stock reaction from news context if available, 52-week range & % off high, market cap, forward P/E, EV/EBITDA, avg Street PT, and key post-print sell-side PT/rating revisions), followed by a 2–4 sentence punchline leading with the single most decisive takeaway from `{period_label}`—revenue/EPS beat or miss vs. prior guidance/consensus, forward guidance raise or cut, or a margin/unit-economics inflection.

## 2. `## Financial Results`

- **Table**: Key income statement and cash flow metrics (`revenue`, `gross profit`, `gross margin %`, `operating expenses`, `operating income`, `operating margin %`, `net income`, `net margin %`, `EPS diluted`, `operating cash flow`, `CapEx`, `free cash flow = operating_cash_flow - capex` with `capex >= 0`, plus `Adjusted EBITDA` / non-GAAP EPS when disclosed in the earnings `8-K`) comparing `{period_label}` against the prior quarter (`QoQ %`—mark dollar lines `N/M (12W vs. 16W)` or weekly-normalized when fiscal week counts differ!) and year-ago quarter (`YoY %`). Use standalone Q4 diluted EPS from the Q4 release when available, show **pro-forma cash/net-debt** if a major special dividend, bond issuance, or M&A closed between quarter-end and release date, and NEVER leak internal schema keys (`shares_basis`, `q_standalone`, `fy_weighted_average`, `post-8-K bridge`).
- **Commentary (2–4 sentences)**: Identify the fastest-accelerating and decelerating lines, evaluate margin expansion or compression vs. recent trend, note one-time or non-recurring charges, and explain the GAAP-to-non-GAAP bridge (`SBC`, restructuring, amortization, tax adjustments) when non-GAAP figures are reported.

## 3. `## Revenue Deep Dive`

- **Segment Performance**: Table showing `{period_label}` revenue, `QoQ %`, `YoY %`, `%` of total revenue, and segment operating income/margin (when disclosed) for every disclosed operating segment (or 1-sentence absence note if single-segment). Include a `mermaid` `xychart-beta` `bar` chart comparing segment revenue YoY when 3+ segments are disclosed.
- **Geographic Performance**: Regional revenue table with `QoQ %`, `YoY %`, and mix `%` when disclosed in the `8-K` or `10-Q`/`10-K` (or 1-sentence absence note).
- **Revenue Composition & Commentary (2–4 sentences)**: Explain mix shifts across segments, geographies, and revenue models (recurring/subscription vs. transactional/hardware) and which lines drove or dragged top-line growth.

## 4. `## Operating KPIs & Business Metrics`

- **Tables**: 6–8 quarter trend tables through `{period_label}` covering every material company-specific operating KPI with ≥3 quarters of history (present sparse 1–2 period disclosures as concise bullets rather than sparse tables, and explicitly flag newly introduced KPIs or discontinued KPIs via `is_discontinued` and `last_reported_period`).
- **Charts**: `mermaid` `xychart-beta` line charts for the 2–3 most decisive operating KPIs over the multi-quarter window.
- **Commentary (2–4 sentences)**: Characterize whether key KPIs accelerated, steadied, or decelerated in `{period_label}`, explain operational drivers (pricing, volume, retention, capacity), and compare results against management's stated targets.

## 5. `## Profitability & Unit Economics`

- **Table & Optional Chart**: Multi-quarter trend table (and `mermaid` `xychart-beta` chart when a clear multi-quarter inflection appears) for disclosed per-unit metrics (`ARPU`, `GPU`, `ASP`, `LTV/CAC`, cost per unit, take rate), or state in one explicit sentence when per-unit metrics are not disclosed alongside cost-of-revenue and OpEx efficiency ratios (`R&D %`, `S&M %`, `G&A %` of revenue).
- **Commentary (2–4 sentences)**: Explain whether unit economics and cost efficiency improved or deteriorated and isolate pricing power vs. mix vs. cost leverage.

## 6. `## Guidance & Outlook`

- **New Forward Guidance Table**: Every newly issued quantitative guidance metric and range for the upcoming quarter and full fiscal year (`Period | Metric | New Guided Range | Prior Guidance | Implied Midpoint YoY / Revision`), or 1-sentence absence note if management issued no quantitative guidance.
- **Guidance Track Record Table**: `{period_label}` actuals vs. prior guidance plus recent completed quarters (`Period | Metric | Guided Range | Actual | Beat/Miss vs Midpoint | Direction` using server-computed `scorecard`, `revision_direction`/`prior_midpoint`, `midpoint`, `beat_miss_pct` on `"usd"` / `"usd_per_share"` / `"usd_per_unit"` / `"count"` / `"multiple"`, and `beat_miss_abs` percentage-point / bps delta on `"percent"` / `"bps"`, alongside consensus-comparable Street `revenue_surprise_pct` / `eps_surprise_pct` from `get_earnings_calendar`).
- **Commentary (2–4 sentences)**: Evaluate whether management historically guides conservatively or aggressively, quantify the `{period_label}` beat/miss magnitude, and note strategic initiatives or investment shifts signaled for upcoming quarters.

## 7. `## Management Commentary`

Organize call insights thematically rather than by speaker across four subheadings, incorporating at least **4–6 direct verbatim blockquotes** with speaker name and title attribution (plus analyst Q&A pushback where material):
- **Growth Strategy**: Demand drivers, product launches, customer expansion, and competitive wins.
- **Margin & Efficiency**: Cost discipline, operating leverage, pricing/mix, and CapEx/AI/infrastructure intensity.
- **Macro & Market**: Customer buying behavior, enterprise/consumer backdrop, FX, or industry headwinds/tailwinds.
- **Capital Allocation**: Share repurchases, dividends, debt paydown, M&A, and reinvestment priorities.

## 8. `## Balance Sheet & Capital Structure`

- **Table**: Multi-quarter balance sheet and leverage snapshot through `{period_label}` (`cash & equivalents`, `short-term investments`, `total debt`, `net debt`, `stockholders' equity`, `net debt / trailing EBITDA` via `net_debt_to_ttm_ebitda`, diluted share count noting `shares_basis`, quarterly buybacks with `share_repurchases >= 0`).
- **Commentary (2–4 sentences)**: Highlight liquidity position, leverage trajectory, working capital movements, and any refinancing, debt issuance/paydown, or share-count change disclosed in `{period_label}` filings.

## 9. `## Insider Transactions`

- **Table**: Recent discretionary open-market `Bought`/`Sold` trades (`is_tax_withholding=False`) and executive option exercises (`Insider | Title | Date | Type | Shares | Price | Value | 10b5-1` from `is_10b5_1`, deduplicating companion Form 4 Table I + Table II option-exercise rows), backed by `Page.summary` (`include_summary=True`) while summarizing routine `$0` RSU awards/gifts and `is_tax_withholding` sell-to-cover dispositions concisely in 1–2 rollup sentences—or state in one explicit sentence when zero insider transactions were reported in the window.
- **Commentary (1–2 sentences)**: Note factually whether activity reflects routine Rule `10b5-1` plan sales, mandatory tax-withholding sell-to-cover dispositions, clustered discretionary selling, or open-market insider purchases.

## 10. `## Key Risks & Watch Items`

List **3–5** specific, data-backed forward watch items grounded in `{period_label}` disclosures (decelerating segments/KPIs, guidance assumptions, margin headwinds, customer/geographic pressures, non-GAAP adjustments, or balance-sheet commitments).

## 11. `## Key Takeaways`

List **5–7** factual, figure-cited bullets capturing the most consequential results, inflections, and surprises from `{period_label}` relative to prior trends.
