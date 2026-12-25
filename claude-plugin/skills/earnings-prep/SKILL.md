---
name: earnings-prep
description: Pre-earnings preparation briefing on a single ticker from Clarity MCP combining 4-6 quarter financial and KPI trajectories, guidance accuracy, next-quarter income statement and KPI forecasts, attributed transcript commentary, post-earnings filings and catalysts, and 7-10 earnings call questions. Use ahead of an upcoming earnings release, call preparation, or pre-print expectation setup.
---

# Earnings Prep

- Read [`../../references/conventions.md`](../../references/conventions.md) before querying Clarity MCP or formatting output for the 35-tool parameter cheat-sheet (do **not** call `read_file` on `.json` tool schemas for documented parameters), Step 0 Skill Run reuse rules, spilled-file `read_file`-only hygiene (never `run_command`), `scratch/{track-slug}.md` checkpointing + `<1,500`-char `send_message` digests, exact unrounded `\$`-escaped figures, `mermaid` `xychart-beta` rules, institutional neutrality, Executive Summary rules, and `reports/` file delivery.
- Read [`./references/deliverable-spec.md`](./references/deliverable-spec.md) before synthesizing the briefing for the required 11 Deliverable sections, forecast integration rules, chart placements, quote counts, and 2–4 sentence commentary bounds.

## Workflow

### Step 1 — Resolve Ticker, Anchor Upcoming Earnings Window & Check Recent Skill Runs (Step 0)

1. Normalize `{TICKER}` to uppercase (e.g., `NFLX`). Ask the user for a ticker before calling tools if none was provided.
2. Execute the anchor batch in parallel:
   - `get_fiscal_anchor(ticker=[TICKER])` — anchor `latest_reported_period` `(fiscal_year, fiscal_quarter)`, check post-`8-K` bridge status, and inspect `next_earnings`.
   - `get_earnings_calendar(ticker=[TICKER], status="upcoming")` — resolve scheduled release date, `time_of_day`, consensus-comparable Street `eps_estimate` / `revenue_estimate`, and confirm `{Target Period}` (`Q{target_quarter} FY{target_year}`).
   - `get_overview(ticker=[TICKER])` & `get_price(ticker=[TICKER], timeframe="1y", interval="1wk", include_bars=False)` — pull share price, 1Y return, 52W range & % off high, market cap, trailing/forward P/E, EV/EBITDA, dividend yield, average Street PT, and Buy/Hold/Sell dispersion for the Market & Valuation Snapshot.
3. **Step 0 — Check & Reuse Recent Programmatic Skill Runs** (per [`../../references/conventions.md`](../../references/conventions.md) Section 2): Right after `get_fiscal_anchor`, call `list_skill_runs(ticker=[TICKER], skill_id="earnings_prep")` (and optionally omit `skill_id` to check recent `company_deep_dive` or `earnings_preview` runs on `{TICKER}` as supporting context). If a completed run matches the target upcoming period (`{Target Period}`) and is within the **14-day** freshness window, fetch it via `get_skill_run(run_id=...)` and check `list_sec_filings` / `list_earnings_transcripts` after `completed_at`: reuse it directly (noting `completed_at` and `run_id`) if nothing newer landed, or run a targeted **delta update** fetching only new disclosures if filings/transcripts landed since `completed_at`. If the user explicitly asks to run anyway, honor their choice to either **(a) delta-update** from the prior Skill Run or **(b) generate a totally fresh** report.
4. Set `start_year = fiscal_year - 1`, `start_quarter = fiscal_quarter` (`5` reported quarters inclusive) across quarter-bounded tools (`include_derived=True` on financial pulls; `target_start_year = fiscal_year - 1`, `target_end_year = fiscal_year + 1` on `get_company_guidance`).

**Done when:** `(fiscal_year, fiscal_quarter)` anchor, post-`8-K` bridge check, `{Target Period}`, and exact displayed bounds are established.

### Step 2 — Execute 4 Research Tracks

- **MCP-capable subagent fan-out**: Dispatch the 4 tracks (`financials`, `kpis-guidance`, `transcripts`, `filings-catalysts`) below in parallel **only when the host provides subagents that inherit `clarity` MCP tool access** (preferring a single parallel workflow barrier when available; never dispatch read-only codebase or filesystem explorer subagents that lack `clarity` MCP tools). Pass self-contained track briefs with `{TICKER}`, `(fiscal_year, fiscal_quarter)`, `{Target Period}`, any post-`8-K` `latest_earnings_release.accession_number`, and the computed bounds to each subagent, instructing it to:
  1. Call Clarity MCP tools directly using the inlined parameters—do **not** call `read_file` on lazy `.json` MCP tool schema files or re-read `SKILL.md`, `conventions.md`, or `deliverable-spec.md`.
  2. Inspect any spilled tool output files strictly with `read_file` (`StartLine`/`EndLine` or `ByteOffset`—never shell `run_command`).
  3. Checkpoint extracted Markdown tables, server-derived growth/margin/TTM/rollup cells, and verbatim attributed quotes in two bounded stages (`write_file` then `Append=True` / `edit_file`) to `scratch/{track-slug}.md` so no turn crosses the 5-minute prompt-cache TTL.
  4. Finish in a single turn by returning **only** the `scratch/{track-slug}.md` file path and a `<1,500`-character completion digest as the final reply (or calling `send_message` in the **same turn** as the final `write_file` when required by the host—never dumping full multi-table reports inline).
- **Single-agent batched fallback**: When MCP-capable subagents are unavailable, execute the same 4 tracks (`financials`, `kpis-guidance`, `transcripts`, `filings-catalysts`) via parallelized MCP tool-call batches in the lead agent.

#### Track 1 — `financials` (4–6Q Standardized, `display_tier="visible"` Multi-Statement & Single-Statement Segment Data)

- Call `get_standardized_financials(ticker=[TICKER], series="quarterly", include_derived=True, start_year=..., start_quarter=...)` and `get_mapped_financials(ticker=[TICKER], statement_type=["income_statement", "balance_sheet", "cashflow_statement"], series="quarterly", display_tier="visible", include_derived=True, start_year=..., start_quarter=...)` (calling follow-up single-statement `get_mapped_financials(ticker=[TICKER], statement_type=["income_statement"], series="quarterly", display_tier="all", include_derived=True, start_year=..., start_quarter=...)` or `include_unmapped=True` / `metric_keys=[...]` / `get_company_schemas(ticker=[TICKER])` ONLY if segment, geographic, or OpEx breakdown rows are missing from `display_tier="visible"`). ONLY when `latest_earnings_release` is ahead of `latest_financials` (skip `get_company_kpis(..., is_gaap=True)` here when `latest_financials` is already current), bridge the post-`8-K` release via `get_earnings_calendar(ticker=[TICKER], status="reported")`, `get_company_kpis(ticker=[TICKER], is_gaap=True, start_year=fiscal_year, start_quarter=fiscal_quarter)`, and `search_sec_filings(ticker=[TICKER], accession_number=..., scope="exhibits", search_text=..., limit=6, max_chars_per_hit=7000)` / `get_sec_filing(accession_number=..., include_exhibits=True, exhibits=[...], start_char=0, max_chars=20000)` (pass `start_char`/`max_chars` without `exhibits` when slicing a primary `10-K`/`10-Q`/`DEF 14A` body (`main.md`), and pass `include_exhibits=True, exhibits=[...]`—inspecting `exhibit_index` (`document` and `char_count`) or chunk `doc=` headers first because exhibit filenames vary across filers (`EX-99.htm`, `EX-99.1.htm`, `EX-99.2.htm`)—whenever slicing a Filing Exhibit (`exhibits=[...]` omits `main.md`, while slicing without `exhibits` omits exhibits)).
- Checkpoint 4–6Q income statement, segment/geographic/OpEx breakdowns, balance sheet (`net_debt_to_ttm_ebitda`), and cash flow (`capex >= 0`, `free_cash_flow = operating_cash_flow - capex`, `shares_basis`, exact field signs/scales) tables to `scratch/financials.md`.

#### Track 2 — `kpis-guidance` (Operational KPIs, Unit Economics & Guidance / Consensus Track Record)

- Call `get_company_kpis(ticker=[TICKER], start_year=..., start_quarter=...)` (`canonical_kpi_key`, `kpi_name`, `reported_kpi_name`, normalized `unit` including `"usd_per_unit"`, `is_discontinued`, `last_reported_period`, `filed_at`, reconciling historical naming aliases into continuous multi-quarter series), 1 `get_company_guidance(ticker=[TICKER], start_year=..., start_quarter=..., target_start_year=fiscal_year - 1, target_end_year=fiscal_year + 1)` call (never repeat across overlapping windows; consuming `{ticker, scorecard, guidance}` including `scorecard`, `canonical_metric_key`, `revision_direction`, `prior_midpoint`, `revision_delta_pct`, `midpoint`, `beat_miss_abs`, `beat_miss_pct`, `evaluation_filing_type`, `evaluation_filed_at`), and 1 `get_earnings_calendar(ticker=[TICKER], status="all", start_year=..., start_quarter=...)` call (`revenue_surprise_pct`, `eps_surprise_pct`).
- Checkpoint 4–6Q active operational KPI tables (excluding `is_discontinued=True` from `{Target Period}` forecasts), unit economics, standing `{Target Period}` / full-year guidance, and historical `beat_miss_pct` / `beat_miss_abs` tables to `scratch/kpis-guidance.md`.

#### Track 3 — `transcripts` (Themes, Forward Commitments, Analyst Q&A & Verbatim Quotes)

- Call `get_earnings_themes(ticker=[TICKER], start_year=..., start_quarter=...)` (consuming `{ticker, theme_rollups, themes}` envelopes including `lifecycle_status`, `sentiment_delta`, `mention_delta`, `theme_category`, and speaker-attributed `key_quotes`) and `list_earnings_transcripts(ticker=[TICKER], start_year=..., start_quarter=...)`, run **1–2 consolidated** `search_earnings_transcripts(ticker=[TICKER], search_text=..., start_year=..., start_quarter=..., max_chars_per_hit=4000)` queries, and call `get_earnings_transcript(ticker=[TICKER], fiscal_year=..., fiscal_quarter=..., section="prepared_remarks"|"qa", speaker=...)` on the latest 1–2 calls (at most 3 `get_earnings_transcript` calls total).
- Checkpoint forward commitments, analyst Q&A pushback, caution flags, and 4–6+ speaker-attributed blockquotes to `scratch/transcripts.md`.

#### Track 4 — `filings-catalysts` (Post-Earnings 8-Ks, Structured Events, Insiders, Filings & News)

- Query structured catalyst and insider endpoints in parallel: `get_eight_k_categories`, `get_legal_disclosures`, `get_product_milestones` (consuming `{ticker, program_rollups, milestones}` envelopes including `canonical_program_label`, `primary_category`, `latest_status`, `delay_or_setback_count`, `milestone_category`, `milestone_date`, `filed_at`, and `key_quotes`), `get_executive_events` (`filed_at`, `key_quotes`), and ONE `get_insider_transactions(ticker=[TICKER], start_date=..., include_summary=True, exclude_routine=True, role_filter="all", limit=25)` call (never issue a second `exclude_routine=False` call; `exclude_routine=True` filters `is_tax_withholding=True` and routine awards server-side while `Page.summary` provides `tax_withholding_count` / `tax_withholding_value` and `is_10b5_1`; filter to top 5–6 material trades `>= $25,000` or C-suite, Title Case insider names, collapse same-day 10b5-1 tranches, and add a 1–2 sentence Signal Assessment).
- Run consolidated SEC filing queries (budget `<= 8` calls total across Track 4): `list_sec_filings(ticker=[TICKER], filing_types=["8-K", "10-Q", "10-K"], start_year=..., start_quarter=...)`, one `search_sec_filings(ticker=[TICKER], filing_types=["8-K"], scope="exhibits", search_text="Adjusted EBITDA non-GAAP reconciliation segment operational highlights supplemental", limit=5, max_chars_per_hit=7000)` call, and one `search_sec_filings(ticker=[TICKER], filing_types=["10-Q", "10-K"], scope="all", search_text="risk factors restructuring debt maturities commitments", limit=5, max_chars_per_hit=7000)` call (at most 1 selective `get_sec_filing(accession_number=..., start_char=..., max_chars=15000)` call: pass `start_char`/`max_chars` without `exhibits` when slicing a primary `10-K`/`10-Q`/`DEF 14A` body (`main.md`), and pass `include_exhibits=True, exhibits=[...]`—inspecting `exhibit_index` (`document` and `char_count`) or chunk `doc=` headers first because exhibit filenames vary across filers (`EX-99.htm`, `EX-99.1.htm`, `EX-99.2.htm`)—whenever slicing a Filing Exhibit (`exhibits=[...]` omits `main.md`, while slicing without `exhibits` omits exhibits)). Survey host web search if available for exact print date/BMO-AMC/ET call time, buy-side EPS whisper, Street low–high range, 30D/90D consensus revision drift, next-quarter (Q+1) / FY+1 Street consensus, options-implied vs. historical earnings move, last 4 quarters beat/miss vs. 1-day post-print stock reaction, short interest, 2–4 closest sector peers (Forward P/E, EV/EBITDA, latest comp/growth, key read-through), and Tier-1 sell-side PT/rating changes (`Outlet — Short Headline`), or record in one sentence that external news was not surveyed; checkpoint to `scratch/filings-catalysts.md`.

**Done when:** All 4 tracks (`financials`, `kpis-guidance`, `transcripts`, `filings-catalysts`) have checkpointed `scratch/{track-slug}.md` and returned `<1,500`-char completion digests.

### Step 3 — Read Scratchpads & Derive Internally Consistent `{Target Period}` Forecasts

Read all 4 `scratch/{track-slug}.md` files in parallel via `read_file` and construct `{Target Period}` point estimates, `[low, high]` ranges, and confidence tags (`HIGH` / `MEDIUM` / `LOW`) before writing prose:

1. **Coverage & sign/scale parity**: Forecast all 15 standardized income statement lines (`total_revenue`, `cost_of_revenue`, `gross_profit`, `operating_expenses`, `operating_income`, `interest_expense`, `interest_income`, `other_income_expense`, `pretax_income`, `income_tax`, `net_income`, `eps_basic`, `eps_diluted`, `shares_basic`, `shares_diluted`—accounting for `shares_basis`), disclosed segment revenues/operating incomes and OpEx splits, and every active (`is_discontinued=False`) material operational KPI with ≥3 quarters of history.
2. **Mandatory consistency checks**: Reconcile estimates until every identity holds (`gross_profit = total_revenue - cost_of_revenue`, `operating_income = gross_profit - operating_expenses`, `net_income = pretax_income - income_tax`, `eps_diluted ≈ net_income / shares_diluted`, segment/OpEx sums, and KPI-to-revenue alignment).

**Done when:** `{Target Period}` forecasts satisfy every accounting and KPI-to-revenue identity.

### Step 4 — Synthesize Executive Summary & Earnings Prep Deliverable

Review [`./references/deliverable-spec.md`](./references/deliverable-spec.md) and Sections 3–4 of [`../../references/conventions.md`](../../references/conventions.md), then assemble `# {TICKER} — {Target Period} Earnings Prep`:

1. **`## Executive Summary`** (**200–400 words**, strictly neutral, grounded solely in the Deliverable):
   - **Bottom Line**: 2-3 sentences stating the release timing (when known), headline trading setup and recent estimate-revision momentum, key trajectory inflection, and primary expectation vs. guidance heading into the print.
   - **Headline Metrics**: Compact Markdown table (5-8 rows max) displaying the decisive exact unrounded historical actuals, guided ranges, and model estimates from the report.
   - **Key Takeaways / Watch Items**: 3–5 tight, data-cited bullets framing testable call hypotheses, model-vs-guidance divergences, and critical metrics to watch on the call.
2. **Full 11-Section Deliverable** following [`./references/deliverable-spec.md`](./references/deliverable-spec.md).

**Done when:** Every disclosed segment, ≥3Q material KPI, and guided metric is accounted for; all 11 Deliverable sections and `## Executive Summary` are present; 2–3+ `mermaid` `xychart-beta` charts, 4–6+ attributed quotes, and 7–10 call questions are included; zero calculable cells are blank; absent disclosures are stated in one explicit sentence; and prose remains strictly neutral.

### Step 5 — Deliver Output

Follow Section 5 of [`../../references/conventions.md`](../../references/conventions.md):

- Save the combined document to `reports/{YYYYMMDDHHMMSS}-{TICKER}-earnings-prep.md` (falling back to `./{YYYYMMDDHHMMSS}-{TICKER}-earnings-prep.md` if directory creation fails, or rendering in chat if file-writing tools are unavailable).
- When the user asks to export all phases or intermediate tracks, also write flat sibling files `{dir}/{YYYYMMDDHHMMSS}-{TICKER}-earnings-prep-{track-slug}.md` (`financials`, `kpis-guidance`, `transcripts`, `filings-catalysts`) and `{dir}/{YYYYMMDDHHMMSS}-{TICKER}-earnings-prep-predictions.md`.
- Reply in chat with the three-part **Executive Summary** and a clickable Markdown link to the saved report file.
