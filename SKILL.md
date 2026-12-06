---
name: dynonode-compliance-and-finops-mcp
description: Deterministic WCAG 2.2 AA / ADA / EAA static-DOM auditing, EU AI Act Art. 50 conformity, 82-country statutory rules, LLM token FinOps math, and 10s multi-currency B2B quotes via DynoNode Remote MCP.
---

# DynoNode Global Engineering & Compliance Skill (v6.0)

Connect any MCP client directly over Streamable HTTP (zero API key required for readiness scans & calculators):

```bash
claude mcp add --transport http dynonode https://pay.dynonode.com/mcp
```

Or add to `.cursor/mcp.json` / `claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "dynonode": {
      "url": "https://pay.dynonode.com/mcp"
    }
  }
}
```

## Available Live Tools (8 Tools)
1. `audit_website_readiness` — Deterministic 5-pillar static-DOM audit (WCAG 2.2 AA, security headers, Schema.org, /llms.txt).
2. `estimate_llm_token_spend` — Production LLM cost simulator with reasoning multipliers & prompt-cache cliffs.
3. `check_country_compliance_obligations` — Exact statutory web/AI/VAT rules across 82 countries (ADA, EAA, BFSG, RGAA, Loi 96, DDA).
4. `generate_b2b_instant_quote` — Generates a 30-day multi-currency B2B quote (EUR, USD, AUD, CAD, GBP, SGD, CHF, MXN) with PO# & 0% export VAT outside EU.
5. `list_dynonode_catalog` — Lists bounded fixed-price packages with explicit caps.
6. `create_stripe_checkout` — Creates a direct Stripe Checkout link.
7. `get_order_status` — Retrieves fulfillment status.
8. `verify_license_token` — Validates offline/online ECDSA & Ed25519 licenses.
