# STATUS.md — VeriSource Build State & GTM Focus

> **Milestone History Archive:** Full `M0.1–M120+` chronological ledger moved to [docs/archive/STATUS_HISTORY_2026.md](docs/archive/STATUS_HISTORY_2026.md) to keep session context lean.

## Current Production State
- **Web App:** `https://verisource.dev` (Vercel Next.js + Supabase RLS + Stripe billing + 25% recurring Partner Engine; `115/115` E2E & `>= 9.5/10` Quality Gate green; all `178` `/audit/[slug]` briefs extended through `2027-06-30`)
- **Streamable HTTP MCP Server:** `https://mcp.verisource.dev/mcp` & OAuth 2.1 `https://mcp.verisource.dev/oauth/mcp` (Cloudflare Worker `@modelcontextprotocol/server` v2.4, allowlisted for Google Antigravity Local & Remote Agents + Claude + ChatGPT, Official MCP Registry `dev.verisource/mcp@1.0.0` + Glama)
- **Workspace Root:** `C:\Antigravity\VeriSource\verisource-monorepo` (`pnpm` `9.15.0` installed natively)
- **Official Antigravity Plugin Bundle:** `antigravity-plugin/` (`agy plugin validate --strict` `EXIT 0`, **SUBMITTED `2026-12-17`** to the Google Antigravity Partner Marketplace under `Anchor DataWorks LLC`)

## Locked Architectural & Distribution Invariants
1. **Product Surface Feature Freeze (`M120+`):** Core product, CLI, `/mcp` (5 tools), homepage, and 3-Tab Console are **100% feature-complete**. Focus `100%` on outbound GTM, warm deal closing (`9` non-internal signups / `8` B2B & active organic signups + `37` opened briefs + Watchdog human-open leads), programmatic `/reports` & `/vs/[matchup]` SEO rows, and Antigravity Marketplace distribution.
2. **Quality Gate (`>= 9.5/10`):** Zero banned AI lexicon (`delve`, `tapestry`, `elevate`, `seamless`, `comprehensive`, etc.) across all web, `/audit/[slug]`, `/agents.md`, and `/llms.txt` outputs.
3. **3-Tab UI Cap & Security:** `['sidePanel', 'activeTab']` least-privilege MV3 extension; Supabase `trg_protect_profile_billing`; SSRF guards; `1` cached / `10` live credit `/mcp` metering; rolling `+90d` fixture `expires_at`.
4. **Patient Zero Shipping Truth:** `aurearoasters.com` (`$22–$28`, `2+` bags free shipping) · `mosaicroasters.com` (`$50+` free US shipping, `$54.95` 3-Bag Flight, 25-mi Springfield delivery).

## Next 3 Immediate Priorities
1. Review & click **Send** on the `6` fresh `10.0/10` 2-sentence warm agency Gmail drafts in `verisourcedev@gmail.com` (discarding the `10` older pre-Dec-11 duplicate drafts) + track Partner Marketplace review.
2. Publish the `N = 550` empirical AI search readiness posts on `r/GEO_optimization`, `r/shopify`, LinkedIn, and `Show HN` to restart top-of-funnel organic signups.
3. Dogfood VeriSource GEO audits across Anchor DataWorks, Mosaic, and Aurea domains for public case studies.
