# Weeple Logistics Tools – MCP server

[![Weeple Logistics Tools MCP connector](https://glama.ai/mcp/connectors/in.weeple/logistics/badges/score.svg)](https://glama.ai/mcp/connectors/in.weeple/logistics)

<img src="icon.png" alt="Weeple" width="80" align="right">

**251 free logistics calculators (CFT, CBM, volumetric weight, freight, customs duty), India pincode search and transport quote links for AI assistants.**

Weeple Logistics Tools lets AI assistants answer freight and shipping questions with real formulas: CFT/CBM and volumetric weight, chargeable weight, truck size, part-load and truck freight, container loading, air and courier charges, EOQ and safety stock, packing, Indian customs duty, GST, e-way bill validity, unit converters and CO2. It also searches India's pincode directory (post offices, district, nearby pincodes) and returns prefilled Weeple quote links. It never books or submits anything.

- **Server URL:** `https://www.weeple.in/mcp`
- **Transport:** Streamable HTTP (stateless)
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

All tools are read-only.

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

## Privacy

No account or personal data is collected through the MCP server. Calculators run per request and store nothing. See the [privacy policy](https://www.weeple.in/privacy-policy).

Results are estimates for planning; confirm final rates, taxes and rules with your carrier or the relevant authority.
