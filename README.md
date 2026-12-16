# Cadenzova

Let your AI plan, write, schedule and measure your social media, with your approval.

Cadenzova connects Claude to your Cadenzova account (MCP server at `https://mcp.cadenzova.com/claude/mcp`,
run by Cadenzova). Claude reads your brand, products, calendar and results, writes and checks posts for Pinterest,
Instagram, TikTok, YouTube Shorts, X, Bluesky and LinkedIn, and schedules them. Posts wait for your approval
unless you choose Autopilot.

## AI models used by this server

Most tools only read or store your data; Claude writes the posts itself. A few optional tools send your
request to another AI model, which writes the answer instead of Claude:

| Tool | What the other model does | Model | Run by |
|---|---|---|---|
| `suggest_captions` | Writes one caption per platform from your draft or image | Claude Sonnet | Anthropic, called by Cadenzova |
| `ask_strategist` | Answers your question about the brand's results and what to post next | Claude Sonnet | Anthropic, called by Cadenzova |
| `import_product` | Reads a product page and drafts the product's name and description | Claude Haiku | Anthropic, called by Cadenzova |

Cadenzova (cadenzova.com) runs the server and makes these calls with its own API keys; the providers process
the request under their API terms and Cadenzova's privacy policy (https://cadenzova.com/privacy). These tools
use AI credits from your Cadenzova plan.

This server does not generate images, video or audio with AI models. Images in posts are your own photos,
uploads or Pinterest layouts made from them.

## Skills

- `/plan-my-week`: plans, writes and checks next week's posts and leaves them for your approval.
- `/monthly-review`: explains the last 30 days and records what to change.

## Install

In Claude Code:

```
/plugin marketplace add cadenzova/cadenzova-claude-plugin
/plugin install cadenzova@cadenzova
```

Then run `/mcp`, choose `cadenzova`, and sign in with your Cadenzova account. On the consent screen choose
**Draft and approve** so every post waits for you.

Without the plugin, the server alone:

```bash
claude mcp add --scope user --transport http cadenzova https://mcp.cadenzova.com/claude/mcp
```

## What it contains

- `.claude-plugin/` the plugin and marketplace listing
- `.mcp.json` the Cadenzova server address (no secrets)
- `skills/` the two skill instructions

No passwords or keys are stored here. Your sign-in stays in Claude Code and your Cadenzova account.

## Links

- Website: https://cadenzova.com/features/ai-agents
- API docs: https://mcp.cadenzova.com/v1/docs
- Privacy: https://cadenzova.com/privacy · Terms: https://cadenzova.com/terms
- Support: the support form in the Cadenzova app

This repository is a published copy of the plugin folder. Changes are made in the Cadenzova product repository
and copied here.

## Licence

MIT. See [LICENSE](LICENSE).
