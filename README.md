# Clarity Plugin

Official thin client plugin connecting **Antigravity**, **Claude Code**, **Cursor**, **Claude**, and **ChatGPT** to Clarity's remote MCP server (`https://api.clarity-markets.com/mcp`) over Streamable HTTP + OAuth.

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
/plugin install clarity@clarity-markets
```
*(Or connect directly via CLI: `claude mcp add --transport http clarity https://api.clarity-markets.com/mcp`)*

### Cursor
Click to install directly in Cursor:

[![Add Clarity to Cursor](https://cursor.com/deeplink/mcp-install-dark.svg)](https://cursor.com/install-mcp?name=clarity&config=eyJ1cmwiOiJodHRwczovL2FwaS5jbGFyaXR5LW1hcmtldHMuY29tL21jcCJ9)

### Claude (Web / Desktop) & ChatGPT
- **Remote MCP Server URL**: `https://api.clarity-markets.com/mcp`
- **Authentication**: OAuth 2.0 (automatic RFC 9728 discovery)

---

## Verify Connection

After installing and approving Clarity OAuth in your browser, ask your agent:

> *"Check my Clarity account status using the `me` tool."*

Manage your **Plan**, **Credits**, **Organizations**, and connected MCP clients anytime at [clarity-markets.com/account/profile/billing](https://www.clarity-markets.com/account/profile/billing).
