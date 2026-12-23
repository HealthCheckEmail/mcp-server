<p align="center"><img src="icon.png" width="80" alt="HealthCheck Email logo"></p>

# Email health check by HealthCheck Email

**Remote MCP server for [HealthCheck Email](https://healthcheckemail.com): check SPF, DKIM, DMARC and MX health, DMARC readiness and alerts for your monitored domains.**

```
https://mcp.healthcheckemail.com/mcp
```

Streamable HTTP with OAuth 2.1 (dynamic client registration, PKCE). There is nothing to install or host: add the URL as a remote MCP server in Claude, ChatGPT, Cursor or any MCP client, sign in with your HealthCheck Email account and approve access.

[Website](https://healthcheckemail.com) · [Claude plugin](https://github.com/HealthCheckEmail/plugin) · [n8n node](https://github.com/HealthCheckEmail/n8n-nodes-healthcheckemail) · [All integrations](https://github.com/HealthCheckEmail)

## Setup by client

- **Claude:** Settings → Connectors → Add custom connector → `https://mcp.healthcheckemail.com/mcp`, or install the [plugin](https://github.com/HealthCheckEmail/plugin).
- **Claude Code:** `claude mcp add --transport http healthcheckemail https://mcp.healthcheckemail.com/mcp`
- **Cursor / VS Code / others:** add a remote server with URL `https://mcp.healthcheckemail.com/mcp`; the client opens the sign-in page.

## Links

[Privacy](https://healthcheckemail.com/privacy/) · [Terms](https://healthcheckemail.com/terms/) · Support: [hello@healthcheckemail.com](mailto:hello@healthcheckemail.com)

This repository holds the public listing (`server.json` for the [official MCP Registry](https://registry.modelcontextprotocol.io)); the server itself is hosted by HealthCheck Email. MIT license.
