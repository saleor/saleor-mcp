# Saleor MCP Server (Self-Hosted)

An open-source, read-only Model Context Protocol (MCP) server for **self-hosted** Saleor Commerce instances, enabling integration with AI assistants and tools.

## Which Saleor MCP should I use?

- **Using Saleor Cloud (3.23+)?** Use the hosted **[Saleor MCP](https://apps.saleor.io/apps/mcp)** app from the Saleor App Store. It powers `https://mcp.saleor.app/` and supports staff OAuth, agent access keys, reviewed read/write and high-impact mutations, permission upgrades, and an Activity log. Install it from your Saleor Dashboard and see the [Saleor MCP documentation](https://docs.saleor.io/developer/app-store/apps/mcp/overview) to get started.
- **Self-hosted Saleor?** Stay here. This repository provides the open-source, read-only Python MCP server that you can deploy and run in your own infrastructure.

> [!WARNING]
> **Legacy hosted `https://mcp.saleor.app/` header-token setup is deprecated / obsolete.**
> Connecting to `https://mcp.saleor.app/` with `X-Saleor-API-URL` and `X-Saleor-Auth-Token` headers has been replaced by the hosted [Saleor MCP app](https://apps.saleor.io/apps/mcp) for Saleor Cloud. Legacy header-based traffic to `https://mcp.saleor.app/` is only temporarily forwarded during the transition — existing setups should migrate to the Saleor MCP app installed from the Saleor Dashboard (see the [documentation](https://docs.saleor.io/developer/app-store/apps/mcp/overview)).

## Getting Started (Self-Hosted)

The self-hosted Saleor MCP server allows AI assistants to interact with your Saleor instance to fetch data about products, customers, and orders. This server is **read-only** — it does not trigger any mutations in the Saleor API.

It exposes a Streamable HTTP endpoint at `/mcp` and is compatible with Saleor 3.21+.

## Installation

The following instructions will help you set up and run the Saleor MCP server locally or in your own infrastructure.

### Prerequisites

- Python 3.12 or higher
- [uv](https://docs.astral.sh/uv/) package manager

### Setup

1. **Clone the repository**

   ```bash
   git clone git@github.com:saleor/saleor-mcp.git
   cd saleor-mcp
   ```

2. **Install dependencies**

   ```bash
   uv sync
   ```

3. **Run the MCP server locally**

   ```bash
   uv run saleor-mcp
   ```

   The server will start on `http://localhost:6000` (Streamable HTTP endpoint: `http://localhost:6000/mcp`).

   You can also build and run the server in your own infrastructure using the included `Dockerfile` (which listens on port `8000`).

## Configuration

### `X-Saleor-API-URL` and `X-Saleor-Auth-Token` headers

The self-hosted Saleor MCP server uses two HTTP headers to configure the connection to your Saleor API:

- `X-Saleor-API-URL` - The URL of your Saleor GraphQL API endpoint.
- `X-Saleor-Auth-Token` - The authentication token for accessing the Saleor API. The token must have `MANAGE_PRODUCTS` and `MANAGE_ORDERS` permissions to access the available tools.

Make sure to include these headers in your requests to your self-hosted MCP server.

### `ALLOWED_DOMAIN_PATTERN` env variable

The `ALLOWED_DOMAIN_PATTERN` environment variable is used to specify a regex pattern for allowed API domains that the MCP server can connect to. When set, the server will validate the `X-Saleor-API-URL` header against this pattern. If not set, any domain is allowed. Pattern must include escaping for special characters.

Example: `https:\/\/.*\.example\.com\/graphql\/` - allows any subdomain of `example.com` and the `/graphql/` path.

## Integration with AI Assistants

The self-hosted Saleor MCP server can be enabled in AI assistants that support custom MCP servers using Streamable HTTP and custom headers.

Below is an example configuration for VSCode / Copilot using an `mcp.json` file pointing to a locally running server (replace the URL with your deployed self-hosted MCP endpoint if hosted remotely):

```json
{
  "servers": {
    "saleor-mcp": {
      "type": "http",
      "url": "http://localhost:6000/mcp",
      "headers": {
        "X-Saleor-Auth-Token": "eyJhb...",
        "X-Saleor-API-URL": "https://your-saleor-instance.example.com/graphql/"
      }
    }
  }
}
```

## Development

This project uses [ariadne-codegen](https://github.com/mirumee/ariadne-codegen/) to generate Saleor API client code from the GraphQL schema. See `pyproject.toml` for configuration.
To regenerate the client locally run:

```bash
ariadne-codegen
```
