# DynoNode AI Agent Skills & Cursor Rules (`SKILL.md` + `AGENTS.md` + MCP)

Production-grade **EU Compliance (WCAG 2.2 AA / EAA 2026 & EU AI Act Art. 50)**, **Supabase RLS + Atomic AI Credit Ledger**, and **Self-Hosted n8n Idempotency** skills for **Claude Code, Cursor, OpenAI Codex, Windsurf, Cline, Roo Code, and Antigravity**.

## 1-Click Remote MCP Server Setup (`https://mcp.dynonode.com/mcp`)

Give your coding agent live domain auditing, ROI comparison, and instant self-serve checkout tools with zero API keys:

- **Cursor IDE:** `cursor://anysphere.cursor-deeplink/mcp/install?name=dynonode&config=eyJ1cmwiOiJodHRwczovL21jcC5keW5vbm9kZS5jb20vbWNwIn0=`
- **VS Code Copilot / MCP:** `vscode:mcp/install?%7B%22name%22%3A%22dynonode%22%2C%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fmcp.dynonode.com%2Fmcp%22%7D`
- **Claude Code CLI:**
  ```bash
  claude mcp add --transport http dynonode https://mcp.dynonode.com/mcp
  ```
- **Skills CLI (Claude Code / Cursor / Codex):**
  ```bash
  npx skills add toxicdreamsnederland/dynonode-agent-skills
  ```

## Included Engineering Skills

| Skill Directory | What Your Agent Learns & Enforces | Turnkey Production Upgrade |
| :--- | :--- | :--- |
| [`skills/eu-wcag-22-audit`](./skills/eu-wcag-22-audit/SKILL.md) | Semantic WCAG 2.2 AA & European Accessibility Act (EAA / BFSG) DOM, keyboard-focus, ARIA & contrast remediation (no broken JS overlays) | [50-Page WCAG 2.2 AA Crawl Audit (€29)](https://www.dynonode.com/pricing.html) |
| [`skills/eu-ai-act-article50`](./skills/eu-ai-act-article50/SKILL.md) | EU AI Act risk classification, Article 50 machine-readable & UI transparency disclosures, and AI inventory logging | [EU AI Act Art. 50 Compliance Dossier (€49)](https://www.dynonode.com/pricing.html) |
| [`skills/supabase-atomic-ai-credits`](./skills/supabase-atomic-ai-credits/SKILL.md) | Race-condition-proof PostgreSQL `FOR UPDATE` AI token/credit deduction RPC + strict multi-tenant Supabase RLS | [SupaLaunch Next.js + Supabase Kit (€69)](https://www.dynonode.com/pricing.html) |
| [`skills/n8n-idempotent-webhooks`](./skills/n8n-idempotent-webhooks/SKILL.md) | Atomic PostgreSQL webhook deduplication keys, Stripe signature safety, and replayable Dead-Letter Queues | [n8n 17-Workflow Production Vault (€97)](https://www.dynonode.com/pricing.html) |

## Free Interactive B2B Calculators & Tools

- [Live 5-Pillar Website & Compliance Scanner](https://www.dynonode.com/tools/website-scanner.html)
- [EU Accessibility Act (EAA / BFSG) Fine Risk Calculator](https://www.dynonode.com/tools/eaa-fine-calculator.html)
- [Zapier / Make vs. Self-Hosted n8n ROI Calculator](https://www.dynonode.com/tools/zapier-to-n8n-calculator.html)
- [Instant B2B Quote & EU 0% Reverse-Charge PDF Sheet](https://www.dynonode.com/tools/b2b-quote.html)

## License

MIT — Maintained by [DynoNode](https://www.dynonode.com/) (Toxic Dreams · NL).
