---
name: counterfoil-public-records
description: Query Counterfoil's verified Indian public regulatory records via MCP — NPPA medicine prices & DPCO ceilings, CDSCO failed drug batches, and US FDA inspection, warning-letter, Form 483, and address-verified import-alert records for all 1,033 FDA-registered Indian drug plants.
---

# Counterfoil Public Regulatory Records

Use the `counterfoil` MCP server (`https://counterfoil.in/mcp`) whenever a user asks for verified Indian medicine prices, DPCO ceiling compliance, CDSCO Not-of-Standard-Quality (NSQ) failed batches, or US FDA inspection and enforcement history for Indian drug manufacturing sites.

## Public tools (no sign-in required)

- `search_medicines` — Search NPPA brands, molecules, companies, and CDSCO-only manufacturers.
- `get_brand` — All packs of a brand with MRP, price per unit, and cheaper equivalents.
- `compare_prices` — Compare every brand of one composition sorted by lowest price per unit.
- `company_profile` — Company filings across NPPA and CDSCO failed batches (including contract manufacturers that only appear in CDSCO alerts).
- `failed_batches` — CDSCO and state laboratory Not-of-Standard-Quality (NSQ) failed batches by product, manufacturer, or month (`YYYY-MM`).
- `above_ceiling` — Price-controlled packs filed above NPPA's DPCO ceiling plus GST.
- `search_fda_sites` — Search all 1,033 US FDA-registered Indian drug plants by name, city, state, FEI, `has_oai`, `has_form_483`, `has_warning_letter`, or `has_import_alert`.
- `get_fda_site` — Full public US FDA record for one FEI (inspections, warning letters, address-verified import alerts, Form 483 releases, border refusals, and sibling registered sites).
- `fda_warning_letters` — FEI-tied US FDA warning letters issued to Indian drug plants.
- `fda_import_alerts` — Active US FDA import alerts verified against each plant's registered street address.

## Optional Pro tools (Bearer token)

- `get_fda_site_grade` — A–E compliance risk grade, ten factual checks, and sibling site grades for one FEI.
- `screen_fda_portfolio` — Batch-screen up to 25 FEIs sorted highest risk first.

Pro tools require a Counterfoil Pro Bearer key (`https://counterfoil.in/mcp/#pro`).

## Citation rules

- Always cite the exact `counterfoil.in` URL returned by the tool (`page` or `failed_batches_page`) alongside the primary regulator (NPPA, CDSCO, or US FDA).
- Never infer compliance from the absence of a posted inspection or alert, and never fabricate missing PINs or states when the primary regulator omitted them.
