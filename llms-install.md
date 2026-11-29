# Installing the Weeple Logistics Tools MCP server

This is a **remote** MCP server. There is nothing to clone, build or install, and no API key.

- URL: `https://www.weeple.in/mcp`
- Transport: Streamable HTTP
- Authentication: none

## Cline

Add this to `cline_mcp_settings.json`:

```json
{
  "mcpServers": {
    "weeple": {
      "type": "streamableHttp",
      "url": "https://www.weeple.in/mcp",
      "disabled": false
    }
  }
}
```

## Clients that only support local (stdio) servers

```json
{
  "mcpServers": {
    "weeple": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://www.weeple.in/mcp"]
    }
  }
}
```

## Check that it works

Ask: "What is the CFT of 12 cartons of 24 x 18 x 18 inches?" – the `run_calculator` tool should return 54 CFT.
