# Scoutlio MCP server

[Scoutlio](https://scoutlio.com) watches any web page or price and alerts you when it changes. 14-day free trial, no card.

This repository documents Scoutlio's **hosted remote MCP server**. There is nothing to install: add the URL below to your AI assistant.

```
https://scoutlio.com/mcp
```

- Transport: Streamable HTTP
- Sign-in: OAuth 2.1 with dynamic client registration (sign in or create a free Scoutlio account when the assistant asks)
- Official MCP Registry: `com.scoutlio/scoutlio`
- Full guide: https://scoutlio.com/en/use-cases/ai-assistants

## Demo

Scoutlio in Claude: checking a page and the plans without an account, then signing in, watching a page, listing monitors, reading recent changes and deleting a monitor.

![Scoutlio MCP demo](demo/scoutlio-mcp-demo.gif)

Video: [demo/scoutlio-mcp-demo.mp4](demo/scoutlio-mcp-demo.mp4)

## What it does

Scoutlio is a website change monitor. Connect it to your AI assistant and ask it to watch a page, track a product price, or tell you what changed. Scoutlio checks the page on a schedule (every 5 minutes to daily) and alerts you by email, or by Telegram, Slack or webhook on the Plus plan.

Without an account the assistant can test-check any public page (`check_page`) and show the plans (`get_plans`). After you sign in with your Scoutlio account (new accounts: 14 days of Plus free, no card) it can create, list, change, pause and delete monitors, run a check right now and read exactly which lines were added or removed.

Typical uses: new rental or job listings, price drops and restocks, competitor pricing pages, tenders and official notices.

## Tools

| Tool | Account | What it does |
| --- | --- | --- |
| `check_page` | no | Fetch a page once and show the text or price Scoutlio would watch |
| `get_plans` | no | Plans, limits and prices |
| `get_account` | yes | Your plan, limits and number of monitors |
| `list_monitors`, `get_monitor` | yes | Your watched pages |
| `create_monitor` | yes | Start watching a page or price |
| `update_monitor` | yes | Rename, change interval or selector, pause or resume |
| `delete_monitor` | yes | Stop watching a page (cannot be undone) |
| `check_monitor_now` | yes | Check a page right now |
| `list_changes`, `get_change` | yes | Detected changes and the exact lines added or removed |
| `upgrade_plan` | yes | Secure Stripe payment link for a paid plan |

## Connect

**Claude** (claude.ai, desktop): Settings → Connectors → Add custom connector → URL `https://scoutlio.com/mcp`.

**ChatGPT**: Settings → Apps → developer mode → create a connector with URL `https://scoutlio.com/mcp`.

**Claude Code**:

```
claude mcp add --transport http scoutlio https://scoutlio.com/mcp
```

**Gemini CLI**:

```
gemini extensions install https://github.com/onkostal-alza/scoutlio-mcp
```

**Cursor, VS Code, Cline, Windsurf and other clients** (`mcp.json`):

```json
{
  "mcpServers": {
    "scoutlio": { "type": "http", "url": "https://scoutlio.com/mcp" }
  }
}
```

The first tool that needs your account opens the Scoutlio sign-in page in your browser.

## Example prompts

- "Watch https://news.ycombinator.com and email me when it changes."
- "Can Scoutlio read the price on this product page, and alert me when it drops?"
- "What changed on my watched pages this week?"

## Links

- Website: https://scoutlio.com
- Privacy: https://scoutlio.com/en/privacy
- Terms: https://scoutlio.com/en/terms
- Support: info@scoutlio.com

The server itself is operated by Scoutlio and is not open source; this repository holds its public documentation and registry metadata.
