# monday.com MCP

Connect ADI agents and assistants to [monday.com](https://developer.monday.com/apps/docs/monday-mcp) through monday.com's official remote Model Context Protocol (MCP) server. Query boards, create and update items, change statuses, post updates, and track team projects.

| kind | name | what it is |
| --- | --- | --- |
| mcp | `monday` | monday.com's official Streamable HTTP MCP server (`https://mcp.monday.com/mcp`) |

## What it does

- **Boards & items** — Search and inspect boards, groups, columns, and project items.
- **Status updates** — Create items, update statuses, assign owners, and post updates.
- **Project reporting** — Summarize bottlenecks, deadlines, and sprint progress.

## Install it

```sh
adi-mono marketplace install adi/monday
```

This registers the `monday` MCP server definition (`https://mcp.monday.com/mcp`, Streamable HTTP transport) in your ADI MCP store.

Attach it to any ADI agent in **Settings → Agents** or via CLI:

```sh
adi-mono agents save <your-agent> --mcp monday
```

Verify the server definition:

```sh
adi-mono mcp show monday
```

## Authentication

- **Transport**: Streamable HTTP (`https://mcp.monday.com/mcp`)
- **Auth**: OAuth 2.1 — sign in with your monday.com account when prompted.

## Verify

Once connected and authenticated, try asking your agent:

> "List my active monday.com boards and overdue items."

## Links

- Official MCP documentation: https://developer.monday.com/apps/docs/monday-mcp
