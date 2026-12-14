# Installing the TherapyMatched MCP server

This is a hosted remote MCP server. There is nothing to clone, build or run, and no API key.

- URL: `https://therapymatched.com/mcp`
- Transport: Streamable HTTP
- Auth: none

## Cline

Add this to `cline_mcp_settings.json`:

```json
{
  "mcpServers": {
    "therapymatched": {
      "type": "streamableHttp",
      "url": "https://therapymatched.com/mcp",
      "disabled": false,
      "autoApprove": []
    }
  }
}
```

If the client only supports local (stdio) servers, use the `mcp-remote` bridge instead:

```json
{
  "mcpServers": {
    "therapymatched": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://therapymatched.com/mcp"]
    }
  }
}
```

## Check it works

Call `search_therapists` with `{"location": "Austin, TX", "help_with": "anxiety"}`. It should return Austin therapists who work with anxiety, each with specialties, insurance, fees and a therapymatched.com profile link.
