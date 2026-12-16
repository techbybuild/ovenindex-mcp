# Ovenindex MCP

Zero-dependency Model Context Protocol (MCP) stdio bridge for [Ovenindex](https://ovenindex.nl). Give your MCP client access to Dutch oven prices (built-in, combi, steam, mini and pizza ovens and airfryers) including shipping, manufacturer-sourced specifications, compatible parts, and verified deals.

- No API key or sign-up required
- Read-only tools
- Node.js 22 or later for the stdio bridge

## Connect over Streamable HTTP

For clients that support remote MCP servers, connect directly to `https://ovenindex.nl/mcp`.

```sh
claude mcp add --transport http ovenindex https://ovenindex.nl/mcp
```

## Connect over stdio

Add this configuration to your MCP client.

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

## Read-only tools

Use `zoek_ovens` to find a model, `model_details` for current shop prices, or `haal_prijsverloop` for daily historical prices excluding shipping.

See the [live MCP documentation](https://ovenindex.nl/developers/mcp) for the full tool list and setup examples.

For terminal queries and scripts, use the [Ovenindex CLI](https://www.npmjs.com/package/@ovenindex/cli).

## Links and open data

- [MCP setup and documentation](https://ovenindex.nl/developers/mcp)
- [MCP server card](https://ovenindex.nl/.well-known/mcp/server-card.json)
- [Dutch oven market index](https://ovenindex.nl/cijfers) and [CSV download](https://ovenindex.nl/cijfers/csv)
- [MCP project and dataset mirror](https://github.com/techbybuild/ovenindex-mcp)

## License

The package code is licensed under MIT. The Dutch oven market index is available under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Credit [Ovenindex.nl](https://ovenindex.nl/cijfers) when reusing the market figures.
