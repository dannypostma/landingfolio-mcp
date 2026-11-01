# Installing Landingfolio MCP (for AI agents)

Landingfolio MCP is a remote server. There is nothing to download or build.

1. Ask the user for their Landingfolio token. They get a free one at https://www.landingfolio.com/mcp (sign up, then copy the token from the dashboard). It starts with `lf_`.
2. Add this server to the MCP settings file:

```json
{
  "mcpServers": {
    "landingfolio": {
      "type": "streamableHttp",
      "url": "https://mcp.landingfolio.com/mcp",
      "headers": { "Authorization": "Bearer lf_USER_TOKEN" }
    }
  }
}
```

3. Check it works: call `list_categories`. It returns the component categories (hero, pricing, testimonials, …).

A 401 error means the token is missing or wrong. Free tokens get 20 component fetches a day.
