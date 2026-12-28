# B2B Public Data MCP Servers (Pure-HTTP, Sub-Second, Zero-PII)

A curated collection of 5 production **Model Context Protocol (MCP)** servers for **B2B lead generation, public procurement intelligence, healthcare clinic prospecting, and SaaS ecosystem research** — built on pure-HTTP official government & marketplace APIs (zero headless browser overhead, `< 5s` Standby MCP SLA, strict Zod validation, zero personal PII).

Hosted on Apify Standby MCP for instant zero-infrastructure connection from **Claude Desktop, Cursor, Windsurf, n8n, Make, and LangGraph**.

## Live MCP Servers

| MCP Server | Vertical | Official Data Sources | Standby Latency (10 items) | Apify Store & Docs |
| :--- | :--- | :--- | :---: | :--- |
| **US 6-City Building & Solar Permits MCP** | Solar / Commercial Construction Leads | Austin, Chicago, San Francisco, NYC DOB, Seattle, Dallas Open Data | `3.4s` | [Launch on Apify](https://apify.com/pearlescent_sugarpine/us-building-solar-permits-mcp) |
| **US Federal Government Contracts MCP** | US GovCon & Prime Awards | USASpending.gov API v2 | `0.76s` | [Launch on Apify](https://apify.com/pearlescent_sugarpine/us-federal-gov-contracts-mcp) |
| **EU TED Public Procurement Tenders MCP** | Pan-European Government Tenders | TED Europa Search API v3 (27 EU + EEA) | `0.67s` | [Launch on Apify](https://apify.com/pearlescent_sugarpine/eu-ted-procurement-tenders-mcp) |
| **US Specialty Medical & Dental Clinics NPI MCP** | Healthcare B2B Prospecting | CMS NPPES NPI API v2.1 (Type-2 Orgs Only) | `0.51s` | [Launch on Apify](https://apify.com/pearlescent_sugarpine/us-specialty-clinics-npi-mcp) |
| **Atlassian Marketplace Apps & Intel MCP** | SaaS Competitive Intelligence | Atlassian Marketplace REST v2 | `1.51s` | [Launch on Apify](https://apify.com/pearlescent_sugarpine/atlassian-marketplace-intel-mcp) |

## Instant MCP Configuration (`mcp.json` for Claude Desktop / Cursor / Windsurf)

```json
{
  "mcpServers": {
    "us-building-solar-permits": {
      "url": "https://pearlescent-sugarpine--us-building-solar-permits-mcp.apify.actor/mcp",
      "headers": { "Authorization": "Bearer YOUR_APIFY_TOKEN" }
    },
    "us-federal-gov-contracts": {
      "url": "https://pearlescent-sugarpine--us-federal-gov-contracts-mcp.apify.actor/mcp",
      "headers": { "Authorization": "Bearer YOUR_APIFY_TOKEN" }
    },
    "eu-ted-procurement-tenders": {
      "url": "https://pearlescent-sugarpine--eu-ted-procurement-tenders-mcp.apify.actor/mcp",
      "headers": { "Authorization": "Bearer YOUR_APIFY_TOKEN" }
    },
    "us-specialty-clinics-npi": {
      "url": "https://pearlescent-sugarpine--us-specialty-clinics-npi-mcp.apify.actor/mcp",
      "headers": { "Authorization": "Bearer YOUR_APIFY_TOKEN" }
    },
    "atlassian-marketplace-intel": {
      "url": "https://pearlescent-sugarpine--atlassian-marketplace-intel-mcp.apify.actor/mcp",
      "headers": { "Authorization": "Bearer YOUR_APIFY_TOKEN" }
    }
  }
}
```

## Ready-to-Import n8n Automation Templates

Import any JSON file from `n8n-templates/` directly into n8n:
1. `n8n-templates/daily-us-solar-permits-leads.json` — Daily US 6-city solar & commercial remodel permit lead feed.
2. `n8n-templates/daily-us-eu-gov-tenders-monitor.json` — Combined US Federal + EU TED daily procurement tender monitor.
3. `n8n-templates/weekly-dental-clinics-npi-prospecting.json` — Weekly US Type-2 specialty medical & dental clinic prospecting list.

## Compliance & Billing Guarantee

- **Zero Personal PII**: Only public commercial, municipal, and corporate registry records.
- **Zero-Waste Pay-Per-Event**: Records are validated via Zod and persisted *before* charging; empty queries or upstream errors incur `$0` extraction fees.
