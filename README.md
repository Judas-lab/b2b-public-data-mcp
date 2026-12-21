# B2B Public Registry, GovCon, FDA, NPI & SEC EDGAR MCP Server Suite

Connect **Claude Desktop, Claude Code, Cursor, VS Code Copilot, ChatGPT, and Cline** to 5 live, zero-proxy public registry and regulatory intelligence APIs via the hosted **Apify MCP Server** (Streamable HTTP + OAuth or API token).

- **Hosted Remote MCP Endpoint**: `https://mcp.apify.com/?tools=actors,docs,judaslabs/eu-ted-tenders-scraper,judaslabs/fda-510k-recalls-intelligence,judaslabs/nppes-npi-doctors-clinics-leads,judaslabs/usaspending-federal-contracts-scraper,judaslabs/sec-edgar-filings-insider-scraper`
- **Live Fee & ROI Calculators**: [https://Judas-lab.github.io](https://Judas-lab.github.io)

## Included Callable MCP Data Tools

| Tool / Actor | Tool ID | Pay-Per-Event Price | What It Extracts |
| :--- | :--- | :--- | :--- |
| **[EU TED Public Tenders & Government Contracts Scraper](https://apify.com/judaslabs/eu-ted-tenders-scraper)** | `judaslabs/eu-ted-tenders-scraper` | **$2.00 / 1k** | Extract active EU public procurement tenders, buyers, CPV codes, contract values, deadlines, and PDF/XML links via official TED v3 API. |
| **[FDA 510(k) Medical Device Clearances & Recalls Scraper](https://apify.com/judaslabs/fda-510k-recalls-intelligence)** | `judaslabs/fda-510k-recalls-intelligence` | **$1.60 / 1k** | Extract live US FDA 510(k) medical device clearances and FDA recall enforcement reports across devices, drugs, and food. |
| **[US Doctors & Clinics Lead Finder (NPPES NPI Registry)](https://apify.com/judaslabs/nppes-npi-doctors-clinics-leads)** | `judaslabs/nppes-npi-doctors-clinics-leads` | **$2.00 / 1k** | Extract verified US physicians, dentists, clinics, direct practice phones, clinic decision-makers, street addresses, and state licenses. |
| **[US Federal Contracts & GovCon Awards (USAspending API)](https://apify.com/judaslabs/usaspending-federal-contracts-scraper)** | `judaslabs/usaspending-federal-contracts-scraper` | **$2.00 / 1k** | Extract awarded US federal government contracts, IDVs, grants, obligated USD values, prime contractors, and awarding agencies. |
| **[SEC EDGAR Filings, 8-K & Insider Form 4 Scraper](https://apify.com/judaslabs/sec-edgar-filings-insider-scraper)** | `judaslabs/sec-edgar-filings-insider-scraper` | **$2.00 / 1k** | Full-text Boolean search across US SEC EDGAR 8-K, 10-K, 10-Q, S-1, 13F, and Form 4 filings with direct SEC Archive document links. |

## 1-Click Setup

### Cursor (`.cursor/mcp.json`) or VS Code
```json
{
  "mcpServers": {
    "judaslabs-b2b-data": {
      "url": "https://mcp.apify.com/?tools=actors,docs,judaslabs/eu-ted-tenders-scraper,judaslabs/fda-510k-recalls-intelligence,judaslabs/nppes-npi-doctors-clinics-leads,judaslabs/usaspending-federal-contracts-scraper,judaslabs/sec-edgar-filings-insider-scraper"
    }
  }
}
```

### Claude Code CLI
```bash
claude mcp add judaslabs-b2b-data "https://mcp.apify.com/?tools=actors,docs,judaslabs/eu-ted-tenders-scraper,judaslabs/fda-510k-recalls-intelligence,judaslabs/nppes-npi-doctors-clinics-leads,judaslabs/usaspending-federal-contracts-scraper,judaslabs/sec-edgar-filings-insider-scraper" -t http
```

### Claude Desktop (`claude_desktop_config.json`)
```json
{
  "mcpServers": {
    "judaslabs-b2b-data": {
      "command": "npx",
      "args": [
        "-y",
        "mcp-remote",
        "https://mcp.apify.com/?tools=actors,docs,judaslabs/eu-ted-tenders-scraper,judaslabs/fda-510k-recalls-intelligence,judaslabs/nppes-npi-doctors-clinics-leads,judaslabs/usaspending-federal-contracts-scraper,judaslabs/sec-edgar-filings-insider-scraper"
      ]
    }
  }
}
```

### Local Stdio (`@apify/actors-mcp-server`)
```json
{
  "mcpServers": {
    "judaslabs-b2b-data": {
      "command": "npx",
      "args": [
        "-y",
        "@apify/actors-mcp-server",
        "--actors",
        "judaslabs/eu-ted-tenders-scraper,judaslabs/fda-510k-recalls-intelligence,judaslabs/nppes-npi-doctors-clinics-leads,judaslabs/usaspending-federal-contracts-scraper,judaslabs/sec-edgar-filings-insider-scraper"
      ],
      "env": {
        "APIFY_TOKEN": "YOUR_APIFY_API_TOKEN"
      }
    }
  }
}
```

## Example Agent Prompts
- *"Search active German and Austrian software public tenders published this week on EU TED and list buyers and deadlines."*
- *"Find the 20 latest US FDA 510(k) medical device clearances in radiology and export applicant companies."*
- *"Pull 50 dental clinics in Los Angeles, CA with direct practice phone numbers and clinic decision-makers from NPPES NPI."*
- *"List the largest DoD cybersecurity contract awards in 2026 from USAspending.gov."*
- *"Find all SEC Form 8-K filings mentioning 'share repurchase' filed this month."*
