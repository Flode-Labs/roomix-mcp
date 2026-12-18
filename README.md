# Roomix MCP Server

[![Official Website](https://img.shields.io/badge/Website-roomix.ai-0ea5e9)](https://roomix.ai)
[![MCP Docs](https://img.shields.io/badge/Docs-roomix.ai%2Fmcp-10b981)](https://roomix.ai/mcp)
[![Transport](https://img.shields.io/badge/Transport-Streamable%20HTTP-6366f1)](https://roomix.ai/mcp)
[![Auth](https://img.shields.io/badge/Auth-OAuth%202.1%20%2B%20PKCE-f59e0b)](https://roomix.ai/.well-known/oauth-protected-resource/mcp)

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-flode-labs-roomix-mcp-6f8eb594/badge.svg)](https://www.tensorblock.co/mcp/servers/github-flode-labs-roomix-mcp-6f8eb594)

Official remote **Model Context Protocol (MCP)** server for **[Roomix](https://roomix.ai)** — the AI real estate search engine for Argentina (CABA, GBA, Córdoba, Rosario, Mendoza, Mar del Plata, La Plata, and nationwide), aggregating active listings from Argentina's major real estate portals (ZonaProp, Argenprop, Mercado Libre Inmuebles, RE/MAX, Properati, and more) in a single deduplicated index.

> **Entity note:** Roomix (`roomix.ai`), built by **Flode Labs Inc.**, is an Argentine real estate property search and price-analytics platform. It is not affiliated with interior-design, room-staging, or virtual-decoration apps with similar names.

---

## Remote Endpoint

| Property | Value |
| --- | --- |
| **MCP Endpoint** | `https://roomix.ai/mcp` |
| **Transport** | Streamable HTTP (JSON-RPC 2.0 over `POST`, stateless) |
| **Authentication** | OAuth 2.1 with PKCE (`S256`) + RFC 7591 Dynamic Client Registration |
| **OAuth Metadata** | `https://roomix.ai/.well-known/oauth-protected-resource/mcp` |
| **Auth Server Metadata** | `https://roomix.ai/.well-known/oauth-authorization-server` |
| **Pricing & Limits** | Free for personal use: anonymous clients get 5 searches/day + listing inspection; signed-in free accounts get all 27 tools + up to 50 searches/day. |
| **Official Documentation** | [https://roomix.ai/mcp](https://roomix.ai/mcp) |

---

## Quick Connect

### Claude (Web, Desktop & Mobile)

Add Roomix as a custom connector with one click:

[Connect Roomix in Claude](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Roomix&connectorUrl=https%3A%2F%2Froomix.ai%2Fmcp)

Or manually in **Settings → Connectors → Add custom connector**:
- **Name:** `Roomix`
- **Remote MCP server URL:** `https://roomix.ai/mcp`

### ChatGPT

Open the Roomix connector in ChatGPT: [https://roomix.ai/chatgpt](https://roomix.ai/chatgpt)

### Claude Code

```bash
claude mcp add --transport http --scope user roomix https://roomix.ai/mcp
```

### Universal CLI (`add-mcp`)

```bash
npx add-mcp https://roomix.ai/mcp
```

### Cursor, VS Code, Windsurf, and MCP JSON Clients

Add to your `mcp.json` / `.cursor/mcp.json` / `.vscode/mcp.json`:

```json
{
  "mcpServers": {
    "roomix": {
      "url": "https://roomix.ai/mcp"
    }
  }
}
```

### Clients without native Streamable HTTP support (`mcp-remote` stdio bridge)

```json
{
  "mcpServers": {
    "roomix": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://roomix.ai/mcp"]
    }
  }
}
```

---

## Available Tools (27)

### Search & Market Analytics (8)

| Tool | Description |
| --- | --- |
| `search_properties` | Natural-language and structured property search across Argentina (operation, property type, neighborhood/city, price, rooms, surface, amenities, commute/lifestyle intent). |
| `search_similar` | Find visually and structurally similar active listings to a reference property. |
| `search_in_bounds` | Search listings inside a geographic bounding box (`north`, `south`, `east`, `west`). |
| `get_property` | Retrieve complete normalized metadata, features, expenses, location, and original portal link for a listing. |
| `get_property_photos` | Fetch property photo URLs and visual inspection context for a listing. |
| `peek_listing` | Quick lightweight preview of a listing before deep inspection. |
| `analyze_property` | Evaluate a listing against comparable active market inventory in the same neighborhood (USD/m², relative value, key strengths & trade-offs). |
| `zone_prices` | Neighborhood price-per-m² statistics (median, p25/p75, sample size) by operation and property type across Argentina. |

### Saved Listings & Collections (9)

| Tool | Description |
| --- | --- |
| `list_saved` | List the user's saved/favorited properties. |
| `save_property` | Save a property to the user's Roomix account. |
| `remove_saved_property` | Remove a property from saved listings. |
| `list_collections` | List the user's property collections (e.g. shortlists shared with a partner or family). |
| `create_collection` | Create a new collection to organize candidate properties. |
| `get_collection` | Fetch the listings and metadata inside a collection. |
| `add_to_collection` | Add a property to a collection. |
| `remove_from_collection` | Remove a property from a collection. |
| `set_listing_status` | Update a listing's personal pipeline status (e.g. contacted, visited, discarded). |

### Collaborative Notes (4)

| Tool | Description |
| --- | --- |
| `list_listing_notes` | Read notes attached to a saved/collected property. |
| `add_listing_note` | Add a note to a property (e.g. visit impressions, expensas, red flags). |
| `edit_listing_note` | Edit an existing note. |
| `delete_listing_note` | Delete a note. |

### Alerts & Account (6)

| Tool | Description |
| --- | --- |
| `list_alerts` | List active search alerts on the user's account. |
| `create_alert` | Create an instant or periodic alert for new matching properties. |
| `pause_alert` | Pause or disable an existing alert. |
| `get_usage` | Check current daily search quota and account tier. |
| `send_feedback` | Send product feedback directly to the Roomix team. |
| `widget_event` | Record interactive widget actions from supported clients. |

---

## Example Prompts

- *"Buscá departamentos de 2 ambientes luminosos en venta en Villa Crespo o Colegiales hasta US$ 150.000, con balcón y expensas bajas."*
- *"¿Cuál es el precio promedio del m² en Belgrano, Núñez y Palermo para departamentos de 3 ambientes en venta?"*
- *"Analizá esta propiedad contra comparables de la misma zona y guardala en mi colección 'Para visitar'."*
- *"Creá una alerta para PH con patio en Caballito o Almagro hasta US$ 200.000."*

---

## Terms of Use & Commercial Licensing

The Roomix MCP server is **free for personal use** by individual home seekers. Any commercial, brokerage, automated bulk extraction, or third-party product integration requires prior written permission from Flode Labs Inc. — contact `contacto@roomix.ai` and see [Terms of Service — AI Assistant Connections](https://roomix.ai/terms#conexiones-con-asistentes).

---

## Links

- **Roomix Web:** [https://roomix.ai](https://roomix.ai)
- **What is Roomix:** [https://roomix.ai/que-es-roomix](https://roomix.ai/que-es-roomix)
- **MCP Guide:** [https://roomix.ai/mcp](https://roomix.ai/mcp)
- **LLM Documentation Index:** [https://roomix.ai/llms.txt](https://roomix.ai/llms.txt)
- **Privacy Policy:** [https://roomix.ai/privacy](https://roomix.ai/privacy)
- **Terms of Service:** [https://roomix.ai/terms](https://roomix.ai/terms)
- **Support:** [https://roomix.ai/support](https://roomix.ai/support)
