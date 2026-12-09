# MarginMkr — Ecommerce Fee, Tariff & Unit-Margin MCP Server

<p align="center">
  <img src="assets/marginmkr-banner.png" alt="MarginMkr — Audit every ecommerce fee cliff before it eats your margin" width="720" />
</p>

<p align="center">
  <a href="https://glama.ai/mcp/connectors/com.marginmkr/mcp"><img src="https://glama.ai/mcp/connectors/com.marginmkr/mcp/badges/score.svg" alt="MarginMkr MCP connector" /></a>
</p>

**MarginMkr** gives AI agents deterministic fee-cliff calculators, US import tariff and Chapter 99 landed-duty math, marketplace take-rate comparisons, and SKU unit-economics synthesis — over remote **Streamable HTTP MCP**, with **no account or API key required**.

Covers Shopify / BigCommerce / WooCommerce storefront TCO, card interchange vs. flat-rate payment processing, email/SMS and AI helpdesk overage cliffs, Amazon / TikTok Shop / Walmart / Etsy / Faire marketplace take rates, USITC Harmonized Tariff Schedule landed duty (MPF, HMF, Chapter 99), 51-jurisdiction sales-tax nexus and US employer payroll taxes, packaging EPR fees, GS1/USPTO launch costs, ACA 50-FTE / ICHRA cliffs, and full per-unit contribution-margin synthesis.

- **Website & Spec Directory:** https://marginmkr.com/specs
- **Remote MCP Endpoint (`streamable-http`):** `https://mcp.marginmkr.com/mcp`
- **MCP Server Card:** https://mcp.marginmkr.com/.well-known/mcp.json
- **OpenAPI 3.1 Spec:** https://mcp.marginmkr.com/openapi.json
- **LLM Guide (`llms.txt`):** https://marginmkr.com/llms.txt

---

## Quick Setup

MarginMkr is a hosted remote MCP server — nothing to install locally and no API key needed.

### Claude Code (CLI)

```bash
claude mcp add --transport http marginmkr https://mcp.marginmkr.com/mcp
```

### Claude.ai & Claude Desktop (Remote Connector)

In **Settings -> Connectors -> Add Custom Connector**, enter:

- **Name:** `MarginMkr`
- **Remote MCP Server URL:** `https://mcp.marginmkr.com/mcp`

*(Or in `claude_desktop_config.json` / Cursor `~/.cursor/mcp.json` / Windsurf `mcp_config.json`):*

```json
{
  "mcpServers": {
    "marginmkr": {
      "url": "https://mcp.marginmkr.com/mcp"
    }
  }
}
```

### VS Code / GitHub Copilot (`.vscode/mcp.json`)

```json
{
  "servers": {
    "marginmkr": {
      "type": "http",
      "url": "https://mcp.marginmkr.com/mcp"
    }
  }
}
```

### OpenAI Responses API / Agents SDK

```python
from openai import OpenAI

client = OpenAI()
resp = client.responses.create(
    model="gpt-5",
    tools=[
        {
            "type": "mcp",
            "server_label": "marginmkr",
            "server_url": "https://mcp.marginmkr.com/mcp",
            "require_approval": "never",
        }
    ],
    input="Compare total payment processing fees at $85,000/month GMV with a $68 AOV across Shopify Payments, Stripe flat-rate, and interchange-plus.",
)
```

---

## Available Tools (15)

| Tool | Purpose |
|---|---|
| `audit_email_sms_stack` | Compare Year-1 and Year-2 costs across HubSpot, Klaviyo, ActiveCampaign, Omnisend, and Brevo plus GSM-7 vs. UCS-2 SMS 10DLC segments. |
| `audit_payment_fees` | Audit card L2/L3 interchange downgrades, cross-border/FX surcharges, ACH fee caps, and Helcim interchange-plus vs. Stripe flat-rate TCO. |
| `calc_us_hiring_cost` | Calculate 51-jurisdiction employer payroll taxes (FICA, FUTA, SUTA, employer PFML), exempt salary floors, and 1099 classification rules for one role. |
| `compare_storefront_stack` | Compare 3-year platform, app, and online gateway TCO across Shopify tiers, BigCommerce GMV caps, and Managed WooCommerce. |
| `audit_support_phone_stack` | Audit helpdesk seat, ticket overage, AI resolution metering, and VoIP line costs across Gorgias, Intercom Fin, Zendesk, and Freshdesk. |
| `calc_entity_tax_overhead` | Estimate Delaware franchise tax (Authorized Shares vs. Assumed Par Value), Section 179/bonus depreciation, and S-Corp vs. LLC FICA spreads. |
| `audit_full_stack_burn` | Triage and rank annual operating cost leaks across email/SMS, payments, payroll, storefront, support AI, and entity tax in one pass. |
| `audit_marketplace_take_rates` | Compute net referral, listing, ad, and processing fees per shipped unit across Amazon, TikTok Shop, Etsy, Faire, Walmart, and Shopify DTC. |
| `audit_sales_tax_nexus_stack` | Evaluate 51-jurisdiction economic and physical sales-tax nexus triggers and compare published sales-tax automation software TCO. |
| `calc_brand_launch_gtin_tm` | Compare 1-year, 3-year, and 5-year GS1 US single GTINs vs. Company Prefixes alongside USPTO trademark government filing fees. |
| `calc_epr_packaging_fees` | Calculate per-shipped-unit US packaging Extended Producer Responsibility (EPR) fees across Oregon and Colorado schedules and eco-modulation credits. |
| `calc_us_import_landed_duty` | Calculate US MFN tariff rates, Chapter 99 duties, and CBP MPF/HMF per unit for an HTS subheading and origin country. |
| `synthesize_sku_unit_economics` | Combine product cost, import duty, fulfillment, marketplace/DTC take rates, EPR fees, and fixed overhead into a per-unit contribution margin waterfall. |
| `calc_aca_benefits_cliff` | Evaluate employer ACA 50-FTE Applicable Large Employer penalties, ICHRA affordability safe harbors, SECURE 2.0 auto-enrollment, and state Auto-IRA mandates. |
| `report_spec_issue` | Flag an outdated fee schedule, statutory rate, effective date, or broken partner URL for review. |

---

## Example Prompts

- *"At $140,000/month GMV with a $72 AOV and 15% international cards, compare 3-year TCO across Shopify Grow, Advanced, Plus, and BigCommerce."*
- *"Calculate the landed US import duty, MPF, and HMF per unit for 2,000 units under HTS 4202.92.3100 imported by ocean from Vietnam at $6.40 FOB."*
- *"Compare marketplace referral, fulfillment, and refund-retention fees on a $38 apparel SKU across Amazon, Walmart, TikTok Shop, and Faire."*
- *"Screen our trailing-12-month state sales against economic nexus thresholds for CA ($520k), TX ($480k), NY ($310k, 140 orders), and FL ($115k)."*
- *"Compare employer payroll tax overhead and exempt salary floors for a $78,000 operations manager hired in California vs. Texas."*

---

## Methodology, Privacy & Terms

- **Methodology & Sources:** Fee comparisons and break-even models are strictly deterministic and compiled from cited public rate cards and statutory schedules. Vendors cannot pay to alter formulas or rankings. See https://marginmkr.com/methodology.
- **Input Privacy:** All MarginMkr calculators operate on numerical inputs and category parameters you supply — no store credentials, accounting OAuth tokens, or customer PII are ever requested.
- **Legal:** [Privacy Policy](https://marginmkr.com/privacy) · [Terms of Service](https://marginmkr.com/terms)

## License

Documentation and connector configuration files in this repository are released under the [MIT License](LICENSE).
