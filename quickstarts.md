# Quickstarts - 5 UK Open Data Apify Actors (OGL v3.0)

Replace `YOUR_APIFY_TOKEN` with your Apify API token. Every Actor runs Pay-Per-Event with zero upstream API keys required.

## 1. Apify MCP Server (Cursor / Windsurf / Claude Desktop)

- **Cursor / Windsurf / VS Code (HTTP streaming):** use `mcp/apify-mcp-config.json` (replaces `YOUR_APIFY_TOKEN`).
- **Claude Desktop (local stdio bridge):** use `mcp/claude-desktop-config.json` (`npx -y mcp-remote`, token in `env.AUTH_HEADER`).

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

## 2. cURL (Synchronous JSON)

### UK Planning Constraints & Section 106 (`$0.05`/site pack)

```bash
curl -s -X POST "https://api.apify.com/v2/acts/joshopro~uk-planning-constraints-s106/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"mode":"site_check","postcodes":["BS8 3HG"],"radiusMetres":250,"includeLandRegistryComps":true}'
```

### UK Public Tenders Intelligence (`$0.018`/notice)

```bash
curl -s -X POST "https://api.apify.com/v2/acts/joshopro~uk-public-tenders-intelligence/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"portals":["fts","cf","pcs"],"noticeTypes":["tender","award"],"cpvPrefixes":["45","72"],"maxResults":10}'
```

### London Planning Datahub Leads (`$0.02`/application)

```bash
curl -s -X POST "https://api.apify.com/v2/acts/joshopro~london-planning-datahub-leads/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"boroughs":["Greenwich"],"cilLiabilityOnly":true,"maxItems":10}'
```

### UK Food Hygiene Failure Leads (`$0.025`/lead)

```bash
curl -s -X POST "https://api.apify.com/v2/acts/joshopro~uk-food-hygiene-failure-leads/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"localAuthorityNames":["Birmingham","Bristol"],"maxRating":2,"maxResults":10}'
```

### UK Land Registry Price Paid Comps (`$0.04`/pack)

```bash
curl -s -X POST "https://api.apify.com/v2/acts/joshopro~uk-land-registry-price-paid-comps/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"mode":"postcode_batch","postcodes":["BS8 3HG","BA1 2LR"],"standardSalesOnly":true}'
```

## 3. Python (`apify-client`)

```python
from apify_client import ApifyClient

client = ApifyClient("YOUR_APIFY_TOKEN")
run = client.actor("joshopro/uk-planning-constraints-s106").call(run_input={
    "mode": "site_check",
    "postcodes": ["BS8 3HG"],
    "radiusMetres": 250,
    "includeLandRegistryComps": True,
})
for item in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(item["queryRef"], item["localAuthority"], item["riskScore"], item["riskTier"])
```

## 4. Node.js (`apify-client`)

```js
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: process.env.APIFY_TOKEN });
const run = await client.actor('joshopro/uk-food-hygiene-failure-leads').call({
  localAuthorityNames: ['Bristol', 'Birmingham'],
  maxRating: 2,
  maxResults: 10,
});
const { items } = await client.dataset(run.defaultDatasetId).listItems();
console.log(items);
```

## 5. n8n Workflow Imports (`n8n/*.json`)

Import any file from `n8n/` in your n8n UI (**Workflows -> Import from File**), open the HTTP Request node, attach a **Bearer Auth** credential containing your Apify API token (avoids `$env` restrictions on n8n Cloud / hardened self-hosted instances), and attach Google Sheets, Airtable, HubSpot, Clay, or Slack after the `Pass Rows Downstream` node.

- `n8n/n8n-01-uk-planning-s106.json` (Mondays 08:00 UTC)
- `n8n/n8n-02-uk-public-tenders.json` (Weekdays 07:00 UTC, persistent delta cursor)
- `n8n/n8n-03-london-planning-cil.json` (Mondays 06:00 UTC)
- `n8n/n8n-04-uk-food-hygiene-drops.json` (Mondays 08:00 UTC; for a quiet Run 1 seed set **both** `seedBaseline: true` and `ratingDropsOnly: true`; default cap 500 passing venues/council)
- `n8n/n8n-05-uk-land-registry-comps.json` (2nd of month 06:00 UTC; 300s sync timeout)
