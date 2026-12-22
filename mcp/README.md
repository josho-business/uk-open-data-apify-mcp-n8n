# Apify MCP Server Config (5 UK OGL v3.0 Open Data Tools)

- **Cursor / Windsurf / VS Code / HTTP MCP clients:** paste `apify-mcp-config.json` (replace `YOUR_APIFY_TOKEN` with your Apify personal API token).
- **Claude Desktop:** paste `claude-desktop-config.json` into `claude_desktop_config.json` (uses `npx -y mcp-remote` because Claude Desktop expects stdio commands rather than direct `url` + `headers` entries). Keep no space around the colon in `--header "Authorization:${AUTH_HEADER}"`.

## Endpoint

```text
https://mcp.apify.com?tools=joshopro/uk-planning-constraints-s106,joshopro/uk-public-tenders-intelligence,joshopro/london-planning-datahub-leads,joshopro/uk-food-hygiene-failure-leads,joshopro/uk-land-registry-price-paid-comps
```

## Included Actors (80/20 Pay-Per-Event, Zero API Keys Required Upstream)

1. `joshopro/uk-planning-constraints-s106` (`$0.05`/site pack, `$0.025`/S106 agreement, `$0.02`/brownfield)
2. `joshopro/uk-public-tenders-intelligence` (`$0.018`/tender, `$0.03`/expiring contract signal)
3. `joshopro/london-planning-datahub-leads` (`$0.02`/application, `$0.03`/constraint overlay)
4. `joshopro/uk-food-hygiene-failure-leads` (`$0.025`/failure lead, `$0.04`/rating-drop alert)
5. `joshopro/uk-land-registry-price-paid-comps` (`$0.04`/valuation pack, `$0.01`/town sale)

All 5 run strictly on UK Open Government Licence v3.0 data.
