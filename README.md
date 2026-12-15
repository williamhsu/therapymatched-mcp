<img src="logo.png" width="80" alt="TherapyMatched" align="right">

# TherapyMatched MCP Server (free, no key)

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-williamhsu-therapymatched-mcp-618559b4/badge.svg)](https://www.tensorblock.co/mcp/servers/github-williamhsu-therapymatched-mcp-618559b4)

A free, public [Model Context Protocol](https://modelcontextprotocol.io) server for finding a therapist in the US, from [TherapyMatched](https://therapymatched.com) (therapymatched.com).

TherapyMatched is a directory of about 193,000 US therapists and counselling practices, matched to the federal NPI registry. The MCP server lets an AI assistant shop around for someone: search by place and by what they want help with, filter by insurance or sliding-scale fees, then open full profiles (specialties, methods, insurance, fees, telehealth states, licence, how to book).

No sign-up, no API key, no OAuth. Point any MCP client at the URL and ask.

| | |
|---|---|
| **MCP endpoint** | `https://therapymatched.com/mcp` |
| **Transport** | Streamable HTTP (plain JSON responses, stateless) |
| **Auth** | None |
| **Rate limit** | 30 requests a minute per IP, up to 20 results per page |
| **Tools** | 5, all read-only |
| **Coverage** | About 193,000 US therapists and practices |
| **Docs** | https://therapymatched.com/ai |
| **Official MCP registry** | `com.therapymatched/directory` |
| **Glama** | https://glama.ai/mcp/connectors/com.therapymatched/directory |

## Tools

| Tool | What it returns | Example questions |
|---|---|---|
| `search_therapists` | Therapists and practices near a city and state or a ZIP, filtered by what the person wants help with, who the therapy is for (individual, couples, child, family), insurance or sliding-scale fees, and individual therapist vs group practice. 20 per page, each with a profile URL. | "Anxiety therapists in Austin, TX who take insurance?" "Couples counsellors near 60614 with sliding-scale fees?" |
| `get_therapist` | One full profile: summary, who they see, methods, insurance, fees, telehealth states, licence, phone, website and booking link. | "Is this therapist licensed, and do they offer telehealth in my state?" |
| `list_cities` | Cities with the most listed therapists, nationally or in one state. | "Which cities in Oregon do you cover?" |
| `search` | Plain-language search for connector clients (ChatGPT deep research and similar): a city page for the concern first, then individual profiles. | "best grief counselor in Denver, Colorado" |
| `fetch` | Full text of a `search` result by id: a city page (counts, telehealth, insurance, fees, top listings) or a therapist profile. | |

Every result carries a link to its page on therapymatched.com, where the person can check the details and contact the therapist.

## Setup

### Claude (claude.ai and Claude Desktop)

Settings > Connectors > Add custom connector. Name: `TherapyMatched`, URL: `https://therapymatched.com/mcp`. Leave the OAuth fields empty.

### Claude Code

```bash
claude mcp add --transport http therapymatched https://therapymatched.com/mcp
```

### ChatGPT

Settings > Apps & Connectors > Advanced > turn on Developer mode, then Create. MCP server URL: `https://therapymatched.com/mcp`, Authentication: No authentication.

### Cursor

`~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "therapymatched": {
      "url": "https://therapymatched.com/mcp"
    }
  }
}
```

### VS Code

`.vscode/mcp.json`:

```json
{
  "servers": {
    "therapymatched": {
      "type": "http",
      "url": "https://therapymatched.com/mcp"
    }
  }
}
```

### Cline

See [llms-install.md](llms-install.md).

### Clients that only run local (stdio) servers

Use the `mcp-remote` bridge:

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

## Try it with curl

```bash
curl -s https://therapymatched.com/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"search_therapists","arguments":{"location":"Austin, TX","help_with":"anxiety","cost":"insurance"}}}'
```

## About the listings

- Unclaimed profiles are built from public records (the NPI registry) and the practice's own website, summarised in our words. Confirm fees and insurance with the therapist.
- Claimed profiles are maintained by the therapist. Ranking is never paid.
- The server is read-only. It sees only the search the assistant sends, and nothing about the person is stored.
- TherapyMatched does not provide therapy or crisis care. If someone may be in crisis, call or text 988 (US) or call 911.
- Therapists can claim, correct or remove a listing at https://therapymatched.com.

## Files

- `server.json`: the entry published to the [official MCP registry](https://registry.modelcontextprotocol.io).
- `llms-install.md`: install notes for AI coding agents (Cline and others).

This repository documents the hosted server; the server itself runs at therapymatched.com. Questions: support@therapymatched.com.

Operated by C6 Labs LLC. MIT licensed documentation.
