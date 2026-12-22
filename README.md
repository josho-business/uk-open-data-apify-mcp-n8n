# UK Open Data Toolkit for Apify, MCP & n8n (OGL v3.0)

Zero-key, zero-proxy **UK Open Government Licence v3.0** data feeds packaged as Pay-Per-Event Apify Actors, ready-to-import **n8n** workflow templates, and a single **Model Context Protocol (MCP)** endpoint for Claude Desktop, Cursor, and Windsurf.

No brittle HTML scraping, no upstream API keys, and no monthly subscriptions.

## Live Apify Store Actors

| # | Actor | Price (Pay-Per-Event) | Upstream Source (OGL v3.0) |
| :--- | :--- | :--- | :--- |
| 1 | [`uk-planning-constraints-s106`](https://apify.com/joshopro/uk-planning-constraints-s106) | `$0.05`/site pack, `$0.025`/S106, `$0.02`/brownfield | `planning.data.gov.uk` + HMLR |
| 2 | [`uk-public-tenders-intelligence`](https://apify.com/joshopro/uk-public-tenders-intelligence) | `$0.018`/notice, `$0.03`/expiring contract signal | Find a Tender + Contracts Finder + Scotland PCS |
| 3 | [`london-planning-datahub-leads`](https://apify.com/joshopro/london-planning-datahub-leads) | `$0.02`/application, `$0.03`/constraint overlay | GLA Planning London Datahub |
| 4 | [`uk-food-hygiene-failure-leads`](https://apify.com/joshopro/uk-food-hygiene-failure-leads) | `$0.025`/failure lead, `$0.04`/rating-drop alert | FSA FHRS / Scotland FHIS |
| 5 | [`uk-land-registry-price-paid-comps`](https://apify.com/joshopro/uk-land-registry-price-paid-comps) | `$0.04`/valuation pack, `$0.01`/town sale | HM Land Registry Price Paid (`S3 CSV` fallback) |

Profile: [`apify.com/joshopro`](https://apify.com/joshopro) (plus `$0.00005` automatic Apify start event per run).

## Ready-to-Run Public Task Examples

- **UK Public Tenders (IT / Software, CPV 72):** [uk-contracts-finder-it-tenders](https://apify.com/joshopro/uk-public-tenders-intelligence/examples/uk-contracts-finder-it-tenders)
- **UK Expiring Public Contracts (6-month renewals):** [uk-expiring-public-contracts](https://apify.com/joshopro/uk-public-tenders-intelligence/examples/uk-expiring-public-contracts)
- **HM Land Registry Postcode Valuation Comps:** [uk-land-registry-postcode-comps](https://apify.com/joshopro/uk-land-registry-price-paid-comps/examples/uk-land-registry-postcode-comps)
- **HM Land Registry Rolling Town Sold Prices:** [uk-land-registry-town-sales](https://apify.com/joshopro/uk-land-registry-price-paid-comps/examples/uk-land-registry-town-sales)
- **UK Planning Site Risk Check (`BS8 3HG`):** [uk-planning-site-risk-check](https://apify.com/joshopro/uk-planning-constraints-s106/examples/uk-planning-site-risk-check)
- **UK Section 106 Developer Agreements (Dover):** [uk-section-106-agreements-bulk](https://apify.com/joshopro/uk-planning-constraints-s106/examples/uk-section-106-agreements-bulk)
- **London CIL-Liable Planning Leads (Greenwich):** [london-cil-liable-planning-leads](https://apify.com/joshopro/london-planning-datahub-leads/examples/london-cil-liable-planning-leads)
- **London Planning Appeals Tracker:** [london-planning-appeals-tracker](https://apify.com/joshopro/london-planning-datahub-leads/examples/london-planning-appeals-tracker)
- **UK 0-2 Star Food Hygiene Failure Leads:** [uk-food-hygiene-0-2-star-leads](https://apify.com/joshopro/uk-food-hygiene-failure-leads/examples/uk-food-hygiene-0-2-star-leads)
- **FSA Food Hygiene Poor Sub-Score Alerts (`>=15`):** [uk-food-hygiene-subscore-alerts](https://apify.com/joshopro/uk-food-hygiene-failure-leads/examples/uk-food-hygiene-subscore-alerts)

## Quick Start: MCP Server (Cursor / Windsurf / Claude Desktop)

- **Cursor / Windsurf / VS Code (HTTP streaming):** copy [`mcp/apify-mcp-config.json`](mcp/apify-mcp-config.json) and replace `YOUR_APIFY_TOKEN`.
- **Claude Desktop (local stdio bridge via `mcp-remote`):** copy [`mcp/claude-desktop-config.json`](mcp/claude-desktop-config.json) into `claude_desktop_config.json` and replace `YOUR_APIFY_TOKEN` inside `env.AUTH_HEADER` (Claude Desktop does not accept raw `url` + `headers` entries).

```json
{
  "mcpServers": {
    "apify-uk-open-data": {
      "url": "https://mcp.apify.com?tools=joshopro/uk-planning-constraints-s106,joshopro/uk-public-tenders-intelligence,joshopro/london-planning-datahub-leads,joshopro/uk-food-hygiene-failure-leads,joshopro/uk-land-registry-price-paid-comps",
      "headers": {
        "Authorization": "Bearer YOUR_APIFY_TOKEN"
      }
    }
  }
}
```

## Quick Start: Importable n8n Workflows

Import any file from [`n8n/`](n8n/) via **Workflows -> Import from File**, open the HTTP Request node, attach a **Bearer Auth** credential containing your Apify API token (avoids `$env` access errors on n8n Cloud / hardened self-hosted instances), and connect Google Sheets, Airtable, HubSpot, Clay, or Slack:

- [`n8n/n8n-01-uk-planning-s106.json`](n8n/n8n-01-uk-planning-s106.json) - Mondays 08:00 UTC
- [`n8n/n8n-02-uk-public-tenders.json`](n8n/n8n-02-uk-public-tenders.json) - Weekdays 07:00 UTC (persistent delta cursor)
- [`n8n/n8n-03-london-planning-cil.json`](n8n/n8n-03-london-planning-cil.json) - Mondays 06:00 UTC
- [`n8n/n8n-04-uk-food-hygiene-drops.json`](n8n/n8n-04-uk-food-hygiene-drops.json) - Mondays 08:00 UTC (for a quiet baseline seed on Run 1, set **both** `seedBaseline: true` and `ratingDropsOnly: true`; default `baselineMaxPerAuthority` caps seeding at 500 passing venues per council)
- [`n8n/n8n-05-uk-land-registry-comps.json`](n8n/n8n-05-uk-land-registry-comps.json) - 2nd of month 06:00 UTC (300s sync timeout for S3 CSV streaming)

## Samples & Code Snippets

- Real verified JSON + CSV outputs live in [`samples/`](samples/).
- Copy-paste cURL, Python, and Node.js snippets live in [`quickstarts.md`](quickstarts.md).

## Technical Notes & Data Licensing

- **HMLR cloud-IP fallback:** HM Land Registry Linked Data API blocks AWS US-east-1 IPs with HTTP 403; Actors #1 and #5 automatically stream official HM Land Registry public S3 CSVs (`dataSource: "auto"`) with zero proxy cost.
- **Public Contracts Scotland TLS:** Actor #2 bundles Sectigo R36 + R46 public root certs to maintain strict TLS verification inside Linux containers.
- **Attribution & compliance:** Repository code/templates are MIT licensed ([`LICENSE`](LICENSE)). Sample datasets in [`samples/`](samples/) contain UK public sector information licensed under the [Open Government Licence v3.0](https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/) (see [`samples/LICENSE.txt`](samples/LICENSE.txt)). Actor #4 includes sole-trader/home-based premises published by the FSA FHRS/FHIS register; buyers remain responsible for UK GDPR / PECR compliance on outreach.

## Contact

Questions or custom UK open-data feeds: `business@josho.pro`
