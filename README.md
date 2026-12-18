# Counterfoil MCP

Plugin package for the public Model Context Protocol server at `https://counterfoil.in/mcp`.

This repository contains configuration and documentation only. It includes no server code, no local executables, no database files, and no credentials.

## Endpoint

- URL: `https://counterfoil.in/mcp`
- Transport: Streamable HTTP
- Access: Read-only. Ten public tools require no authentication. Two optional Pro tools accept a Bearer token (`Authorization: Bearer <key>`).

## Coverage

| Record set | Primary source | Scope |
|---|---|---|
| Medicine prices & DPCO ceilings | NPPA (Pharma Sahi Daam / Form V) | 98,955 packs across 60,932 brands |
| Failed drug batches (NSQ) | CDSCO & state drug laboratories | 8,723 alerts (monthly archive) |
| US FDA Indian drug plants | US FDA DECRS, Inspections, Warning Letters, Import Alerts, Form 483s | 1,033 registered Indian manufacturing sites |

## Tools

### Public (no authentication)

| Tool | Function |
|---|---|
| `search_medicines` | Search brands, molecules, NPPA marketers, and CDSCO-only manufacturers. |
| `get_brand` | List every pack of a brand with MRP, price per unit, and cheaper equivalents. |
| `compare_prices` | Compare all brands of one composition, lowest price per unit first. |
| `company_profile` | Company filings across NPPA and CDSCO NSQ failed batches. |
| `failed_batches` | Query CDSCO Not-of-Standard-Quality batches by product, manufacturer, or month (`YYYY-MM`). |
| `above_ceiling` | Price-controlled packs filed above NPPA DPCO ceiling plus GST. |
| `search_fda_sites` | Filter all 1,033 Indian FDA drug plants by name, city, state, FEI, `has_oai`, `has_form_483`, `has_warning_letter`, or `has_import_alert`. |
| `get_fda_site` | Public FDA record for one FEI: inspections, warning letters, address-verified import alerts, Form 483 releases, border refusals, and sibling registered sites. |
| `fda_warning_letters` | FEI-tied US FDA warning letters issued to Indian drug plants. |
| `fda_import_alerts` | Active US FDA import alerts verified against each plant's registered street address. |

### Pro (Bearer token)

| Tool | Function |
|---|---|
| `get_fda_site_grade` | A–E compliance grade, ten factual checks, failure profile vs India, and sibling site grades for one FEI. |
| `screen_fda_portfolio` | Batch-screen up to 25 FEIs sorted highest risk first. |

Pro keys and single-site dossiers are issued at [counterfoil.in/mcp/#pro](https://counterfoil.in/mcp/#pro) and [counterfoil.in/dossiers/](https://counterfoil.in/dossiers/).

## Installation

### Claude Code

```bash
claude mcp add --transport http counterfoil https://counterfoil.in/mcp --scope user
```

### Hermes Agent

```bash
hermes mcp add counterfoil --url https://counterfoil.in/mcp
```

### Cursor / VS Code / Generic MCP (`mcp.json`)

```json
{
  "mcpServers": {
    "counterfoil": {
      "type": "http",
      "url": "https://counterfoil.in/mcp"
    }
  }
}
```

### Claude, ChatGPT, Grok

Connect directly to `https://counterfoil.in/mcp` with authentication set to None. Full client instructions are maintained at [counterfoil.in/mcp/](https://counterfoil.in/mcp/).

## Data & Privacy

- All tools are read-only and return primary-source citations with canonical `counterfoil.in` verification URLs.
- Requests are served by `https://counterfoil.in/mcp`. Server logs record tool name, success/error status, and client user-agent for uptime telemetry; IP addresses, query arguments, and Bearer tokens are not logged.
- Documentation: [counterfoil.in/mcp/](https://counterfoil.in/mcp/)
- Privacy: [counterfoil.in/privacy/](https://counterfoil.in/privacy/)
- Terms: [counterfoil.in/terms/](https://counterfoil.in/terms/)

## Repository contents

```text
plugin.json                            Agent Plugins v1 manifest (Hermes)
mcp.json                               Streamable HTTP server definition
.mcp.json                              HTTP server definition (Grok / Claude / Cursor)
.grok-plugin/plugin.json               xAI Grok Build manifest
.claude-plugin/plugin.json             Claude Code manifest
.cursor-plugin/plugin.json             Cursor manifest
skills/counterfoil-public-records/     Skill instructions and citation rules
assets/logo.svg                        Monochrome geometric mark
LICENSE                                MIT License
```

## License

MIT — Shower Power Labs LLP ([counterfoil.in](https://counterfoil.in)).
