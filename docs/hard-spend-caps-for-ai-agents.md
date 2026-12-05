# Preventing Runaway AI Agent API Bills: Atomic Hard Monthly Spend Caps

Autonomous coding agents and LLM workflows frequently enter retry loops or fan out thousands of tool calls in minutes. Traditional metered API marketplaces let bills silently run into hundreds or thousands of dollars before an email alert fires.

## How IndieAPIs Enforces Hard Spend Caps
1. **One Key, Per-API Monthly Quotas:** Every API subscription on [https://indieapis.com](https://indieapis.com) carries an explicit monthly request limit (starting with a **$0 free tier**, zero credit card required).
2. **Atomic Quota Enforcement at the Gateway:** Every response from `https://api.indieapis.com/v1/<slug>/...` returns `X-Quota-Limit`, `X-Quota-Used`, `X-Quota-Remaining`, and `X-Quota-Reset` headers (and structured `quota` fields inside MCP tool responses).
3. **Hard Stop at 100% (`HTTP 429 quota_exceeded`):** The moment `remaining === 0`, requests stop cleanly with **$0 overage charges**.
4. **Scoped Per-API MCP Endpoints:** Give narrow-privilege agents `https://indieapis.com/mcp/<slug>` instead of full catalog access so one misbehaving prompt cannot touch unrelated subscriptions.

## Publisher Multi-Tier Pricing Support
API authors can monetize their own REST APIs with **1–10 custom hard-capped pricing tiers** via [https://indieapis.com/publish](https://indieapis.com/publish), REST API (`/api/v1/publisher/apis`), CLI (`npx indieapis publish`), or MCP (`publish_api` / `manage_api_plans`).
