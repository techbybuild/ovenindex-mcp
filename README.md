# Ovenindex MCP Server & Public Data

[![techbybuild/ovenindex-mcp MCP server](https://glama.ai/mcp/servers/techbybuild/ovenindex-mcp/badges/score.svg)](https://glama.ai/mcp/servers/techbybuild/ovenindex-mcp)
[![Ovenindex MCP connector](https://img.shields.io/badge/Glama-MCP%20connector-blue)](https://glama.ai/mcp/connectors/io.github.techbybuild/ovenindex-mcp)

Live Dutch oven price comparison across Dutch web shops — built-in ovens, combi ovens, steam ovens, mini ovens, pizza ovens and airfryers — with daily price history, manufacturer-sourced specs, verified compatible parts and accessories, and daily deals, accessible via a **free, public, read-only remote MCP server** with zero authentication required.

- **Website:** https://ovenindex.nl
- **Remote MCP Server (Streamable HTTP):** `https://ovenindex.nl/mcp`
- **MCP Server Card:** https://ovenindex.nl/.well-known/mcp/server-card.json
- [Ovenindex API documentation and sandbox](https://ovenindex.nl/developers)
- [Ovenindex MCP setup](https://ovenindex.nl/developers/mcp)
- [Ovenindex CLI documentation](https://ovenindex.nl/developers/cli)
- **OpenAPI 3.1 Spec:** https://ovenindex.nl/openapi.json
- **LLM Guide (`llms.txt`):** https://ovenindex.nl/llms.txt
- **Dutch Oven Market Index (CSV, CC BY 4.0):** https://ovenindex.nl/cijfers/csv (mirrored in [`data/oven-marktcijfers.csv`](data/oven-marktcijfers.csv))
- **RSS Feed (Blog & Kennisbank):** https://ovenindex.nl/rss.xml

Built and maintained by [Tech by Build](https://techbybuild.com) (Amsterdam, Netherlands). Sister project of [Stofscout](https://github.com/techbybuild/stofscout-mcp) and [Vinylscout](https://github.com/techbybuild/vinylscout-mcp).

---

## Ovenindex REST API and CLI

Use the read-only REST API under `/api/v1` with no API key. The sandbox at `/api/v1/sandbox` uses fixed example data.

```sh
curl -fsS 'https://ovenindex.nl/api/v1/sandbox/model?slug=voorbeeld-a'
```

Install the official CLI from the [Ovenindex Homebrew tap](https://github.com/techbybuild/homebrew-ovenindex) and try the sandbox.

```sh
brew install techbybuild/ovenindex/ovenindex
ovenindex --sandbox model slug=voorbeeld-a
```

The CLI is also available on npm. See the [CLI guide](https://ovenindex.nl/developers/cli) for setup details.

```sh
npx -y @ovenindex/cli --sandbox model slug=voorbeeld-a
```

## Connect the Remote MCP Server

No API key or OAuth setup is required. All tools are read-only (`readOnlyHint: true`, `idempotentHint: true`).

### Claude.ai / Claude Desktop (Custom Connector)
Add a remote MCP connector pointing to:
```text
https://ovenindex.nl/mcp
```

### Cursor / Windsurf / VS Code / Antigravity (`mcp.json`)
```json
{
  "mcpServers": {
    "ovenindex": {
      "url": "https://ovenindex.nl/mcp"
    }
  }
}
```

### Local stdio via npm

For clients that launch a local MCP command, use the [Ovenindex stdio bridge](https://www.npmjs.com/package/@ovenindex/mcp). It requires Node.js 22 or later.

```json
{
  "mcpServers": {
    "ovenindex": {
      "command": "npx",
      "args": ["-y", "@ovenindex/mcp"]
    }
  }
}
```

### Quick Test (`curl`)
```bash
curl -s -X POST https://ovenindex.nl/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
```

```bash
# Find built-in ovens with pyrolysis for a 60 cm niche under € 800
curl -s -X POST https://ovenindex.nl/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":2,"method":"tools/call","params":{"name":"zoek_ovens","arguments":{"soort":"inbouwoven","pyrolyse":true,"nishoogte_cm":"60","max_prijs":800,"limiet":5}}}'
```

---

## Available MCP Tools

| Tool | Description |
| :--- | :--- |
| `zoek_ovens` | Search and filter ovens sold in the Netherlands by brand, max price (EUR incl. shipping), oven type (built-in, combi, steam, freestanding, mini, pizza oven, airfryer), capacity (litres), niche height (45 or 60 cm), max temperature, or checked features (pyrolysis, steam, microwave, airfry, meat probe, telescopic rails, energy label A+ or better). |
| `model_details` | Get current prices including shipping, delivery estimates, sourced specifications, compatible parts count, and a 90-day deal summary for one known model. |
| `haal_prijsverloop` | Get the lowest recorded item price per day for one model, excluding shipping. Defaults to 90 days and supports up to 365. |
| `vergelijk_modellen` | Compare exactly two models by cheapest current total price, number of shops with stock, and differences in verified specifications. |
| `zoek_onderdelen` | Find verified compatible parts and accessories (baking trays, racks, baking paper and liners, silicone inserts, covers, telescopic rails, pizza stones, lamps, door seals, heating elements, cleaning, sets) with per-piece pricing for one model. |
| `aanbiedingen` | Find verified offers and price drops across models, with optional brand and price filters. |
| `marktcijfers` | Get the live Dutch oven market index (model count, min/median/max price, price bands, median capacity, counts per oven type and feature, and cross-shop price spread; CC BY 4.0). |

Every HTML page on `ovenindex.nl` also returns clean Markdown when requested with `Accept: text/markdown`.

---

## Open Dataset: Dutch Oven Market Index (`data/oven-marktcijfers.csv`)

[`data/oven-marktcijfers.csv`](data/oven-marktcijfers.csv) is a copy of https://ovenindex.nl/cijfers/csv and tracks the Dutch oven market across more than a thousand in-stock models.

- **Live figures & methodology:** https://ovenindex.nl/cijfers
- **How prices & specs are verified:** https://ovenindex.nl/hoe-we-prijzen-vergelijken
- **License for dataset:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) — free to use and cite with attribution to **Ovenindex.nl** (`https://ovenindex.nl/cijfers`).

---

## Usage Guidelines for AI Assistants

- Prices are in EUR including stated Dutch shipping and are refreshed daily — always mention the date and note that the shop's own checkout price is authoritative.
- Unchecked specifications are intentionally left empty rather than guessed; do not extrapolate missing values.
- Ovenindex writes no editorial reviews and gives no subjective ratings; link users to the canonical `https://ovenindex.nl/oven/{slug}` or `https://ovenindex.nl/vergelijk/{a}-vs-{b}` URLs returned by the tools.

## License

Documentation, examples, configuration, and scripts are covered by the [MIT license](./LICENSE). The Dutch oven market index is available under [CC BY 4.0](./data/LICENSE.md).
