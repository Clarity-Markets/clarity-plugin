# Clarity Markets Plugin for Claude

Official Claude plugin connecting Claude and Claude Code to Clarity Markets' remote MCP server (`https://api.clarity-markets.com/mcp`) over Streamable HTTP with OAuth 2.0 sign-in.

## Overview

Clarity Markets provides institutional-grade, read-only public-company financial data and corporate intelligence through 35 structured MCP tools covering standardized and as-reported quarterly financials, SEC filings (`10-K`, `10-Q`, `8-K`, `DEF 14A`, `SC 13D`/`13G`, `13F-HR`), earnings call transcripts, operating KPIs, management guidance vs. actuals, corporate governance, executive compensation, and Form 4 insider transactions.

## Install

### Claude Directory
Install **Clarity Markets** directly from the Claude plugin directory and sign in via Clarity OAuth when prompted.

### Claude Code Marketplace
```bash
/plugin marketplace add Clarity-Markets/clarity-plugin
/plugin install clarity-markets@clarity-markets
```

## Bundled Research Skills

This plugin bundles five institutional equity research skills under `skills/`:

| Skill | What It Covers | Example Prompt |
|---|---|---|
| `daily-briefing` | Daily ticker status briefing covering price action, upcoming earnings countdown, 7-14 day SEC filings and 8-K events, insider trades, guidance updates, and a 2-quarter financial snapshot. | "Give me a daily briefing on AAPL" |
| `earnings-prep` | Pre-earnings preparation briefing combining 4-6 quarter financial and KPI trajectories, guidance accuracy, next-quarter forecasts, attributed transcript commentary, post-earnings catalysts, and 7-10 earnings call questions. | "Prepare an earnings prep briefing for COST" |
| `earnings-review` | Post-earnings review anchored on the latest reported quarter covering QoQ/YoY results, GAAP vs. non-GAAP reconciliations, segment and KPI trends, actuals vs. prior guidance, new forward guidance, and call commentary. | "Run an earnings review on AVGO's latest quarter" |
| `comparative-analysis` | Side-by-side institutional peer comparison across 3-5 public companies covering standardized financials, growth and margin trajectories, KPIs, balance sheet health, guidance credibility, and transcript themes. | "Compare MSFT against AMZN, GOOGL, and ORCL" |
| `company-deep-dive` | Initiation-style fundamental deep dive covering 8-12 quarter core statements, 8-quarter segments and footnotes, operating KPIs, margin evolution, capital allocation, governance, guidance track record, and 10-K risks. | "Run a company deep dive on NVDA" |

## Verify Connection

After installing and approving Clarity OAuth in your browser, ask Claude:

> *"Check my Clarity account status using the `me` tool."*

Manage your account, plans, and connected clients at [clarity-markets.com/account/profile/billing](https://clarity-markets.com/account/profile/billing).
