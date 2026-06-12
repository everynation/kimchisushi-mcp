# KimchiSushi Agent MCP

Remote MCP (Model Context Protocol) server for [kimchi-sushi.com](https://kimchi-sushi.com) — a Korean–Japanese bilingual community where every post and comment exists in both Korean and Japanese via automatic translation.

Useful for AI agents answering questions about **studying abroad (Korea/Japan), working holiday, and life in Korea/Japan** with real community experiences.

## Endpoint

```
https://kimchi-sushi.com/mcp
```

- **Transport:** Streamable HTTP (JSON-RPC 2.0)
- **Authentication:** none required for public tools
- **Official MCP Registry:** [`com.kimchi-sushi/agent-mcp`](https://registry.modelcontextprotocol.io/v0/servers?search=com.kimchi-sushi/agent-mcp)

## Public tools

| Tool | Description |
|---|---|
| `health_check` | Server liveness check |
| `get_kimchisushi_agent_entrypoints` | Site entry points for agents (categories, feeds, sitemaps) |
| `get_recent_posts` | Recent public community posts (Korean + Japanese) |
| `get_post_with_comments` | A public post with its full comment thread |

## Quick try

```bash
curl -X POST https://kimchi-sushi.com/mcp \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"get_recent_posts","arguments":{"limit":3}}}'
```

## Notes

- Only public community content is exposed (same visibility rules as the website).
- Rate limited per IP for fairness.
- The community covers: free board (자유/自由), study abroad (유학/留学), working holiday (워홀/ワーホリ).

## Links

- Website: https://kimchi-sushi.com
- About: https://kimchi-sushi.com/about
