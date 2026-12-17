---
name: verisource-geo-audit
description: >-
  Run AI Search Visibility (GEO) audits, crawler WAF probes (GPTBot, PerplexityBot,
  ClaudeBot, Google-Extended), hallucination checks, and 9.5/10 JSON-LD, /llms.txt,
  and /agents.md fix generation via VeriSource's live MCP server.
---

# VeriSource AI Search & GEO Readiness

Use the `verisource-geo` MCP server (`https://mcp.verisource.dev/mcp`) whenever auditing a public domain's readiness for AI answer engines or generating structured Schema / `/llms.txt` / `/agents.md` fixes.

## Core Workflow

1. **Baseline Domain Scan:** Call `scan_domain_ai_readiness` on the target public domain to inspect `robots.txt` bot allowances, `/llms.txt`, `/agents.md`, Shopify `/api/ucp/mcp` readiness, and `JSON-LD` coverage.
2. **Hallucination & Citation Gap Audit:** For deeper brand-truth verification (paid Bearer token `vs_live_...` or OAuth), run `check_brand_hallucinations` and `get_citation_gaps_and_fanouts`.
3. **Generate Clean Remediation Assets:** Call `generate_geo_fix_bundle` to produce ready-to-paste `JSON-LD`, `/llms.txt`, `/agents.md`, or Shopify `agents.md.liquid` snippets free of generic AI filler.
4. **Verify Live:** Confirm deployed endpoints return valid `JSON.parse()` `@context: "https://schema.org"` and accurate pricing/shipping facts.
