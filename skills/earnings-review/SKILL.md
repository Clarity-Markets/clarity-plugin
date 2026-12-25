---
name: earnings-review
description: Post-earnings print review on a single ticker from Clarity MCP anchored on the latest reported quarter, covering QoQ and YoY financial results, GAAP vs. non-GAAP reconciliations, segment and KPI trends, actuals vs. prior guidance beat/miss, new forward guidance, attributed call commentary, 8-K/10-Q/10-K schedules, and insider trades. Use to review a just-reported quarter, break down an earnings release or call, or evaluate a beat/miss and guidance update.
---

# Earnings Review

- Read [`../../references/conventions.md`](../../references/conventions.md) before querying Clarity MCP or formatting output for the 35-tool parameter cheat-sheet (do **not** call `read_file` on `.json` tool schemas for documented parameters), Step 0 Skill Run reuse rules, spilled-file `read_file`-only hygiene (never `run_command`), `scratch/{track-slug}.md` checkpointing + `<1,500`-char `send_message` digests, exact unrounded `\$`-escaped figures, `mermaid` `xychart-beta` rules, institutional neutrality, Executive Summary rules, and `reports/` file delivery.
- Read [`./references/deliverable-spec.md`](./references/deliverable-spec.md) before synthesizing the report for the required 11 Deliverable sections, table columns, chart placements, quote counts, and 2–4 sentence commentary bounds.

## Workflow

### Step 1 — Resolve Ticker, Anchor Reported Period & Check Recent Skill Runs (Step 0)

1. Normalize `{TICKER}` to uppercase (e.g., `NVDA`). Ask the user for a ticker before calling tools if none was provided.
2. Execute the anchor batch in parallel: `get_fiscal_anchor(ticker=[TICKER])` (resolve `latest_reported_period` `(fiscal_year, fiscal_quarter)` and derive `{period_label}`, e.g., `Q4 FY2025`; if the user explicitly names a completed quarter, anchor `{period_label}` on that quarter after confirming availability), plus `get_overview(ticker=[TICKER])` & `get_price(ticker=[TICKER], timeframe="1y", interval="1wk", include_bars=False)` for market/valuation context.
3. **Step 0 — Check & Reuse Recent Programmatic Skill Runs** (per [`../../references/conventions.md`](../../references/conventions.md) Section 2): Right after `get_fiscal_anchor`, call `list_skill_runs(ticker=[TICKER], skill_id="earnings_review")` (and optionally omit `skill_id` to check recent `earnings_preview` runs on `{TICKER}` to grade prior forecasts against actuals). If a completed run matches the target **Reported Fiscal Period** (`{period_label}`) and is within the **14-day** freshness window, fetch it via `get_skill_run(run_id=...)` and check `list_sec_filings` / `list_earnings_transcripts` after `completed_at`: reuse it directly (noting `completed_at` and `run_id`) if nothing newer landed, or run a targeted **delta update** fetching only new disclosures if filings/transcripts landed since `completed_at`. If the user explicitly asks to run anyway, honor their choice to either **(a) delta-update** from the prior Skill Run or **(b) generate a totally fresh** report.
4. Check `latest_earnings_release` vs. `latest_financials`: when `latest_earnings_release` is ahead of `latest_financials`, keep `{period_label}` anchored on `latest_reported_period` and pass `latest_earnings_release.accession_number` to Tracks `1`, `2`, and `4`.
5. Compute exact displayed bounds:
   - **Financial & guidance window (4–6 displayed quarters)**: `start_year = fiscal_year - 1`, `start_quarter = fiscal_quarter` (`5` quarters inclusive) paired with `include_derived=True`.
   - **KPI trend window (exact 8 displayed quarters)**: `start_year = fiscal_year - 1 if fiscal_quarter == 4 else fiscal_year - 2`, `start_quarter = (fiscal_quarter % 4) + 1` (`8` quarters inclusive, never 9) on `get_company_kpis`.

**Done when:** `{TICKER}`, `{period_label}`, post-`8-K` bridge check, and exact displayed bounds are established.

### Step 2 — Execute 4 Research Tracks

- **MCP-capable subagent fan-out**: Dispatch the 4 tracks (`financials`, `kpis-guidance`, `transcript`, `filings-insiders`) below in parallel **only when the host provides subagents that inherit `clarity` MCP tool access** (preferring a single parallel workflow barrier when available; never dispatch read-only codebase or filesystem explorer subagents that lack `clarity` MCP tools). Pass self-contained track briefs with `{TICKER}`, `{period_label}`, `(fiscal_year, fiscal_quarter)`, any `latest_earnings_release.accession_number`, and the computed bounds to each subagent, instructing it to:
  1. Call Clarity MCP tools directly using the inlined parameters—do **not** call `read_file` on lazy `.json` MCP tool schema files or re-read `SKILL.md`, `conventions.md`, or `deliverable-spec.md`.
  2. Inspect any spilled tool output files strictly with `read_file` (`StartLine`/`EndLine` or `ByteOffset`—never shell `run_command`).
  3. Checkpoint extracted Markdown tables, server-derived growth/margin/TTM/rollup cells, and verbatim attributed quotes in two bounded stages (`write_file` then `Append=True` / `edit_file`) to `scratch/{track-slug}.md` so no turn crosses the 5-minute prompt-cache TTL.
  4. Finish in a single turn by returning **only** the `scratch/{track-slug}.md` file path and a `<1,500`-character completion digest as the final reply (or calling `send_message` in the **same turn** as the final `write_file` when required by the host—never dumping full multi-table reports inline).
- **Single-agent batched fallback**: When MCP-capable subagents are unavailable, execute the same 4 tracks (`financials`, `kpis-guidance`, `transcript`, `filings-insiders`) via parallelized MCP tool-call batches in the lead agent.

#### Track 1 — `financials` (`{period_label}` `display_tier="visible"` Core Statements, Single-Statement Segments & Leverage)

- Call `get_mapped_financials(ticker=[TICKER], statement_type=["income_statement", "balance_sheet", "cashflow_statement"], series="quarterly", display_tier="visible", include_derived=True, start_year=..., start_quarter=...)` paired with `get_standardized_financials(ticker=[TICKER], series="quarterly", include_derived=True, start_year=..., start_quarter=...)` (calling follow-up single-statement `get_mapped_financials(ticker=[TICKER], statement_type=["income_statement"], series="quarterly", display_tier="all", include_derived=True, start_year=..., start_quarter=...)` or `include_unmapped=True` / `metric_keys=[...]` / `get_company_schemas(ticker=[TICKER])` ONLY if segment or disaggregated breakdown rows are missing from `display_tier="visible"`). When `latest_earnings_release` is ahead of `latest_financials` (skip `get_company_kpis(..., is_gaap=True)` here when `latest_financials` is already current), bridge `{period_label}` from `get_earnings_calendar(ticker=[TICKER], status="reported")`, `get_company_kpis(ticker=[TICKER], is_gaap=True, start_year=fiscal_year, start_quarter=fiscal_quarter)`, and `search_sec_filings(ticker=[TICKER], accession_number=..., scope="exhibits", search_text=..., limit=6, max_chars_per_hit=7000)` / `get_sec_filing(accession_number=..., include_exhibits=True, exhibits=[...], start_char=0, max_chars=20000)` (pass `start_char`/`max_chars` without `exhibits` when slicing a primary `10-K`/`10-Q`/`DEF 14A` body (`main.md`), and pass `include_exhibits=True, exhibits=[...]`—inspecting `exhibit_index` (`document` and `char_count`) or chunk `doc=` headers first because exhibit filenames vary across filers (`EX-99.htm`, `EX-99.1.htm`, `EX-99.2.htm`)—whenever slicing a Filing Exhibit (`exhibits=[...]` omits `main.md`, while slicing without `exhibits` omits exhibits)).
- Checkpoint 4–6Q income statement, cash flow (`capex >= 0`, `free_cash_flow = operating_cash_flow - capex`), segment/geographic breakdowns, GAAP vs. non-GAAP items, and balance sheet (`net_debt_to_ttm_ebitda`, `shares_basis`) tables anchored on `{period_label}` to `scratch/financials.md`.

#### Track 2 — `kpis-guidance` (8Q Operating KPIs, Unit Economics & Guidance / Consensus Beat/Miss)

- Call `get_company_kpis(ticker=[TICKER], start_year=..., start_quarter=...)` (exact `8Q` inclusive window; consuming `canonical_kpi_key`, `kpi_name`, `reported_kpi_name`, normalized `unit` including `"usd_per_unit"`, `is_discontinued`, `last_reported_period`, `filed_at`, reconciling historical naming aliases into continuous multi-quarter series), 1 `get_company_guidance(ticker=[TICKER], start_year=..., start_quarter=..., target_start_year=fiscal_year - 1, target_end_year=fiscal_year + 1)` call (never repeat across overlapping windows; consuming `{ticker, scorecard, guidance}` including `scorecard`, `canonical_metric_key`, `revision_direction`, `prior_midpoint`, `revision_delta_pct`, `midpoint`, `beat_miss_abs`, `beat_miss_pct`, `evaluation_filing_type`, `evaluation_filed_at`), and 1 `get_earnings_calendar(ticker=[TICKER], status="all", start_year=..., start_quarter=...)` call (`revenue_surprise_pct`, `eps_surprise_pct`).
- Checkpoint 6–8Q KPI trend tables, unit economics, `{period_label}` actuals vs. prior guidance, and newly issued forward guidance to `scratch/kpis-guidance.md`.

#### Track 3 — `transcript` (`{period_label}` Call Commentary, Themes & Q&A)

- Call `get_earnings_themes(ticker=[TICKER], start_year=..., start_quarter=...)` (consuming `{ticker, theme_rollups, themes}` including `lifecycle_status`, `sentiment_delta`, `mention_delta`, `theme_category`, and speaker-attributed `key_quotes`), `list_earnings_transcripts(ticker=[TICKER], start_year=..., start_quarter=...)`, and `get_earnings_transcript(ticker=[TICKER], fiscal_year=fiscal_year, fiscal_quarter=fiscal_quarter, section="all")` (`ticker` as `list[str]`, narrowing via `section="prepared_remarks"|"qa"` and `speaker=[...]`; if `{period_label}` is not yet indexed under that fiscal label, call `get_earnings_transcript(ticker=[TICKER])` for the latest call and run 1–2 consolidated `search_earnings_transcripts(..., max_chars_per_hit=4000)` queries).
- Checkpoint 4–6+ verbatim speaker-attributed blockquotes across `Growth Strategy`, `Margin & Efficiency`, `Macro & Market`, and `Capital Allocation` plus Q&A highlights to `scratch/transcript.md`.

#### Track 4 — `filings-insiders` (`{period_label}` Earnings 8-K, 10-Q/10-K Schedules & Insider Trades)

- Call `get_eight_k_categories(ticker=[TICKER], start_year=..., start_quarter=...)` and `list_sec_filings(ticker=[TICKER], filing_types=["8-K", "10-Q", "10-K"], start_year=..., start_quarter=...)`.
- Run one `search_sec_filings(ticker=[TICKER], accession_number=..., scope="exhibits", search_text="Adjusted EBITDA non-GAAP reconciliation segment results operating statistics regional revenue", limit=5, max_chars_per_hit=7000)` call on `{period_label}` `8-K` exhibits and one `search_sec_filings(ticker=[TICKER], filing_types=["10-Q", "10-K"], scope="all", search_text="non-GAAP reconciliation segment geographic restructuring debt refinancing share repurchases", limit=5, max_chars_per_hit=7000)` call, plus at most 1 selective `get_sec_filing(accession_number=..., start_char=0, max_chars=15000)` call (pass `start_char`/`max_chars` without `exhibits` when slicing a primary `10-K`/`10-Q`/`DEF 14A` body (`main.md`), and pass `include_exhibits=True, exhibits=[...]`—inspecting `exhibit_index` (`document` and `char_count`) or chunk `doc=` headers first because exhibit filenames vary across filers (`EX-99.htm`, `EX-99.1.htm`, `EX-99.2.htm`)—whenever slicing a Filing Exhibit (`exhibits=[...]` omits `main.md`, while slicing without `exhibits` omits exhibits)).
- Call `get_insider_transactions(ticker=[TICKER], start_date="YYYY-MM-DD", include_summary=True, exclude_routine=True, role_filter="all", limit=25)` over the trailing 12 months (filtering `is_tax_withholding=True` and routine awards server-side while consuming full-window `Page.summary` `tax_withholding_count` / `tax_withholding_value`, `is_10b5_1`, and collapsing same-day 10b5-1 tranches). Survey host web search if available for post-earnings stock reaction, sell-side PT/rating revisions (`Old -> New, $PT`, `Outlet — Short Headline`), and any post-quarter-end capital-allocation events (special dividends paid, bond issuances, M&A closings affecting pro-forma cash/net-debt), and checkpoint all tables to `scratch/filings-insiders.md`.

**Done when:** All 4 tracks (`financials`, `kpis-guidance`, `transcript`, `filings-insiders`) have checkpointed `scratch/{track-slug}.md` and returned `<1,500`-char completion digests.

### Step 3 — Read Scratchpads & Synthesize Deliverable

Read all 4 `scratch/{track-slug}.md` files in parallel via `read_file`, review [`./references/deliverable-spec.md`](./references/deliverable-spec.md) and Sections 3–4 of [`../../references/conventions.md`](../../references/conventions.md), and assemble `# {TICKER} — {period_label} Earnings Review`:

1. **`## Executive Summary`** (**200–400 words**, strictly neutral, grounded solely in the Deliverable):
   - **Bottom Line**: 2-3 sentences stating the {period_label} headline print outcome, beat/miss vs. guidance, and key forward inflection.
   - **Headline Metrics**: Compact Markdown table (5-8 rows max) displaying the decisive exact unrounded {period_label} actuals, QoQ/YoY % changes, and forward guidance figures from the report.
   - **Key Takeaways / Watch Items**: 3–5 tight, data-cited bullets covering the beat/miss drivers, forward guidance delta, and key post-print watch items.
2. **Full 11-Section Deliverable** following [`./references/deliverable-spec.md`](./references/deliverable-spec.md).

**Done when:** Every disclosed segment, ≥3Q material KPI, and guided metric vs. actual is included; all 11 Deliverable sections and `## Executive Summary` are present; `mermaid` `xychart-beta` charts visualize key multi-quarter KPI/segment trends; every major data section pairs its table/chart with 2–4 analytical sentences; zero calculable cells are blank; absent disclosures are stated in one explicit sentence; and prose stays strictly neutral.

### Step 4 — Deliver Output

Follow Section 5 of [`../../references/conventions.md`](../../references/conventions.md):

- Save the combined document to `reports/{YYYYMMDDHHMMSS}-{TICKER}-earnings-review.md` (falling back to `./{YYYYMMDDHHMMSS}-{TICKER}-earnings-review.md` if directory creation fails, or rendering in chat if file-writing tools are unavailable).
- When the user asks to export all phases or intermediate tracks, also write flat sibling files `{dir}/{YYYYMMDDHHMMSS}-{TICKER}-earnings-review-{track-slug}.md` (`financials`, `kpis-guidance`, `transcript`, `filings-insiders`) stamped with the identical `YYYYMMDDHHMMSS` timestamp.
- Reply in chat with the three-part **Executive Summary** and a clickable Markdown link to the saved report file.
