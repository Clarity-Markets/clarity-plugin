# Earnings Prep — Deliverable Section Specification

Blueprint for the 11 Deliverable sections placed immediately after `# {TICKER} — {Target Period} Earnings Prep` and `## Executive Summary`. Apply all precision, completeness, chart, and neutrality rules from [`../../../references/conventions.md`](../../../references/conventions.md).

## 1. `## What to Watch`

Open with a 1-line **Market & Valuation Snapshot** (share price, 1Y return, 52-week range & % off high, market cap, trailing/forward P/E, EV/EBITDA, dividend yield, average Street PT, Street Buy/Hold/Sell rating dispersion, exact print date/session timing BMO/AMC & call time ET, plus options-implied move vs. historical average earnings move and short interest from news context) and a compact **Print Scenario Matrix** (`Scenario | Key Print Thresholds | Expected Fundamental Read-Through` for Upside / Base / Downside, incorporating **next-quarter Q+1 / FY+1 guide vs. Street consensus** where available, stated factually without buy/sell ratings — ensure every Base Model estimate falls strictly inside the Base scenario range, never above Upside or below Downside). When preparing for a **Q4** print, include a compact **FY+1 Valuation Sensitivity Matrix** (`Scenario | FY+1 EPS | Illustrative Multiple | Implied Value vs. Current & Options Move`, stated neutrally as math sensitivity, not a price target) and a **Last 4 Quarters Post-Print Reaction** line/mini-table when available from news context.

Then present **3–5 testable hypotheses** for `{Target Period}` (never generic topical themes). For each hypothesis state:
- **Why it matters**: Which revenue driver, margin lever, or guidance anchor hangs on the outcome.
- **Data trail signal**: Specific historical KPI, segment, guidance accuracy, or transcript evidence informing the baseline expectation.
- **Upside vs. downside print outcome**: Exact threshold or metric outcome that confirms upside acceleration vs. downside deceleration (stated factually without buy/sell recommendations).

## 2. `## Guidance & Expectations`

- **Tables (split cleanly so column semantics never mix)**:
  1. **Management Guidance Table**: Every guided metric for `{Target Period}` and full-year `FY{target_fiscal_year}` (`Metric | Guided Range | Prior Guidance | Historical Avg Beat/Miss | Model Estimate | Estimate vs Midpoint`, using server-computed `scorecard`, `revision_direction`/`prior_midpoint`, `midpoint`, `beat_miss_pct`, and `beat_miss_abs`). When management provides zero quantitative guidance, state that in one sentence.
  2. **Street Consensus & Expectations Table**: Consensus `{Target Period}` revenue/EPS, buy-side whisper, low–high range, 30D/90D revision drift, prior-year comparable (explicitly showing **both GAAP and Adjusted** prior-year EPS when Street consensus is on an Adjusted basis so YoY % is apples-to-apples), and Q+1 / FY+1 Street consensus. On **Q4** prints, add a compact **FY+1 EPS / EBITDA Bridge** (comparing spot commodity/FX rates against the *full-year* FY0 average, not just Q4 run-rate).
- **Commentary (2–4 sentences)**: Evaluate whether management historically guides conservatively or tightly, reconcile **GAAP vs. Adjusted EPS basis** against Street consensus, check **implied remaining-year / 2H trajectory** against full-year guidance (citing actual seasonal/cost drivers — never multi-year share-count drops for 1H-vs-2H bridges), and explicitly defend any model estimate sitting outside the Street low–high range.

## 3. `## Financial Trajectory`

- **Table**: Chronological 4–6 reported quarters (from deduplicated `series="quarterly"` `MappedStatementPivot` / standardized data with `include_derived=True`, bridged via the earnings `8-K` if `10-Q`/`10-K` filing is pending) plus `{Target Period}` model estimate (when predictions are enabled) covering `total_revenue`, `gross_profit`, `gross margin %`, `operating_expenses`, `operating_income`, `operating margin %`, `net_income`, `eps_diluted`, and `EBITDA` (model `{Target Period}` EBITDA explicitly from modeled Operating Income + D&A rather than leaving `N/A`), with QoQ `%` and YoY `%` growth across every column (use standalone Q4 diluted EPS from the Q4 earnings release when available, or clearly footnote full-year share-count basis without leaking raw schema keys; reconcile implied DIO/DSO from Balance Sheet + COGS/Revenue if omitted from KPIs).
- **Chart**: `mermaid` `xychart-beta` line chart plotting `"Quarterly Revenue ($M)"` across the displayed quarters, and a separate `"Operating Income ($M)"` or `"Gross & Operating Margin (%)"` chart when informative (never combine Revenue and a >3x smaller Operating Income series on one y-axis).
- **Commentary (2–4 sentences)**: Explain whether revenue growth is accelerating or decelerating into `{Target Period}`, which cost lines govern gross and operating margin trajectory, and whether diluted EPS growth reflects positive operating leverage or share-count/below-the-line effects.

## 4. `## Revenue Deep Dive`

- **Tables**:
  - **Segment Performance**: 4–6 quarter segment revenue and segment operating margin breakdown plus `{Target Period}` segment estimates (`Segment | ...Quarters... | {Target Period} Est. | YoY % | Mix %`), covering every disclosed segment (or one explicit sentence when the company operates as a single reportable segment).
  - **Geographic / Mix Split**: Geographic or recurring vs. transactional mix table when disclosed (or one explicit sentence noting absence).
- **Commentary (2–4 sentences)**: Analyze accelerating vs. decelerating segments, margin implications of revenue mix shifts, and sustainability of pricing/ASP vs. volume growth heading into `{Target Period}`.

## 5. `## Operating KPIs & Business Metrics`

- **Table**: 4–6 quarter trend table plus `{Target Period}` estimates (`KPI | ...Quarters... | {Target Period} Est. | Range [Low, High] | QoQ % | YoY % | Confidence`) covering every active material operational KPI with ≥3 quarters of history (present sparse 1–2 quarter metrics and discontinued metrics flagged via `is_discontinued` / `last_reported_period` as concise bullets rather than forecasting discontinued KPIs; state in one sentence if zero operational KPIs are disclosed).
- **Charts**: `mermaid` `xychart-beta` line or bar charts for the **2–3 most decisive operational KPIs**.
- **Commentary (2–4 sentences)**: Connect KPI trajectory, `{Target Period}` seasonal patterns, recent management commentary, and standing KPI targets directly to the revenue and margin outlook.

## 6. `## Profitability & Unit Economics`

- **Table**: Multi-quarter per-unit economics progression (`ARPU`, `GPU`, `ASP`, `LTV/CAC`, revenue or gross profit per unit/user) plus `{Target Period}` implied unit economics when disclosed—or one explicit sentence stating per-unit metrics are not disclosed, paired with a compact OpEx-to-revenue intensity breakdown (`R&D %`, `S&M %`, `G&A %`, `SBC % of revenue`).
- **Chart**: Optional `mermaid` `xychart-beta` chart when a clear multi-quarter unit-economic trend is disclosed.
- **Commentary (2–4 sentences)**: Explain the structural drivers of unit monetization, cost efficiency, and expected `{Target Period}` margin flow-through.

## 7. `## Balance Sheet & Liquidity`

- **Table**: Multi-quarter summary covering `cash & equivalents`, `short-term investments`, `total debt`, `net debt`, `net debt / trailing EBITDA` (`net_debt_to_ttm_ebitda`), `OCF`, `FCF` (`operating_cash_flow - capex` with `capex >= 0`), and key working capital items (`receivables`, `inventory`, `payables` / `deferred revenue` where material).
- **Commentary (2–4 sentences)**: Assess liquidity headroom, working capital signals (inventory build, DSO shifts, deferred revenue/RPO momentum), upcoming debt maturities or refinancing activity, and net interest expense/income impact on `{Target Period}` pretax income.

## 8. `## Management Commentary & Tone`

Organize forward-looking commentary from the latest 1–2 earnings transcripts and `get_earnings_themes` across four thematic subsections, incorporating **4–6+ direct speaker- and quarter-attributed blockquotes**:
- **Growth Outlook**: Demand signals, backlog/pipeline, customer behavior, and macro assumptions.
- **Margin & Efficiency**: Cost discipline, hiring/CapEx pacing, and operating leverage commitments.
- **Strategic Priorities**: Product launches, monetization changes, geographic expansion, or capital allocation commitments.
- **Caution Flags**: Specific topics where management hedged, widened ranges, walked back prior targets, or faced pointed analyst Q&A pushback.

## 9. `## Recent Developments`

- **Table / Structured Summary**: Material events since the prior earnings call drawn from `get_eight_k_categories`, `get_product_milestones`, `get_executive_events`, `get_legal_disclosures`, recent SEC filings (`8-K`, `10-Q`, `10-K`), and `get_insider_transactions` (`Insider | Title | Date | Type | Shares | Price | Value | 10b5-1 Plan` highlighting discretionary open-market `Bought`/`Sold` trades and executive option exercises from `is_10b5_1` + `Page.summary` when `include_summary=True`, deduplicating companion Form 4 Table I + Table II option-exercise rows, summarizing routine `$0` RSU awards/gifts and `is_tax_withholding` sell-to-cover dispositions in one aggregate sentence without enumerating individual award filings—or 1-sentence absence note).
- **External News & Sector Read-Throughs**: Summarize factual analyst revisions (including 30D/90D revision drift), competitor earnings signals with a compact **Peer Comp & Read-Through Table** (2–4 closest peers: `Peer | Forward P/E | EV/EBITDA | Latest Comp/Growth | Key Read-Through`), and macro/commodity/FX/regulatory developments when web search was executed; when external news was not surveyed, include one explicit sentence stating that external news was not surveyed and ground the section in Clarity MCP disclosures.
- **Commentary (2–4 sentences)**: Explain which inter-quarter events materially alter `{Target Period}` expectations or call focus.

## 10. `## Risks & Catalysts`

Quantify specific drivers capable of moving `{Target Period}` actuals outside baseline expectations:
- **Upside Catalysts**: 3–4 concrete catalysts specifying the affected line item/KPI and estimated dollar, bps, or EPS impact grounded in historical sensitivity or filing data.
- **Downside Risks**: 3–4 concrete risks specifying the affected line item/KPI and estimated dollar, bps, or EPS impact.

## 11. `## Questions for the Call`

List **7–10 specific, pointed analyst questions** ordered by materiality for the `{Target Period}` Q&A session:
- Target disclosure gaps, guidance bridge ambiguities, segment/KPI inflections, prior management commitments, and high-sensitivity model assumptions.
- Pair each question with 1–2 sentences of data-backed context explaining why the answer matters.
