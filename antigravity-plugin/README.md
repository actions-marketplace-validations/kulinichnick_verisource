# VeriSource — AI Search & GEO Readiness

Connects Google Antigravity directly to VeriSource's stateless Streamable HTTP MCP server (`https://mcp.verisource.dev/mcp`, published on the Official MCP Registry as `dev.verisource/mcp@1.0.0`).

Most sites lose ChatGPT Search, Google Gemini, and Perplexity citations to silent edge WAF `HTTP 403` blocks, missing `FAQPage` and `Offer` `JSON-LD`, or blank stock `/agents.md` files. VeriSource runs live read-only HTTPS protocol probes and outputs syntax-validated fixes across 7 CMS stacks (`Shopify`, `WordPress`, `Webflow`, `Wix`, `Squarespace`, `Framer`, and `Next.js`).

## Instant Zero-Key Preview

No API key is required on install. Click any starter prompt above or invoke `scan_domain_ai_readiness` on any public domain (`0` credits, up to 3 custom domains/IP/day, 24-hour edge cache) to inspect:

- **5-Bot Crawler & WAF Access:** `GPTBot`, `OAI-SearchBot`, `PerplexityBot`, `ClaudeBot`, and `Google-Extended` `/robots.txt` rules plus edge `HTTP 200` vs. `403` verification.
- **3-Pillar `schema.org` `JSON-LD`:** Checks initial non-JS HTML for Entity Identity (`Organization` / `LocalBusiness`), `FAQPage` Q&A blocks, and `Offer` pricing attributes.
- **Agent Protocol Files:** Verifies `/llms.txt`, `/agents.md`, and Shopify `/api/ucp/mcp` readiness (distinguishing stock Shopify boilerplate from verified brand policies).

## Included MCP Tools (`verisource_verisource-geo`)

| Tool | Tier & Credit Cost | Output |
| --- | --- | --- |
| `scan_domain_ai_readiness` | **Free** (`0` credits) | AI Visibility Score (`0–100`), CMS fingerprint, 5-bot WAF check, 3-pillar `JSON-LD` audit, and `/llms.txt` + `/agents.md` status. |
| `get_citation_gaps_and_fanouts` | **Pro / Agency** (`1` cached / `10` live) | Mention vs. Citation rates across ChatGPT, Gemini, and Perplexity, categorized competitor citation URLs, and search fanout sub-queries. |
| `check_brand_hallucinations` | **Pro / Agency** (`1` cached / `10` live) | Audits answer-engine pricing, shipping, and feature claims line-by-line against your verified Brand Truth Sheet. |
| `generate_geo_fix_bundle` | **Pro / Agency** (`1` cached / `10` live) | Ready-to-commit `JSON-LD` (`JSON.parse()` verified), `/llms.txt`, `/agents.md`, `/ai-facts`, and Shopify `agents.md.liquid` overrides. |
| `compare_competitor_protocol_xray` | **Pro / Agency** (`1` cached / `10` live) | Side-by-side 6-dimension HTTP, non-JS token density, and `JSON-LD` diff against any rival domain plus `[Brand] vs. [Rival]` HTML table. |

## Connecting Paid Tools (Pro & Agency Workspaces)

To run paid multi-engine hallucination diffs, competitor X-Rays, and full 7-CMS fix bundles:

1. **OAuth 2.1 + PKCE (`S256`):** Point remote or OAuth-enabled MCP clients to `https://mcp.verisource.dev/oauth/mcp` (supports RFC 8414 discovery and RFC 7591 Dynamic Client Registration for Antigravity local surfaces and Remote Agents).
2. **SHA-256 Bearer Key:** Mint a `vs_live_...` key inside [https://verisource.dev/dashboard](https://verisource.dev/dashboard) (`Pro` `$99/mo` includes `1,000` credits/mo with a `$0` 7-day trial; `Agency` `$249/mo` includes `5,000` credits/mo and 15 white-label client workspaces).

## Links & Support

- **Platform & Free Web Scanner:** [https://verisource.dev](https://verisource.dev)
- **MCP Integration Guide:** [https://verisource.dev/mcp-guide](https://verisource.dev/mcp-guide)
- **Crawler Transparency & `/robots.txt` Spec:** [https://verisource.dev/scanner](https://verisource.dev/scanner)
- **Support:** `nick@verisource.dev`
