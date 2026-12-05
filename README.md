# IndieAPIs — 96 Live REST APIs & Dynamic MCP Gateway Reference (2026)

Developer reference catalog, MCP integration configs, CLI snippets, and hard-spend-cap architecture guide for **[IndieAPIs](https://indieapis.com)** (companion to [`alik472/indieapis-mcp-quickstart`](https://github.com/alik472/indieapis-mcp-quickstart)).

- **Browse All 96 Live APIs:** [https://indieapis.com](https://indieapis.com)
- **Unified Streamable HTTP MCP Server:** `POST https://indieapis.com/mcp`
- **Official Quickstart, OpenAPI & Postman:** [https://github.com/alik472/indieapis-mcp-quickstart](https://github.com/alik472/indieapis-mcp-quickstart)
- **Glama MCP Connector:** [glama.ai/mcp/connectors/io.github.alik472/indieapis](https://glama.ai/mcp/connectors/io.github.alik472/indieapis)
- **Static Reference Site (GitHub Pages):** [https://alik472.github.io/indieapis-catalog-reference/](https://alik472.github.io/indieapis-catalog-reference/)

## Key Advantages for Developers & AI Agents
- **One Unified Key (`X-IndieAPIs-Key`):** Call 96 production APIs under `https://api.indieapis.com/v1/<slug>/...` without juggling dozens of dashboards.
- **Atomic Hard Monthly Spend Caps:** Strict `HTTP 429 quota_exceeded` at 100% usage — **$0 runaway AI agent bills**.
- **Native Dynamic MCP + CLI:** Connect in 30 seconds via `https://indieapis.com/mcp` or run `npx indieapis`.

## Included Resources
- [`docs/mcp-gateway-and-catalog.md`](docs/mcp-gateway-and-catalog.md) — MCP setup, 8 first-party APIs, and 96-API category directory
- [`docs/hard-spend-caps-for-ai-agents.md`](docs/hard-spend-caps-for-ai-agents.md) — Quota headers, scoped MCP endpoints, and publisher tiers
- [`pdfs/`](pdfs/) — Downloadable developer cheat sheets
