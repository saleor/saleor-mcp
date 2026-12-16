# Saleor MCP

## Saleor Cloud (3.23+)

Install the hosted [Saleor MCP app](https://apps.saleor.io/apps/mcp) from your Saleor Dashboard. Follow the [setup guide](https://docs.saleor.io/developer/app-store/apps/mcp/overview) to connect your AI assistant using staff OAuth or an agent access key.

The app supports read and write operations, including high-impact mutations. You can review permission upgrades and track requests in the Activity log.

> [!WARNING]
> Header-based connections to `https://mcp.saleor.app/` are deprecated. If your client sends `X-Saleor-API-URL` and `X-Saleor-Auth-Token` to this address, install the app and reconnect your client. Saleor forwards these requests only during the transition.

## Self-hosted Saleor

This repository provides an open-source, read-only Python server for Saleor 3.21+. Run it on your own infrastructure to let AI assistants query products, customers, and orders through the Model Context Protocol (MCP).

### Installation

You'll need Python 3.12 or later and [uv](https://docs.astral.sh/uv/).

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

The Streamable HTTP endpoint is available at `http://localhost:6000/mcp`. If you deploy with the included `Dockerfile`, the server listens on port `8000`.

### Configuration

#### Request headers

Include both headers in each request to the MCP server.

- `X-Saleor-API-URL` — The URL of your Saleor GraphQL endpoint.
- `X-Saleor-Auth-Token` — A Saleor API token with `MANAGE_PRODUCTS` and `MANAGE_ORDERS` permissions.

#### Allowed API domains

Set the `ALLOWED_DOMAIN_PATTERN` environment variable to a regular expression that matches the full URL in `X-Saleor-API-URL`. By default, the server allows any domain.

For example, `https://[a-z0-9-]+\.example\.com/graphql/` allows URLs such as `https://store.example.com/graphql/`.

### Connect an AI assistant

Use a client that supports Streamable HTTP and custom headers. For GitHub Copilot in VS Code, add the following configuration to `mcp.json`. Replace the sample token and GraphQL URL with your own. If the MCP server runs remotely, replace `http://localhost:6000/mcp` with its endpoint.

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

### Development

To regenerate the Saleor API client from the GraphQL schema, run [ariadne-codegen](https://github.com/mirumee/ariadne-codegen/) with the configuration in `pyproject.toml`.

```bash
uv run ariadne-codegen
```
