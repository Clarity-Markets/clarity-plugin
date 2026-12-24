# Clarity Plugin

Official **Client Plugin** connecting **Antigravity**, **Claude Code**, **Gemini CLI**, **Cursor**, **Claude**, and **ChatGPT** to Clarity's remote MCP server (`https://api.clarity-markets.com/mcp`) over Streamable HTTP + OAuth.

No API keys or local servers required — authentication, **Plans**, **Capabilities**, and **Credits** are handled via Clarity OAuth.

---

## Install

### Antigravity
```bash
agy plugin install https://github.com/Clarity-Markets/clarity-plugin
```

### Claude Code
```bash
/plugin marketplace add Clarity-Markets/clarity-plugin
/plugin install clarity-markets@clarity-markets
```
*(Or connect MCP-only via CLI: `claude mcp add --transport http clarity https://api.clarity-markets.com/mcp`)*

### Gemini CLI
```bash
gemini extensions install https://github.com/Clarity-Markets/clarity-plugin
```

### Cursor
Click to install Clarity MCP directly in Cursor:

[![Add Clarity to Cursor](https://cursor.com/deeplink/mcp-install-dark.svg)](https://cursor.com/install-mcp?name=clarity&config=eyJ1cmwiOiJodHRwczovL2FwaS5jbGFyaXR5LW1hcmtldHMuY29tL21jcCJ9)

### Claude (Web / Desktop) & ChatGPT
- **Remote MCP Server URL**: `https://api.clarity-markets.com/mcp` *(add `?widgets=1` to opt into interactive UI widgets)*
- **Authentication**: OAuth 2.0 (automatic RFC 9728 discovery)

---

## Bundled Agentic Skills

This Client Plugin bundles the following standalone **Agentic Skills** under [`skills/`](./skills/) (automatically discovered by Antigravity, Claude Code, and Gemini CLI):

| Skill | What It Covers | Example Prompt |
|---|---|---|
| `daily-briefing` | Daily ticker status briefing from Clarity MCP covering price action, upcoming earnings countdown, 7-14 day SEC filings and 8-K events, insider trades, guidance updates, and a 2-quarter financial snapshot. Use for morning status checks, watchlist monitoring, or checking what happened recently on a stock. | "Give me a daily briefing on AAPL" |
| `earnings-prep` | Pre-earnings preparation briefing on a single ticker from Clarity MCP combining 4-6 quarter financial and KPI trajectories, guidance accuracy, next-quarter income statement and KPI forecasts, attributed transcript commentary, post-earnings filings and catalysts, and 7-10 earnings call questions. Use ahead of an upcoming earnings release, call preparation, or pre-print expectation setup. | "Prepare an earnings prep briefing for COST" |
| `earnings-review` | Post-earnings print review on a single ticker from Clarity MCP anchored on the latest reported quarter, covering QoQ and YoY financial results, GAAP vs. non-GAAP reconciliations, segment and KPI trends, actuals vs. prior guidance beat/miss, new forward guidance, attributed call commentary, 8-K/10-Q/10-K schedules, and insider trades. Use to review a just-reported quarter, break down an earnings release or call, or evaluate a beat/miss and guidance update. | "Run an earnings review on AVGO's latest quarter" |
| `comparative-analysis` | Side-by-side institutional peer comparison across 3-5 public companies from Clarity MCP covering standardized multi-quarter financials, growth and margin trajectories, overlapping and company-specific KPIs, balance sheet and FCF health, guidance credibility, and transcript themes (auto-selecting 2-4 direct peers when comparison tickers are omitted). Use to compare peers, benchmark a ticker against competitors, or evaluate relative sector positioning. | "Compare MSFT against AMZN, GOOGL, and ORCL" |
| `company-deep-dive` | Initiation-style fundamental deep dive on a single ticker from Clarity MCP fanned out across 5 balanced tracks covering 8-12 quarter core statements, 8-quarter segments and footnotes, operating KPIs and unit economics, margin evolution, cash flow and capital allocation, governance and compensation, guidance track record, transcript themes, and 10-K risks. Use for fundamental deep dives, new watchlist coverage, or multi-year company reviews. | "Run a company deep dive on NVDA" |

> Skills gracefully adapt to your Clarity **Plan** — if a section requires a higher **Capability** (such as `mcp.governance` in `company-deep-dive`), your agent completes the remaining sections and notes the upgrade option.

---

## Verify Connection

After installing and approving Clarity OAuth in your browser, ask your agent:

> *"Check my Clarity account status using the `me` tool."*

Manage your **Plan**, **Credits**, **Organizations**, and connected MCP clients anytime at [clarity-markets.com/account/profile/billing](https://clarity-markets.com/account/profile/billing).
