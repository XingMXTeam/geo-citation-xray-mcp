# GEO Citation X-Ray MCP Server

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-xingmxteam-geo-citation-xray-mcp-ba9d7fdc/badge.svg)](https://www.tensorblock.co/mcp/servers/github-xingmxteam-geo-citation-xray-mcp-ba9d7fdc)

> **Find out why ChatGPT & Perplexity recommend your competitors — and fix it directly inside Claude Code or Cursor.**

A free, hosted **Streamable HTTP MCP Server** + Web Console built for **Shopify / DTC stores** and **SaaS / Indie web products**.

- **Web App (free, no sign-up):** https://maoxunxing.com/ai/geo-health-check/
- **Remote MCP Endpoint (Streamable HTTP):** `https://maoxunxing.com/ai/api/mcp/`
- **Official MCP Registry:** `io.github.XingMXTeam/geo-citation-xray-mcp` ([verify live](https://registry.modelcontextprotocol.io/v0.1/servers?search=io.github.XingMXTeam/geo-citation-xray-mcp))

---

## Real-World Benchmark Findings (16 Live Sites Audited)

We probed 16 well-known Shopify/DTC and SaaS sites with real AI search crawler User-Agents (`OAI-SearchBot`, `ChatGPT-User`, `PerplexityBot`, `Claude-SearchBot`):

| Site | Track | Real-Bot Finding | Why `robots.txt` Alone Misses It |
| :--- | :--- | :--- | :--- |
| `ridge.com` | Shopify | **4/4 AI bots HTTP 403** | `robots.txt` allows AI bots, but Cloudflare WAF silently blocks them |
| `bombas.com` | Shopify | **PerplexityBot & Claude-SearchBot HTTP 429** | OpenAI bots get 200, while Perplexity & Claude are silently rate-limited |
| `gymshark.com` | Shopify | **Severe CSR blindspot** | Raw no-JS HTML has near-zero readable product copy |
| `posthog.com` | SaaS | **Severe CSR blindspot** | Heavy client-side shell reduces extractable raw HTML copy |
| `ugmonk.com` / `orbitkey.com` | Shopify | **45/100 AI shopping schema** | Missing `Product`/`Offer`, `MerchantReturnPolicy`, `OfferShippingDetails`, `AggregateRating` |
| `cal.com` / `dub.co` / `tally.so` | SaaS | **100/100 SaaS readiness** | All 4 bots 200, SSR pricing, JSON-LD, and comparison pages intact |

---

## Why This Exists

Most "GEO / AI visibility" dashboards charge $95–$250/mo for vanity Share-of-Voice charts — or run blog-style hygiene checks that tell a Shopify store to add an "author byline".

**GEO Citation X-Ray MCP** gives your coding agent real live diagnostics:

1. **Catch Silent Cloudflare / WAF 403 Blocks:** Sends real HTTP probes using `OAI-SearchBot`, `ChatGPT-User`, `PerplexityBot`, and `Claude-SearchBot` User-Agents — catching sites where `robots.txt` says `Allow` while the edge firewall silently returns `403` or `429`.
2. **Dual-Track Shopify & SaaS Readiness:**
   - **Shopify / E-commerce:** Inspects `/products.json`, `Product` + `Offer` (price/availability), `OfferShippingDetails`, `MerchantReturnPolicy`, `AggregateRating`, and raw no-JS HTML visibility.
   - **SaaS / Web Products:** Inspects SSR vs empty CSR shell risk, crawlable `/pricing` numbers, `SoftwareApplication` + `Organization (sameAs)` JSON-LD, and `vs` / competitor comparison pages.
3. **Live Perplexity Buyer Prompt X-Ray:** Queries real search-grounded AI with non-branded buyer questions, exposes which competitors are winning, and lists the exact **Reddit threads, review listicles, and directories** AI cited.
4. **Drop-In Code Patches:** Generates pre-filled `robots.txt` + Cloudflare WAF Skip Rules, Shopify `snippets/geo-product-schema.liquid`, SaaS JSON-LD, and a high-intent competitor comparison page draft.

---

## Quick Install (5 Seconds)

### Claude Code
```bash
claude mcp add --transport http geo-citation-xray https://maoxunxing.com/ai/api/mcp/
```

### Cursor (`.cursor/mcp.json`) / Claude Desktop
```json
{
  "mcpServers": {
    "geo-citation-xray": {
      "url": "https://maoxunxing.com/ai/api/mcp/"
    }
  }
}
```

---

## Available MCP Tools

| Tool | Description |
| :--- | :--- |
| `check_ai_bot_access` | Real HTTP probes with `OAI-SearchBot`, `ChatGPT-User`, `PerplexityBot`, and `Claude-SearchBot` UAs to catch silent WAF 403/429 blocks. |
| `audit_ai_readiness` | Dual-track Shopify/E-commerce & SaaS audit (CSR blindspot, Product/Offer/ReturnPolicy or SoftwareApplication/Pricing/Comparison readiness). |
| `xray_ai_recommendations` | Queries live search-grounded AI with real buyer prompts to show recommendation status, winning competitors, and exact cited Reddit/review/directory URLs. |
| `generate_geo_fix_pack` | Generates ready-to-apply `robots.txt`, Cloudflare WAF rule, Shopify Liquid / SaaS JSON-LD patches, comparison page draft, and off-site outreach plan. |

---

## Example Prompts Inside Claude Code / Cursor

- *"Use `check_ai_bot_access` on `https://mystore.com` and verify none of the 4 AI search bots get a Cloudflare 403."*
- *"Run `xray_ai_recommendations` for `https://mysaas.com` on 'best lightweight CRM for solo agencies' and show me which Reddit threads and review blogs AI cited."*
- *"Run `generate_geo_fix_pack` on `https://mystore.com` and apply the Shopify Product+Offer+ReturnPolicy JSON-LD snippet to my theme."*

---

## License

MIT
