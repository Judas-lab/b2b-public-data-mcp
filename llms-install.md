# LLM Installation Guide (Cline / Claude / Cursor)

To connect the JudasLabs B2B Public Registry MCP tools, add this remote Streamable HTTP MCP server entry:

```json
{
  "mcpServers": {
    "judaslabs-b2b-data": {
      "url": "https://mcp.apify.com/?tools=actors,docs,judaslabs/eu-ted-tenders-scraper,judaslabs/fda-510k-recalls-intelligence,judaslabs/nppes-npi-doctors-clinics-leads,judaslabs/usaspending-federal-contracts-scraper,judaslabs/sec-edgar-filings-insider-scraper"
    }
  }
}
```

When prompted in the browser, sign in via Apify OAuth (free account includes $5/month platform credits), or supply `Authorization: Bearer <APIFY_API_TOKEN>`.
