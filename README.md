# Stuck Transactions MCP server

[![npm version](https://img.shields.io/npm/v/stuck-transaction-mcp.svg)](https://www.npmjs.com/package/stuck-transaction-mcp)
[![CI](https://github.com/marginsystems/stuck-transaction-mcp/actions/workflows/ci.yml/badge.svg)](https://github.com/marginsystems/stuck-transaction-mcp/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-marginsystems-stuck-transaction-mcp-47df7268/badge.svg)](https://www.tensorblock.co/mcp/servers/github-marginsystems-stuck-transaction-mcp-47df7268)


An MCP server that finds out why a crypto transaction has not arrived, and what to do about it without paying twice.

It reads Bitcoin, Ethereum, Base, BNB Chain, Polygon, Arbitrum, OP Mainnet, Avalanche, Solana and Tron.

Made by [Hashlore](https://hashlore.com). No account, no API key.

| | |
| --- | --- |
| Remote MCP server | `https://hashlore.com/mcp` |
| The same tool as a web page | [hashlore.com/tools/stuck-transaction](https://hashlore.com/tools/stuck-transaction) |
| REST API | [hashlore.com/v1](https://hashlore.com/v1), [OpenAPI](https://hashlore.com/v1/openapi.json) |
| Local stdio bridge | `npx -y stuck-transaction-mcp` |
| MCP Registry name | `io.github.marginsystems/stuck-transaction` |

If it helps you, a star on this repo helps other people find it.

## Ask your agent

> My Bitcoin withdrawal has been pending since yesterday. This is the transaction id. What is wrong, and what can I do?

> All my MetaMask transactions are stuck. This is my address. Which one blocks the rest, and what fee replaces it?

> I sent USDT to this address on the wrong network. Is it lost?

## Tools

| Tool | What it does |
| --- | --- |
| `diagnose_transaction` | Says whether a transaction arrived, waits, failed, was replaced or was dropped, why, and what to do. Takes a transaction id or an explorer link. |
| `fee_to_unstick` | The exact fee that moves a waiting Bitcoin transaction: to replace it (RBF) or to pull it along (CPFP). |
| `find_blocking_transaction` | The transaction that holds up an Ethereum account, why, and the lowest fees that replace it. |
| `check_address` | Which networks an address can belong to, whether its checksum is right, and what happens to coins sent to it on another network. |

Every tool is read-only. The limit is 60 calls a minute per network address.

## What an answer looks like

For a payment that had been waiting for more than two days, `diagnose_transaction` answered:

> This Bitcoin transaction is waiting. It pays 13 sats for 125 vB, 0.104 sat/vB. The next block takes transactions from 0.206 sat/vB up, so it is in block 4 of the queue. It has waited 54.9 hours. Do not make the payment again as a new transaction. Both can arrive, and you would pay twice.

The full answer also holds the data behind it, the sources and the time it is from.

## Connect

### Claude Code

```bash
claude mcp add --transport http stuck-transaction https://hashlore.com/mcp
```

### Claude and ChatGPT

Add a custom connector with this address and no sign-in:

```text
https://hashlore.com/mcp
```

### Cursor and other `mcpServers` clients

```json
{
  "mcpServers": {
    "stuck-transaction": {
      "url": "https://hashlore.com/mcp"
    }
  }
}
```

### VS Code

In `.vscode/mcp.json`:

```json
{
  "servers": {
    "stuck-transaction": {
      "type": "http",
      "url": "https://hashlore.com/mcp"
    }
  }
}
```

### Gemini CLI

```bash
gemini extensions install https://github.com/marginsystems/stuck-transaction-mcp
```

### Clients that only run local servers

The bridge in this repo passes messages between a local client and the hosted server. It needs Node.js 20 or newer and has no dependencies.

```bash
claude mcp add stuck-transaction -- npx -y stuck-transaction-mcp
```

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

`STUCK_TRANSACTION_MCP_URL` or `--url` points it at another address.

## Use it without MCP

Every tool also answers over plain HTTP:

```bash
curl "https://hashlore.com/v1/check_address?address=1A1zP1eP5QGefi2DMPTfTL5SLmv7DivfNa&coin=BTC&sent_on=bnb"
```

An answer has a `summary` in plain words, the `data` behind it, the `sources` and the time it is from (`asOf`).

## Where the answers come from

It reads public nodes and block explorers of each network. Every answer names the ones it used.

## Good to know

- It only reads. It never signs or sends a transaction, and it never needs a private key or a recovery phrase.
- A transaction that is not found is no reason to pay again.
- To tell a dropped transaction from one that never existed, the server remembers waiting transactions for 30 days: their id and public chain data, nothing about who asked.

## Develop

```bash
npm test
node bin/stuck-transaction-mcp.mjs --help
```

## License

MIT
