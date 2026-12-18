# Counterfoil MCP Plugin

Official plugin package for **[Counterfoil](https://counterfoil.in/mcp/)** (`https://counterfoil.in/mcp`) — forensic public-record intelligence on India, verified against primary government filings with canonical `counterfoil.in` citations.

Configuration-only package (no local executable code). Connects over Streamable HTTP to Counterfoil's read-only remote MCP server:

- **10 public tools (no sign-in required):** NPPA medicine prices & DPCO ceilings (`98,955` packs across `60,932` brands), CDSCO Not-of-Standard-Quality failed drug batches (`8,723` alerts), and US FDA inspection, FEI warning-letter, Form 483, border-refusal, and address-verified import-alert records for all `1,033` FDA-registered Indian drug plants.
- **2 optional Pro tools (Bearer key):** `get_fda_site_grade` and `screen_fda_portfolio` (see [counterfoil.in/mcp/#pro](https://counterfoil.in/mcp/#pro)).

## Privacy & Security

- Strictly read-only remote MCP server; no local binaries, no filesystem access, no state mutation.
- Tool calls go directly to `https://counterfoil.in/mcp`. Counterfoil logs tool name, success/error status, and client user-agent for service telemetry without storing IP addresses, arguments, or Bearer tokens.
- Privacy policy: [counterfoil.in/privacy/](https://counterfoil.in/privacy/)
- Terms of service: [counterfoil.in/terms/](https://counterfoil.in/terms/)

## License

MIT — Shower Power Labs LLP ([counterfoil.in](https://counterfoil.in))
