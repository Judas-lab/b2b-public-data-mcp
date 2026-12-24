# Public data with Apify MCP • NPI, TED, FDA, USAspending and SEC EDGAR

Search five public registries from an MCP client or copy a small JSON input into Apify. This repository is a setup guide for five hosted JudasLabs Actors. You do not need to clone the repository to preview their output.

**[Try the free demo](https://judas-lab.github.io/#try-data)** · [Estimate run costs](https://judas-lab.github.io/#registry) · [View the Actors on Apify](https://apify.com/judaslabs) · [Connect an MCP client](#connect-an-mcp-client)

## Try a search before running an Actor

1. Choose an example below. The preview runs in your browser with fictional records and a subset of the output fields. No account or API key is needed.
2. Edit the search fields and choose a result limit from 1 to 5. Open **View input JSON** to check the exact request. A sample row does not confirm a live match.
3. Use **Download sample CSV** to check headers or test an import. The duplicate and saved-ID filters are local examples of how to process results. They do not change the live request or save any history.
4. To retrieve live records, copy the input and open the matching Actor. Check the current price, input and spending limit before starting a run. A small result cap limits rows. It does not guarantee a free run. Start fees and plan-specific rates can apply.

## Ten search examples

| Open in the demo | Registry | What to check |
| --- | --- | --- |
| [Find dental clinics in Austin by NPI](https://judas-lab.github.io/#try-find-dental-clinics-in-austin-by-npi) | CMS NPPES | Build a list of dental practices by location. Filter for organizations to avoid mixing clinics with individual dentists. |
| [Find dermatologists in New York City by NPI](https://judas-lab.github.io/#try-find-dermatologists-in-new-york-city-by-npi) | CMS NPPES | Look for individual clinicians by specialty. Compare practice addresses before grouping providers into a clinic. |
| [Find German IT services notices on TED](https://judas-lab.github.io/#try-find-german-it-services-notices-on-ted) | EU TED | Start with the IT services classification and a buyer country. Inspect notice types before shortlisting buyers. |
| [Find French construction notices on TED](https://judas-lab.github.io/#try-find-french-construction-notices-on-ted) | EU TED | Review construction notices for a single market. Check the procurement documents for each lot and deadline. |
| [Find FDA 510(k) decisions for ultrasound devices](https://judas-lab.github.io/#try-find-fda-510-k-decisions-for-ultrasound-devices) | openFDA | Compare device names and applicants in recent 510(k) decisions. Confirm the product code in the source record. |
| [Check FDA food recalls for Listeria](https://judas-lab.github.io/#try-check-fda-food-recalls-for-listeria) | openFDA | Screen food recall reports for a keyword, then review the affected products, distribution and status in the source. |
| [Find US federal software contracts from the last 90 days](https://judas-lab.github.io/#try-find-us-federal-software-contracts-from-the-last-90-days) | USAspending | Find agencies awarding software contracts. Group by award ID before comparing recipients. |
| [Find MIT federal grants on USAspending](https://judas-lab.github.io/#try-find-mit-federal-grants-on-usaspending) | USAspending | Search grant awards for one recipient. Check the legal entity and agency before aggregating awards. |
| [Find share repurchase disclosures in SEC 8-K filings](https://judas-lab.github.io/#try-find-share-repurchase-disclosures-in-sec-8-k-filings) | SEC EDGAR | Search 8-K text for a quoted phrase. Inspect the document to distinguish a new authorization from prior activity. |
| [Find Apple 10-Q filings in SEC EDGAR](https://judas-lab.github.io/#try-find-apple-10-q-filings-in-sec-edgar) | SEC EDGAR | Use a ten-digit company identifier and a form type to narrow the search. Compare filing dates and reporting periods. |

### Example input for an Austin dental clinic search

Paste this into the JSON input editor for the [NPI Actor](https://apify.com/judaslabs/nppes-npi-doctors-clinics-leads) or use it as the proposed input for an MCP tool call.

```json
{
  "providerType": "NPI-2",
  "specialty": "Dentist",
  "city": "Austin",
  "state": "TX",
  "maxItems": 5
}
```

`NPI-2` selects organizations. For individual providers, choose `NPI-1`. An NPI identifies a provider or organization. It does not identify a purchasing contact. Keep identifiers as text in spreadsheets so that leading zeros survive import.

## Choose an Actor

| Actor ID | Selected output fields | Interpretation |
| --- | --- | --- |
| [judaslabs/nppes-npi-doctors-clinics-leads](https://apify.com/judaslabs/nppes-npi-doctors-clinics-leads) | `npi`, `providerName`, `primarySpecialty`, `city`, `state`, `addressPurpose` | Distinguish an individual (NPI-1) from an organization (NPI-2). Confirm the location and taxonomy in NPPES. A listing does not verify a phone number, email address or decision-maker. |
| [judaslabs/eu-ted-tenders-scraper](https://apify.com/judaslabs/eu-ted-tenders-scraper) | `noticeId`, `buyerCountry`, `title`, `cpvCodes`, `buyerName` | Check the notice type, lot and deadline on TED before treating a notice as an open opportunity. The ALL scope may include awards. |
| [judaslabs/sec-edgar-filings-insider-scraper](https://apify.com/judaslabs/sec-edgar-filings-insider-scraper) | `accessionNumber`, `formType`, `companyName`, `filingDate`, `items8K`, `cik` | Open the filing and inspect the relevant section. A search hit alone does not establish a transaction or its size. Keep the CIK as text. |
| [judaslabs/usaspending-federal-contracts-scraper](https://apify.com/judaslabs/usaspending-federal-contracts-scraper) | `awardId`, `recipientName`, `awardingAgency`, `awardAmountUsd`, `awardCategory`, `description` | Check the award ID and reporting period before comparing amounts. An award value is not a payment record. |
| [judaslabs/fda-510k-recalls-intelligence](https://apify.com/judaslabs/fda-510k-recalls-intelligence) | `recordId`, `recordType`, `productName`, `company`, `statusOrDecision` | Read the underlying FDA record for the decision, scope and latest status. A device clearance and a recall are different record types. |

## Connect an MCP client

Choose **one** setup below. The remote examples point to Apify's hosted MCP service and include the five Actor IDs. Complete authorization in your client if prompted. Check which tools are enabled before allowing calls. If you already have an MCP configuration, merge the server entry into it and keep the other entries.

**Hosted endpoint**

`https://mcp.apify.com/?tools=actors,docs,judaslabs/eu-ted-tenders-scraper,judaslabs/fda-510k-recalls-intelligence,judaslabs/nppes-npi-doctors-clinics-leads,judaslabs/usaspending-federal-contracts-scraper,judaslabs/sec-edgar-filings-insider-scraper`

### Cursor (`.cursor/mcp.json`)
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

This option uses a local Node.js installation. Replace the placeholder only in a private configuration. Keep credentials out of chat, logs and version control.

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
        "APIFY_TOKEN": "YOUR_APIFY_TOKEN"
      }
    }
  }
}
```

## Prompts for a first session

> Prepare an EU TED search for IT services in Germany using CPV 72000000, a 90-day window and at most five results. Show the input and the Actor ID. Wait for my approval before calling any tools.

> Prepare a 10-Q search for CIK 0000320193 covering 730 days, with at most five results and no text filter. Show me the proposed input only.

> Using only the CSV I supplied, group results by award ID. Show duplicate rows separately and preserve the original amounts. Do not start another run.

## Compare repeated exports

Keep the original export, the exact filters and the retrieval date. Compare stable identifiers such as `npi`, `noticeId`, `recordId`, `awardId` or `accessionNumber` within the same registry. Separate new IDs from changes to existing records. Look for amendments before dropping duplicate IDs. The browser demo illustrates this logic with synthetic rows.

If a live search is empty, check the country, form type, spelling and date window before retrying. A company-specific search can still return several filings. Confirm important details against the [NPI Registry](https://npiregistry.cms.hhs.gov/), [TED](https://ted.europa.eu/), [FDA](https://open.fda.gov/), [USAspending](https://www.usaspending.gov/) or [SEC EDGAR](https://www.sec.gov/edgar/search/) source record.
