# IndexMyWebsite MCP Server, REST API v1 & Post-Deploy CLI Workflow

Automate post-deploy search indexing directly from Claude Code, Cursor, Windsurf, OpenClaw, or GitHub Actions via **[IndexMyWebsite](https://indexmywebsite.com)**.

- **Streamable HTTP MCP Endpoint:** `POST https://indexmywebsite.com/mcp` (`Authorization: Bearer imw_...`)
- **REST API v1 Base:** `https://indexmywebsite.com/api/v1`
- **Zero-Dependency Node 20+ CLI:** `https://indexmywebsite.com/cli.mjs`
- **Agent Skill File:** `https://indexmywebsite.com/SKILL.md`

## MCP Configuration (Claude / Cursor / Windsurf)

```json
{
  "mcpServers": {
    "indexmywebsite": {
      "url": "https://indexmywebsite.com/mcp",
      "headers": {
        "Authorization": "Bearer imw_your_api_key"
      }
    }
  }
}
```

### Built-In MCP Tools
- `list_sites` — List connected sites and URL status counts
- `get_site_summary` — Inspect engine readiness, sitemaps, and recent jobs
- `sync_sitemap` — Fetch XML sitemap and queue new/updated URLs
- `submit_urls` — Submit up to 500 same-origin URLs immediately
- `check_url_status` — Inspect honest delivery + observed GSC indexing state
- `list_recent_jobs` — Review recent provider responses and retry queue

## Post-Deploy CLI Example

```bash
curl -fsSL https://indexmywebsite.com/cli.mjs -o indexmywebsite.mjs
export INDEXMYWEBSITE_API_KEY="imw_your_api_key"

node indexmywebsite.mjs sites --json
node indexmywebsite.mjs submit 42 https://example.com/new-page --json
node indexmywebsite.mjs status 42 --url https://example.com/new-page
```

Create an API key free at [https://indexmywebsite.com/settings#api-keys](https://indexmywebsite.com/settings#api-keys) · Full docs: [https://indexmywebsite.com/developers](https://indexmywebsite.com/developers).
