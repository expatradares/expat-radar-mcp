# expat-radar-mcp

MCP server for [Expat Radar](https://expatradar.es), a site covering relocation to Spain: 23 Spanish cities, 13 coasts and islands, and 331 city or region comparisons, plus listings of relocation agencies and immigration lawyers.

## Overview

The server is a stateless MCP server over Streamable HTTP. It gives AI clients structured location data for Spain: city and region profiles, filters, head-to-head comparisons, and searches for relocation agencies and immigration professionals.

- Endpoint: `https://expatradar.es/mcp`
- Transport: Streamable HTTP (remote), stateless, supports POST / GET / DELETE / OPTIONS
- Auth: none required
- Data license: CC BY 4.0
- Docs: https://expatradar.es/mcp-server

## Tools

| Tool | Description |
| --- | --- |
| `list_regions` | List coastal regions and islands covered by Expat Radar |
| `list_cities` | List Spanish cities covered by Expat Radar |
| `get_city` | Get a full profile for a single city |
| `get_region` | Get a full profile for a single region or island |
| `compare_cities` | Compare two cities side by side |
| `compare_regions` | Compare two regions or islands side by side |
| `search_relocation_agencies` | Search published relocation agencies by city, island, language or service |
| `search_immigration_lawyers` | Search immigration lawyers and gestorias by city, language or service |

## Usage

Add the server as a remote MCP connector in your client:

```json
{
  "mcpServers": {
    "expat-radar": {
      "url": "https://expatradar.es/mcp"
    }
  }
}
```

Claude Code:

```
claude mcp add --transport http expat-radar https://expatradar.es/mcp
```

## License

Code in this repository: MIT, see [LICENSE](./LICENSE).
Underlying Expat Radar data: CC BY 4.0.
