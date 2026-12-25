---
name: comparative-analysis
description: Side-by-side institutional peer comparison across 3-5 public companies from Clarity MCP covering standardized multi-quarter financials, growth and margin trajectories, overlapping and company-specific KPIs, balance sheet and FCF health, guidance credibility, and transcript themes (auto-selecting 2-4 direct peers when comparison tickers are omitted). Use to compare peers, benchmark a ticker against competitors, or evaluate relative sector positioning.
---

# Comparative Analysis

- Read [`../../references/conventions.md`](../../references/conventions.md) before querying Clarity MCP or formatting output for the 35-tool parameter cheat-sheet (do **not** call `read_file` on `.json` tool schemas for documented parameters), Step 0 Skill Run reuse rules, spilled-file `read_file`-only hygiene (never `run_command`), `scratch/{track-slug}.md` checkpointing + `<1,500`-char `send_message` digests, exact unrounded `\$`-escaped figures, `mermaid` `xychart-beta` rules, institutional neutrality, Executive Summary rules, and `reports/` file delivery.
- Read [`./references/deliverable-spec.md`](./references/deliverable-spec.md) before synthesizing the report for the required 10 Deliverable sections, parallel per-company table columns, bolded row leaders, multi-series chart placements, quote counts, and 2–4 sentence commentary bounds.

## Workflow

### Step 1 — Resolve Primary Ticker, Auto-Select Missing Peers, Batch Anchor & Check Recent Skill Runs (Step 0)

1. Normalize primary `{TICKER}` to uppercase (e.g., `CRM`). Ask the user for a primary ticker before calling tools if none was provided.
2. Resolve `compare_tickers` (`COMPARE_TICKERS`):
   - **Provided by user**: Normalize all comparison tickers to uppercase, deduplicating and excluding `{TICKER}`.
   - **Omitted by user**: Call `get_overview(ticker=[TICKER])` to confirm `{TICKER}`'s business model and sector/industry positioning, optionally call `screen_companies` by sector, industry, valuation, or keyword `query` to discover comparable peers (checking `coverage_tier == "full"` before drilling into SEC filings or earnings transcripts), then **automatically select and explicitly state 2–4 direct public peers** (`COMPARE_TICKERS`) with comparable business models—proceeding immediately without pausing for user confirmation.
3. Build `ALL_TICKERS = [ticker, *compare_tickers]` and issue the anchor calls in parallel:
   - `get_fiscal_anchor(ticker=ALL_TICKERS)` — resolve every company's `latest_reported_period` `(fiscal_year, fiscal_quarter)` and post-`8-K` bridge status in one batched call.
   - `get_overview(ticker=ALL_TICKERS)` — fetch `snake_case` baseline descriptions, sector/industry, `market_cap`, `pe_ratio`, and 52-week context across the peer group.
4. **Step 0 — Check & Reuse Recent Programmatic Skill Runs** (per [`../../references/conventions.md`](../../references/conventions.md) Section 2): Right after `get_fiscal_anchor`, call `list_skill_runs(ticker=[TICKER], skill_id="comparative_analysis")` (and optionally omit `skill_id` to check recent `company_deep_dive` or `earnings_review` runs on `{TICKER}` and peers as supporting context). If a completed run matches the target **Reported Fiscal Period** across `ALL_TICKERS` and is within the **14-day** freshness window, fetch it via `get_skill_run(run_id=...)` and check `list_sec_filings` / `list_earnings_transcripts` after `completed_at`: reuse it directly (noting `completed_at` and `run_id`) if nothing newer landed, or run a targeted **delta update** fetching only new disclosures if filings/transcripts landed since `completed_at`. If the user explicitly asks to run anyway, honor their choice to either **(a) delta-update** from the prior Skill Run or **(b) generate a totally fresh** report.
5. Set `start_year = min(fiscal_year across ALL_TICKERS) - 1`, `start_quarter = 1` across quarter-bounded tools (`include_derived=True` on financial pulls; `target_start_year = min(fiscal_year across ALL_TICKERS) - 1`, `target_end_year = max(fiscal_year across ALL_TICKERS) + 1` on `get_company_guidance`).

**Done when:** `{TICKER}`, `COMPARE_TICKERS`, `ALL_TICKERS = [ticker, *compare_tickers]`, per-company anchor quarters, and unified bounds are established.

### Step 2 — Execute 4 Batched Multi-Ticker Research Tracks

- **Multi-ticker array batching**: Pass `ticker=ALL_TICKERS` (`[ticker, *compare_tickers]`) in single multi-ticker array calls across every track rather than repeating per-ticker round-trips.
- **MCP-capable subagent fan-out**: Dispatch the 4 batched tracks (`financials`, `kpis`, `guidance`, `transcripts`) below in parallel **only when the host provides subagents that inherit `clarity` MCP tool access** (preferring a single parallel workflow barrier when available; never dispatch read-only codebase or filesystem explorer subagents that lack `clarity` MCP tools). Pass self-contained track briefs with `ALL_TICKERS`, per-company anchor periods, any post-`8-K` accession numbers, and `start_year`/`start_quarter` bounds to each subagent, instructing it to:
  1. Call Clarity MCP tools directly using the inlined parameters—do **not** call `read_file` on lazy `.json` MCP tool schema files or re-read `SKILL.md`, `conventions.md`, or `deliverable-spec.md`.
  2. Inspect any spilled tool output files strictly with `read_file` (`StartLine`/`EndLine` or `ByteOffset`—never shell `run_command`).
  3. Checkpoint extracted Markdown tables, server-derived growth/margin/TTM/rollup cells, and verbatim attributed quotes in two bounded stages (`write_file` then `Append=True` / `edit_file`) to `scratch/{track-slug}.md` so no turn crosses the 5-minute prompt-cache TTL.
  4. Finish in a single turn by returning **only** the `scratch/{track-slug}.md` file path and a `<1,500`-character completion digest as the final reply (or calling `send_message` in the **same turn** as the final `write_file` when required by the host—never dumping full multi-table reports inline).
- **Single-agent batched fallback**: When MCP-capable subagents are unavailable, execute the same 4 batched tracks (`financials`, `kpis`, `guidance`, `transcripts`) via parallelized MCP tool-call batches in the lead agent.

#### Track 1 — `financials` (Cross-Company Standardized & `MappedStatementPivot` Financials)

- Call `get_overview(ticker=ALL_TICKERS)` and `get_price(ticker=ALL_TICKERS, timeframe="1y", interval="1wk", include_bars=False)` once (for Relative Valuation & Total Return: Market Cap, 1Y Return, % off 52W High, Forward/Trailing P/E, EV/EBITDA, EV/Sales, Dividend Yield, Avg Street PT), plus batched `get_standardized_financials(ticker=ALL_TICKERS, series="quarterly", include_derived=True, start_year=..., start_quarter=1)` paired with `get_mapped_financials(ticker=ALL_TICKERS, statement_type=["income_statement", "balance_sheet", "cashflow_statement"], series="quarterly", display_tier="visible", include_derived=True, start_year=..., start_quarter=1)` (calling single-statement `display_tier="all"` / `include_unmapped=True` / `metric_keys=[...]` selectively only if a peer's RPO, deferred revenue, or segment breakdown is absent from `display_tier="visible"`). ONLY for peers with `latest_earnings_release` ahead of `latest_financials` (skip `get_company_kpis(..., is_gaap=True)` here for peers whose `10-Q`/`10-K` financials are already current), bridge via `get_earnings_calendar(ticker=[...], status="reported")`, `get_company_kpis(ticker=[...], is_gaap=True, start_year=..., start_quarter=...)`, and `search_sec_filings(ticker=[...], accession_number=..., scope="exhibits", search_text=..., limit=6, max_chars_per_hit=7000)` / `get_sec_filing(accession_number=..., include_exhibits=True, exhibits=[...], start_char=0, max_chars=20000)` (pass `start_char`/`max_chars` without `exhibits` when slicing a primary `10-K`/`10-Q`/`DEF 14A` body (`main.md`), and pass `include_exhibits=True, exhibits=[...]`—inspecting `exhibit_index` (`document` and `char_count`) or chunk `doc=` headers first because exhibit filenames vary across filers (`EX-99.htm`, `EX-99.1.htm`, `EX-99.2.htm`)—whenever slicing a Filing Exhibit (`exhibits=[...]` omits `main.md`, while slicing without `exhibits` omits exhibits)).
- Checkpoint parallel 4–6Q per-company income statement, growth, margin, balance sheet (`net_debt`, `net_debt_to_ttm_ebitda`), and TTM cash flow (`capex >= 0`, `free_cash_flow = operating_cash_flow - capex`, `dividends_paid >= 0`, `share_repurchases >= 0`, noting `shares_basis`) tables to `scratch/financials.md`.

#### Track 2 — `kpis` (Overlapping & Company-Specific Operating KPIs)

- Call `get_company_kpis(ticker=ALL_TICKERS, start_year=..., start_quarter=1)` (consuming `canonical_kpi_key`, `kpi_name`, `reported_kpi_name`, `is_gaap`, normalized `unit` including `"usd_per_unit"`, `is_discontinued`, `last_reported_period`, and `filed_at`, reconciling historical naming aliases into continuous multi-quarter series and flagging discontinued KPIs).
- Partition into (1) **Overlapping active KPIs** (`is_discontinued=False`) reported by 2+ peers in parallel 4–6Q tables and (2) **Company-specific KPIs** + cross-company definitional nuances, checkpointing to `scratch/kpis.md`.

#### Track 3 — `guidance` (Cross-Peer Guidance Credibility, Consensus & Forward Expectations)

- Call `get_company_guidance(ticker=ALL_TICKERS, start_year=..., start_quarter=1, target_start_year=..., target_end_year=...)` (with optional `target_start_quarter`/`target_end_quarter`, `target_period_kind="quarter"|"annual"|"multi_year"|"long_term"`, `canonical_metric_key`, or `latest_only=True`; consuming `{ticker, scorecard, guidance}` including `scorecard` `beat_rate`/`beat_or_met_rate`/`by_metric`, `revision_direction`, `prior_midpoint`, `revision_delta_pct`, `midpoint`, `beat_miss_abs`, `beat_miss_pct`, `evaluation_filing_type`, `evaluation_filed_at`, `filed_at`) and `get_earnings_calendar(ticker=ALL_TICKERS, status="all", start_year=..., start_quarter=1)` (`eps_surprise_pct`, `revenue_surprise_pct`, upcoming dates).
- Checkpoint per-company `beat_miss_pct` / `beat_miss_abs` accuracy summaries, consensus surprise fallbacks, recent raises/cuts, and standing forward guidance tables to `scratch/guidance.md`.

#### Track 4 — `transcripts` (Cross-Company Earnings Themes & Verbatim Quotes)

- Call `get_earnings_themes(ticker=ALL_TICKERS, start_year=..., start_quarter=1)` (consuming per-ticker `{ticker, theme_rollups, themes}` envelopes with `theme_category`, `lifecycle_status`, `sentiment_delta`, `mention_delta`, and speaker-attributed `key_quotes` to compare peer narratives) followed by **2–3 consolidated batched** `search_earnings_transcripts(ticker=ALL_TICKERS, search_text=..., start_year=..., start_quarter=1, max_chars_per_hit=4000)` queries covering `Growth Outlook` + `Competitive Dynamics`, `Margin Trajectory` + `Capital Allocation`, and `Macro / Industry Outlook` (using `get_earnings_transcript(ticker=[PEER], fiscal_year=..., fiscal_quarter=..., section="prepared_remarks"|"qa", speaker=...)` selectively only if one peer lacks hits).
- Extract **1–2 verbatim speaker-attributed blockquotes per company** and checkpoint consensus vs. divergence notes to `scratch/transcripts.md`.

**Done when:** All 4 batched tracks (`financials`, `kpis`, `guidance`, `transcripts`) have checkpointed `scratch/{track-slug}.md` and returned `<1,500`-char completion digests.

### Step 3 — Read Scratchpads & Synthesize Deliverable

Read all 4 `scratch/{track-slug}.md` files in parallel via `read_file`, review [`./references/deliverable-spec.md`](./references/deliverable-spec.md) and Sections 3–4 of [`../../references/conventions.md`](../../references/conventions.md), and assemble `# {TICKER} vs Peers — Comparative Analysis`:

1. **`## Executive Summary`** (**200–400 words**, strictly neutral, grounded solely in the Deliverable):
   - **Bottom Line**: 2-3 sentences stating the headline relative-positioning conclusion across {TICKER} and {COMPARE_TICKERS}.
   - **Headline Metrics**: Compact side-by-side Markdown table (5-8 rows max, one column per company) displaying the decisive exact unrounded figures from the report (**bold** row leaders).
   - **Key Takeaways / Watch Items**: 3–5 tight, data-cited bullets naming peer leaders and laggards across revenue growth, margin profile, balance sheet strength, and guidance credibility.
2. **Full 10-Section Deliverable** following [`./references/deliverable-spec.md`](./references/deliverable-spec.md).

**Done when:** Every comparison table uses parallel per-company columns and marks each row's top performer in **bold**; multi-series `mermaid` `xychart-beta` charts overlay 4–6 quarter growth and margin trajectories across all peers; all 10 Deliverable sections and `## Executive Summary` are present; every major data section pairs its table/chart with 2–4 analytical sentences; zero calculable cells are blank; absent disclosures are stated in one explicit sentence; and prose stays strictly neutral.

### Step 4 — Deliver Output

Follow Section 5 of [`../../references/conventions.md`](../../references/conventions.md):

- Save the combined document to `reports/{YYYYMMDDHHMMSS}-{TICKER}-comparative-analysis.md` using uppercase primary `{TICKER}` (falling back to `./{YYYYMMDDHHMMSS}-{TICKER}-comparative-analysis.md` if directory creation fails, or rendering in chat if file-writing tools are unavailable).
- When the user asks to export all phases or intermediate tracks, also write flat sibling files `{dir}/{YYYYMMDDHHMMSS}-{TICKER}-comparative-analysis-{track-slug}.md` (`financials`, `kpis`, `guidance`, `transcripts`) stamped with the identical `YYYYMMDDHHMMSS` timestamp.
- Reply in chat with the three-part **Executive Summary** and a clickable Markdown link to the saved report file.
