# IndieAPIs — Unified 96-API Catalog & Dynamic MCP Gateway Reference

**[IndieAPIs](https://indieapis.com)** gives developers and AI agents **one unified API key** (`X-IndieAPIs-Key`), a **dynamic Streamable HTTP MCP gateway** (`POST https://indieapis.com/mcp`), and **atomic hard monthly spend caps** — once 100% of a plan quota is reached, the gateway returns `HTTP 429 quota_exceeded` with **$0 runaway overage charges**.

- **Catalog & Live Playground:** [https://indieapis.com](https://indieapis.com)
- **Developer Docs & OpenAPI:** [https://indieapis.com/docs](https://indieapis.com/docs)
- **Official Quickstart & Postman Collection:** [https://github.com/alik472/indieapis-mcp-quickstart](https://github.com/alik472/indieapis-mcp-quickstart)
- **Machine-Readable Catalog (`llms.txt`):** [https://indieapis.com/llms.txt](https://indieapis.com/llms.txt)
- **Glama MCP Connector:** [glama.ai/mcp/connectors/io.github.alik472/indieapis](https://glama.ai/mcp/connectors/io.github.alik472/indieapis)

## Connect via Streamable HTTP MCP (Claude Desktop, Claude Code, Cursor, Windsurf)

```json
{
  "mcpServers": {
    "indieapis": {
      "url": "https://indieapis.com/mcp",
      "headers": {
        "X-IndieAPIs-Key": "ia_live_your_key_here"
      }
    }
  }
}
```

- **Unified MCP (`https://indieapis.com/mcp`):** Exposes `list_apis`, `search_apis`, `get_api_docs`, `subscribe_free`, `my_subscriptions`, `call_api`, plus publisher tools — AND dynamically exposes every endpoint of your subscribed APIs as native `<slug>__<endpoint>` tools.
- **Per-API Scoped MCP (`https://indieapis.com/mcp/<slug>`):** Scope an agent strictly to a single API (e.g., `https://indieapis.com/mcp/solocatalog`).
- **Keyless Discovery:** `GET https://indieapis.com/mcp` and discovery calls (`list_apis`, `search_apis`, `get_api_docs`) work even before creating a key.

## Built-In First-Party APIs

| Slug | API | Category | Key Endpoints | Live Page |
| --- | --- | --- | --- | --- |
| `global-football-data` | **Global Football Data API (1,800+ leagues)** | Sports | `24 endpoints: /fixtures, /standings, /leagues, /teams, /momentum (xG), /players, /transfers, /injuries` | [Docs](https://indieapis.com/apis/global-football-data) |
| `solocatalog` | **SoloCatalog — OEM Auto Parts EPC API** | Automotive | `GET /parts?vin=&q=, GET /decode?vin=, GET /brands` | [Docs](https://indieapis.com/apis/solocatalog) |
| `oem-vin-decoder` | **VinCode — OEM VIN & Chassis Decoder API** | Automotive | `GET /decode?vin=, GET /check?vin=` | [Docs](https://indieapis.com/apis/oem-vin-decoder) |
| `central-bank-fx-rates` | **Central Bank FX & Metals API** | Finance | `GET /rates, GET /convert?from=&to=&amount=, GET /live` | [Docs](https://indieapis.com/apis/central-bank-fx-rates) |
| `ai-watermark-remover` | **AI Watermark Remover API** | AI Tools | `GET /info, POST /remove` | [Docs](https://indieapis.com/apis/ai-watermark-remover) |
| `indexmywebsite` | **IndexMyWebsite — SEO Indexing & Sitemap API** | Developer | `GET /inspect-sitemap?url=, POST /indexnow/ping, GET /sites, POST /sites/submit` | [Docs](https://indieapis.com/apis/indexmywebsite) |
| `flashslides` | **FlashSlides — AI Presentation Generator API** | AI Tools | `GET /info, POST /presentations, GET /presentations/status?slug=` | [Docs](https://indieapis.com/apis/flashslides) |
| `webpage-to-markdown` | **Webpage to Markdown API (LLM Ready)** | AI Tools | `GET /convert?url=` | [Docs](https://indieapis.com/apis/webpage-to-markdown) |

## 96 Live Production APIs by Category

| Category | Highlighted APIs |
| --- | --- |
| **Geo, Weather & Travel** | Weather, US ZIP Codes, Global Airports, GeoDB Cities (138k+), Reverse Geocoding, Street Driving Routing, Astrology/Moon, USGS Earthquakes, World Universities (10k+) |
| **Finance, Tax & Compliance** | Global 160+ FX, Central Bank FX, Crypto Prices/News, GLEIF LEI & SEC EDGAR Filings, VAT/GST/US Sales Tax, PDF Invoice Generator, Loan/Mortgage, SWIFT/BIC & ABA, PPP SaaS Pricing, Portfolio Optimizer |
| **SEO, Security & Web Intel** | Website Contacts Extractor, SEO On-Page & Broken Links, Subdomain CT Finder, Threat URL/IOC Scanner, IP Blocklist Intel, SPF/DKIM/DMARC, RSS-to-JSON, HTTP Uptime Probe, Robots.txt Tester, Security Headers/CSP, IndexMyWebsite |
| **Documents, Media & Utilities** | Image Optimizer/Smart Crop, HTML/Markdown-to-PDF, Zebra ZPL Label Converter, Social/OG/Code Mockup PNGs, Spreadsheet/CSV Query, Webpage to Markdown, SVG Avatars/Badges/Sparklines, QR/Email/Phone/Domain/IP/BIN validators |
| **NLP, AI & Developer Tools** | Resume Parser, Skills Taxonomy, Text-to-Emotion, Code Language Detector, NLP Sentiment/Spellcheck, OpenAPI/Postman Transformer, Cron Parser, JWT/Crypto/Hash, JSON/YAML/CSV, SemVer/npm/PyPI, KV & Encrypted Secrets Vault |
| **Sports, Automotive & Lifestyle** | Global Football Data (1,800+ leagues), SoloCatalog OEM Auto Parts, VinCode VIN Decoder, Car Specs (46k+), ExerciseDB, Food/UPC Nutrition (3M+), Health/BMI/TDEE/1RM, Recipes, Books/ISBN, Active Jobs DB |

## Zero-Dependency CLI (`npx indieapis`) & Direct REST

```bash
export INDIEAPIS_API_KEY="ia_live_your_key_here"
npx indieapis apis
npx indieapis docs global-football-data
npx indieapis subscribe global-football-data
npx indieapis call global-football-data /leagues --param country=England
```

```bash
curl -s "https://api.indieapis.com/v1/global-football-data/leagues?country=England" \
  -H "X-IndieAPIs-Key: ia_live_your_key_here"
```
