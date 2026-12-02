# Weeple Logistics Tools – MCP server

[![Weeple Logistics Tools MCP connector](https://glama.ai/mcp/connectors/in.weeple/logistics/badges/score.svg)](https://glama.ai/mcp/connectors/in.weeple/logistics)

<img src="icon.png" alt="Weeple" width="80" align="right">

**251 free logistics calculators (CFT, CBM, volumetric weight, freight, customs duty), India pincode search and transport quote links for AI assistants.**

Weeple Logistics Tools lets AI assistants answer freight and shipping questions with real formulas: CFT/CBM and volumetric weight, chargeable weight, truck size, part-load and truck freight, container loading, air and courier charges, EOQ and safety stock, packing, Indian customs duty, GST, e-way bill validity, unit converters and CO2. It also searches India's pincode directory (post offices, district, nearby pincodes) and returns prefilled Weeple quote links. It never books or submits anything.

- **Server URL:** `https://www.weeple.in/mcp`
- **Transport:** Streamable HTTP (stateless)
- **Capabilities:** 5 tools, 6 prompts, 5 resources
- **Authentication:** none – free, no API key
- **Docs:** https://www.weeple.in/tools/mcp-server
- **Publisher:** [Weeple Logistics Solution Private Limited](https://www.weeple.in) · support: growth@weeple.in

## Tools

| Tool | What it does |
|---|---|
| `search_calculators` | Find the right calculator among 251 logistics tools by keyword or category. |
| `get_calculator` | Inputs (units, options, defaults), formula and JSON schema of a calculator. |
| `run_calculator` | Run any calculator and get results with units, notes and breakdown tables. |
| `find_pincode` | Search India's pincode directory: post offices, district, state, nearby pincodes. |
| `get_transport_quote` | Prefilled Weeple quote link, live-rates link, phone and WhatsApp. Never submits anything. |

All tools are read-only. A second endpoint, `https://www.weeple.in/mcp/full`, exposes every calculator as its own tool for clients that prefer that.

## Prompts

Ready-made starting points that MCP clients show in their prompt or slash-command menu.

| Prompt | What it does |
|---|---|
| `plan_shipment` | Volume (CFT/CBM), chargeable weight and truck size for a consignment. |
| `part_load_or_full_truck` | Compare part-load and full-truck freight and find the break-even weight. |
| `import_landed_cost` | Indian customs duty (BCD, SWS, IGST) and landed cost of an import. |
| `house_shifting_plan` | Household goods volume, truck size and a Weeple quote link for a home move. |
| `check_freight_bill` | Rebuild a part-load LR (docket) bill from its rate card to check the amount. |
| `pincode_and_serviceability` | Pincode of a locality, or post offices and nearby pincodes of a pincode. |

## Resources

Read-only reference data a client can attach to a chat as context.

| Resource | What it contains |
|---|---|
| `weeple://calculators` | Index of all 251 calculators by category, with slugs. |
| `weeple://categories` | The calculator categories, with counts and links (JSON). |
| `weeple://about` | What Weeple Logistics does, how quotes work and contact details. |
| `weeple://calculators/{slug}` | Formula, inputs, units and defaults of one calculator. |
| `weeple://pincodes/{pincode}` | Post offices, district, state and nearby pincodes for a pincode (JSON). |

## Connect

**Claude (claude.ai / Desktop):** Settings → Connectors → Add custom connector → `https://www.weeple.in/mcp`

**Claude Code**

```bash
claude mcp add --transport http weeple https://www.weeple.in/mcp
```

**Gemini CLI**

```bash
gemini extensions install https://github.com/peeyushx/weeple-mcp
```

**Cursor** – `.cursor/mcp.json`

```json
{ "mcpServers": { "weeple": { "url": "https://www.weeple.in/mcp" } } }
```

**VS Code** – `.vscode/mcp.json`

```json
{ "servers": { "weeple": { "type": "http", "url": "https://www.weeple.in/mcp" } } }
```

**Stdio-only clients** (via [mcp-remote](https://www.npmjs.com/package/mcp-remote))

```json
{ "mcpServers": { "weeple": { "command": "npx", "args": ["-y", "mcp-remote", "https://www.weeple.in/mcp"] } } }
```

## Try asking

- "What is the CFT of 12 cartons of 24 × 18 × 18 inches, and which truck do I need?"
- "Volumetric weight of a 60 × 50 × 40 cm box for courier?"
- "How many 60 × 40 × 40 cm boxes fit in a 20 ft container?"
- "What is the pincode of Wagholi, Pune?"
- "Get me a Weeple quote to move a 2BHK from Indore to Pune."

## Try it on Glama

[![Weeple Logistics Tools MCP connector](https://glama.ai/mcp/connectors/in.weeple/logistics/badges/score.svg)](https://glama.ai/mcp/connectors/in.weeple/logistics)

The server is listed on [Glama](https://glama.ai/mcp/connectors/in.weeple/logistics), where you can browse its tools, check its quality score and test it online with the [MCP Inspector](https://glama.ai/mcp/inspector) before adding it to your client.

## REST API

Not using an AI assistant? The same calculators are available as a free REST API at `https://www.weeple.in/api/v1` (no key; 60 requests a minute per IP). Docs: [weeple.in/tools/api](https://www.weeple.in/tools/api) · OpenAPI, Postman collection and examples: [peeyushx/weeple-logistics-api](https://github.com/peeyushx/weeple-logistics-api).

## Privacy

No account or personal data is collected through the MCP server. Calculators run per request and store nothing. See the [privacy policy](https://www.weeple.in/privacy-policy).

Results are estimates for planning; confirm final rates, taxes and rules with your carrier or the relevant authority.

## License

The configuration files and documentation in this repository are released under the [MIT License](LICENSE). The hosted service is provided free of charge by Weeple Logistics Solution Private Limited; see the [terms](https://www.weeple.in/t&c).

To report a security issue, see [SECURITY.md](SECURITY.md).
