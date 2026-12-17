# STATUS.md — VeriSource Build State & GTM Focus

> **Milestone History Archive:** Full `M0.1–M120+` chronological ledger moved to [docs/archive/STATUS_HISTORY_2026.md](docs/archive/STATUS_HISTORY_2026.md) to keep session context lean.

## Current Production State
- **Web App:** `https://verisource.dev` (Vercel Next.js + Supabase RLS + Stripe billing + 25% recurring Partner Engine)
- **Streamable HTTP MCP Server:** `https://mcp.verisource.dev/mcp` (Cloudflare Worker `@modelcontextprotocol/server` v2.4, KV cache, Official MCP Registry `dev.verisource/mcp@1.0.0` + Glama)
- **Workspace Root:** `C:\Antigravity\VeriSource\verisource-monorepo` (run `cmd /c "cd /d C:\Antigravity\VeriSource\verisource-monorepo && npx --yes pnpm@9.15.0 <args>"`)
- **Official Antigravity Plugin Bundle:** `antigravity-plugin/` (wraps `https://mcp.verisource.dev/mcp` for Partner Marketplace distribution)

## Locked Architectural & Distribution Invariants
1. **Product Surface Feature Freeze (`M120+`):** Core product, CLI, `/mcp` (5 tools), homepage, and 3-Tab Console are **100% feature-complete**. Focus `100%` on outbound GTM, warm deal closing (8 organic signups + 37 opened briefs), programmatic `/reports` & `/vs/[matchup]` SEO rows, and Antigravity Marketplace distribution.
2. **Quality Gate (`>= 9.5/10`):** Zero banned AI lexicon (`delve`, `tapestry`, `elevate`, `seamless`, `comprehensive`, etc.) across all web, `/audit/[slug]`, `/agents.md`, and `/llms.txt` outputs.
3. **3-Tab UI Cap & Security:** `['sidePanel', 'activeTab']` least-privilege MV3 extension; Supabase `trg_protect_profile_billing`; SSRF guards; `1` cached / `10` live credit `/mcp` metering.
4. **Patient Zero Shipping Truth:** `aurearoasters.com` (`$22–$28`, `2+` bags free shipping) · `mosaicroasters.com` (`$50+` free US shipping, `$54.95` 3-Bag Flight, 25-mi Springfield delivery).

## Next 3 Immediate Priorities
1. Submit `antigravity-plugin/` to the official Antigravity Partner Marketplace.
2. Convert the 8 organic B2B signups and 37 opened agency briefs (`growth_ops/queue/WARM_OPENED_FOLLOWUPS.md`).
3. Dogfood VeriSource GEO audits across Anchor DataWorks, Mosaic, and Aurea domains for public case studies.
