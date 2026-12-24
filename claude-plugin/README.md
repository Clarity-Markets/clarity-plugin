# Clarity Markets Plugin for Claude

Official Clarity Markets plugin providing institutional-grade, read-only public-company financials, SEC filings, earnings call transcripts, and corporate intelligence in Claude via Clarity's remote MCP server.

## Overview

Clarity Markets exposes 35 structured MCP tools covering standardized and as-reported quarterly financials, SEC filings (`10-K`, `10-Q`, `8-K`, `DEF 14A`, `SC 13D`/`13G`, `13F-HR`), earnings call transcripts, operating KPIs, management guidance vs. actuals, corporate governance, executive compensation, and Form 4 insider transactions.

## Bundled Research Skills

This plugin includes five institutional equity research skills:

| Skill | What It Covers | Example Prompt |
|---|---|---|
| `daily-briefing` | Daily ticker status briefing covering price action, upcoming earnings countdown, 7-14 day SEC filings and 8-K events, insider trades, guidance updates, and a 2-quarter financial snapshot. | "Give me a daily briefing on AAPL" |
| `earnings-prep` | Pre-earnings preparation briefing combining 4-6 quarter financial and KPI trajectories, guidance accuracy, next-quarter forecasts, attributed transcript commentary, post-earnings catalysts, and 7-10 earnings call questions. | "Prepare an earnings prep briefing for COST" |
| `earnings-review` | Post-earnings review anchored on the latest reported quarter covering QoQ/YoY results, GAAP vs. non-GAAP reconciliations, segment and KPI trends, actuals vs. prior guidance, new forward guidance, and call commentary. | "Run an earnings review on AVGO's latest quarter" |
| `comparative-analysis` | Side-by-side institutional peer comparison across 3-5 public companies covering standardized financials, growth and margin trajectories, KPIs, balance sheet health, guidance credibility, and transcript themes. | "Compare MSFT against AMZN, GOOGL, and ORCL" |
| `company-deep-dive` | Initiation-style fundamental deep dive covering 8-12 quarter core statements, 8-quarter segments and footnotes, operating KPIs, margin evolution, capital allocation, governance, guidance track record, and 10-K risks. | "Run a company deep dive on NVDA" |

## Account Status & Billing

Clarity Markets provides read-only public-company market and filing data for authenticated Clarity accounts and does not execute trades or provide personalized investment advice. You can check your active account status anytime by asking Claude:

> *"Check my Clarity account status using the `me` tool."*

Manage your account, plans, and billing at [clarity-markets.com/account/profile/billing](https://clarity-markets.com/account/profile/billing).
