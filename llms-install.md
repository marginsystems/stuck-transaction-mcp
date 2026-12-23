# Installing the Stuck Transactions MCP server

For AI coding agents (Cline, Claude Code, Cursor, Windsurf, Codex) that set this server up. It needs no account, API key or OAuth.

## Option 1: remote server (recommended)

- Server name: `stuck-transaction`
- Transport: Streamable HTTP
- URL: `https://hashlore.com/mcp`

```json
{
  "mcpServers": {
    "stuck-transaction": {
      "url": "https://hashlore.com/mcp"
    }
  }
}
```

## Option 2: local stdio bridge

Needs Node.js 20 or newer.

```json
{
  "mcpServers": {
    "stuck-transaction": {
      "command": "npx",
      "args": ["-y", "stuck-transaction-mcp"]
    }
  }
}
```

## Check that it works

Call `check_address` with `{"address":"1A1zP1eP5QGefi2DMPTfTL5SLmv7DivfNa"}`. The answer has to say that this is a Bitcoin address with a correct checksum.
