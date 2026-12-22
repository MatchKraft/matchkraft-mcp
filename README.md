# MatchKraft MCP Server

[![MCP Registry](https://img.shields.io/badge/MCP_Registry-listed-1f6feb)](https://registry.modelcontextprotocol.io/v0/servers?search=matchkraft)
[![License: MIT](https://img.shields.io/badge/License-MIT-3fb950)](LICENSE)
[![Website](https://img.shields.io/badge/Website-matchkraft.com-8957e5)](https://www.matchkraft.com)

Connect any MCP-compatible AI client — Claude, Claude Code, Cursor, and others —
directly to [MatchKraft](https://www.matchkraft.com)'s B2B email data tools.
**Verify emails, find business emails, and scan domains** from inside your AI
workflows.

MatchKraft is a B2B data-quality platform built around **accuracy and
deliverability** — not cheap lead lists. This MCP server is **hosted** at
`https://mcp.matchkraft.com`, so there's nothing to install or run: point your
client at the endpoint with your API key and go.

> **Hosted service — no setup required.**
> You don't clone or run this repository. It's the connection guide and the
> [MCP registry](https://modelcontextprotocol.io/registry) manifest
> ([`server.json`](server.json)) for the hosted MatchKraft MCP server.
> Get an API key at **[app.matchkraft.com](https://app.matchkraft.com/signup)**.

## Tools

| Tool | What it does |
|------|--------------|
| `check_credits` | Show your plan and remaining credits (email validation / finding / domain scan). Read-only — consumes no credits. |
| `validate_emails` | Verify a list of email addresses. Returns `Verified` / `Verified/AcceptAll` / `Invalid` / `Unknown`, with MX details. |
| `find_emails` | Find business email addresses from `{ firstName, lastName, website }` records. |
| `scan_domains` | Scan domains for their published email addresses. |
| `check_job_status` | Look up or resume a previously submitted job by `jobId` + `jobType`. |

The server handles MatchKraft's asynchronous job model for you: it batches large
lists, submits them in turn (MatchKraft runs one job at a time per key), and
polls for completion. If a batch takes too long it returns an `in_progress`
status plus a `jobId` you can resume later with `check_job_status`.

## Connect

- **Endpoint:** `https://mcp.matchkraft.com/mcp`
- **Transport:** Streamable HTTP
- **Auth:** send your MatchKraft API key as a bearer token —

  ```
  Authorization: Bearer YOUR_MATCHKRAFT_API_KEY
  ```

Get your API key from your MatchKraft dashboard at
[app.matchkraft.com](https://app.matchkraft.com). Each request is scoped to the
key you send; nothing is stored server-side.

### Claude Code (CLI)

```bash
claude mcp add --transport http matchkraft https://mcp.matchkraft.com/mcp \
  --header "Authorization: Bearer YOUR_MATCHKRAFT_API_KEY"
```

### Generic MCP client config

```json
{
  "mcpServers": {
    "matchkraft": {
      "type": "http",
      "url": "https://mcp.matchkraft.com/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_MATCHKRAFT_API_KEY"
      }
    }
  }
}
```

### Clients without a custom-header field

Some "add custom connector" dialogs don't let you set request headers. For
those, put the key directly in the URL instead:

```
https://mcp.matchkraft.com/mcp/YOUR_MATCHKRAFT_API_KEY
```

The key then appears in the URL (so it can show up in logs or a shared
screenshot) — prefer the header form whenever your client supports it.

## Example prompts

Once connected, just ask your assistant in plain language:

- *"Check my MatchKraft credits."*
- *"Verify these 200 emails and tell me which ones are deliverable."*
- *"Find the work email for Jane Doe at acme.com."*
- *"Scan these domains and list the emails you find."*

## Links

- **Website:** https://www.matchkraft.com
- **App & API keys:** https://app.matchkraft.com
- **API documentation:** https://www.matchkraft.com/api
- **Products:** Email Verifier · Email Finder · Domain Scan

## About

Hosted and maintained by [MatchKraft](https://www.matchkraft.com). The server
implementation is proprietary; this repository provides the connection details
and the MCP registry manifest (`server.json`).

Listed on the official [MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=matchkraft)
as `io.github.MatchKraft/matchkraft-mcp`.

## License

[MIT](LICENSE) — applies to this repository's documentation and manifest.
