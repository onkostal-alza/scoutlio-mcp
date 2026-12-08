# Installing the Scoutlio MCP server

Scoutlio is a hosted remote MCP server. Nothing needs to be downloaded, built or run locally, and no API key is needed.

Add this to the MCP settings:

```json
{
  "mcpServers": {
    "scoutlio": { "type": "streamableHttp", "url": "https://scoutlio.com/mcp" }
  }
}
```

`check_page` and `get_plans` work right away. The first tool that needs the user's Scoutlio account starts an OAuth sign-in in the browser, where the user can sign in or create a free account.
