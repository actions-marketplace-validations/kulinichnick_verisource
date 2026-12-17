---
name: verisource-geo-audit
description: >-
  Run AI Search Visibility (GEO) audits, crawler WAF probes (GPTBot, OAI-SearchBot,
  PerplexityBot, ClaudeBot, Google-Extended), competitor protocol X-Rays, brand
  hallucination checks, and syntax-verified JSON-LD, /llms.txt, and /agents.md
  fix generation via VeriSource's live Streamable HTTP MCP server.
---

# VeriSource AI Search & GEO Readiness

Use the `verisource_verisource-geo` MCP server (`https://mcp.verisource.dev/mcp`) whenever auditing a public domain's readiness for AI answer engines (ChatGPT Search, Google Gemini, Perplexity), comparing a domain against a competitor, or generating structured `schema.org` `JSON-LD`, `/llms.txt`, and `/agents.md` fixes.

## Core Workflow

1. **Zero-Key Baseline Domain Scan (`scan_domain_ai_readiness`):**
   Run `scan_domain_ai_readiness` on the target public domain (`0` credits, no API key required). Report the AI Visibility Score (`0–100`), detected CMS platform, `/robots.txt` and edge WAF HTTP status across `GPTBot`, `OAI-SearchBot`, `PerplexityBot`, and `ClaudeBot`, 3-pillar `JSON-LD` coverage (`Organization`/`LocalBusiness`, `FAQPage`, `Offer`), `/llms.txt`, `/agents.md`, and Shopify `/api/ucp/mcp` status.
2. **Head-to-Head Competitor X-Ray (`compare_competitor_protocol_xray`):**
   When benchmarking against a rival domain (requires Pro/Agency entitlement via OAuth 2.1 at `https://mcp.verisource.dev/oauth/mcp` or `vs_live_...` Bearer token), call `compare_competitor_protocol_xray` with `own_domain` and `rival_domain` to diff all 6 HTTP and structured-data dimensions.
3. **Hallucination & Citation Gap Audit (`check_brand_hallucinations`, `get_citation_gaps_and_fanouts`):**
   Verify answer-engine pricing, shipping, and policy claims against the domain's Brand Truth Sheet and surface third-party citation gaps (`Reddit`, `G2`, `Clutch`, editorial press) plus observed search fanout sub-queries.
4. **Generate Syntax-Verified Fixes (`generate_geo_fix_bundle`):**
   Produce ready-to-deploy `JSON-LD`, `/llms.txt`, `/agents.md`, `/ai-facts`, or Shopify `templates/agents.md.liquid` bundles tailored to the target CMS, then confirm deployed `JSON-LD` parses cleanly via `JSON.parse()` with `@context: "https://schema.org"`.
