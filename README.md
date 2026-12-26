# 702 Alliance — Remote MCP Server & Open Directory API

**702 Alliance** is a free directory and community network for independent, locally owned businesses across eight Southern Nevada areas: **Las Vegas, Henderson, Summerlin, North Las Vegas, Boulder City, Blue Diamond, Mesquite, and Pahrump**.

This repository documents the live, read-only remote **Model Context Protocol (MCP)** server and open JSON/Markdown discovery endpoints hosted at [`https://702alliance.com/`](https://702alliance.com/).

## Remote MCP Endpoint

- **Endpoint:** `https://702alliance.com/mcp`
- **Transport:** Streamable HTTP (`POST`, JSON-RPC 2.0)
- **Authentication:** None required (public read-only directory)
- **Server Version:** `1.2.0` (`protocolVersion`: `2025-03-26`)

### Client Configuration Example

```json
{
  "mcpServers": {
    "702-alliance": {
      "url": "https://702alliance.com/mcp"
    }
  }
}
```

## Available MCP Tools

| Tool | Description |
|---|---|
| `search` | Search independent local businesses across Las Vegas, Henderson, Summerlin, North Las Vegas, Boulder City, Blue Diamond, Mesquite, and Pahrump by trade, name, owner, or area. |
| `fetch` | Retrieve a single business's full profile with dated verification status, owner Q&A highlights, best-fit notes, and peer vouches. |
| `get_verification_standards` | Read the public verification standards and editorial criteria published at `https://702alliance.com/verification/`. |
| `list_trades` | List trade categories represented in the directory with live business counts. |
| `get_member_guides` | List or read free small-business AI how-to guides and step-by-step instructions. |
| `list_how_tos` | List available small-business how-to guides. |
| `read_how_to` | Read one complete how-to guide with steps and prompts. |

## Open Machine-Readable Endpoints

- **LLMs Summary:** `https://702alliance.com/llms.txt`
- **LLMs Full Corpus:** `https://702alliance.com/llms-full.txt`
- **OpenAPI Spec:** `https://702alliance.com/openapi.json`
- **Members JSON API:** `https://702alliance.com/api/members.json`
- **Verification Standards JSON:** `https://702alliance.com/api/verification.json`
- **Atom/RSS Feed:** `https://702alliance.com/feed.xml`

## Quick Smoke Test

```bash
curl -s -X POST https://702alliance.com/mcp \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list","params":{}}'
```

## Website

- [`https://702alliance.com/`](https://702alliance.com/)
