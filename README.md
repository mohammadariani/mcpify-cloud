# MCPify Cloud v2

A cloud-hosted, multi-project Remote MCP service. The Chrome extension captures a website snapshot and publishes it to this service. Each published site gets its own HTTPS MCP endpoint and a unique bearer token.

## Architecture

- Chrome Manifest V3 extension: captures visible page structure from the active tab.
- Cloud service: Node.js + Express.
- MCP transport: Streamable HTTP, stateless JSON responses.
- Storage: JSON files in `DATA_DIR` (persistent disk required).
- Authentication: admin bearer token for publishing; per-project bearer token for MCP access.
- Generated tools: `get_page_overview`, `search_page_text`, `list_page_links`, `inspect_page_forms`, `read_page_tables`.

This is a read-only snapshot MCP. It does not submit forms, click buttons, inspect hidden APIs, or reuse browser cookies/session state.

## Run locally with Docker

1. Copy `.env.example` to `.env`.
2. Set `MCPIFY_ADMIN_TOKEN` to a unique random secret of at least 32 characters.
3. Keep `PUBLIC_BASE_URL=http://localhost:8787` for local testing.
4. Run:

   ```bash
   docker compose up --build -d
   ```

5. Check `http://localhost:8787/health`.

Without Docker:

```bash
cp .env.example .env
# edit .env
npm install
npm start
```

## Deploy to Render (one example)

1. Push this folder to a private Git repository.
2. Create a new Render Blueprint from the repository (`render.yaml`).
3. Set `MCPIFY_ADMIN_TOKEN` to a strong random value.
4. Set `PUBLIC_BASE_URL` to the final HTTPS service URL, e.g. `https://mcpify-cloud.onrender.com`.
5. Deploy. Confirm `/health` returns `{ "ok": true }`.
6. Ensure the persistent disk is mounted at `/app/data`.

Other cloud providers are fine if they support Node 20+, HTTPS, environment variables, and persistent storage. Do not deploy this JSON-file storage version on ephemeral storage.

## Load the Chrome extension

1. Open `chrome://extensions`.
2. Enable Developer mode.
3. Click Load unpacked.
4. Select the `extension/` folder.
5. Pin MCPify to the toolbar.
6. Open a normal HTTP(S) website.
7. Open the extension and enter:
   - Cloud server URL
   - `MCPIFY_ADMIN_TOKEN`
   - Project name
8. Click **Publish Remote MCP**.
9. Copy the MCP endpoint and bearer token. The token is only shown at creation time.

## Connect a client

Endpoint format:

```text
https://YOUR-HOST/mcp/PROJECT-SLUG
```

Authorization header:

```text
Authorization: Bearer YOUR-PROJECT-TOKEN
```

The server uses Streamable HTTP and per-project bearer-token authentication. The client must support both that transport and the configured authentication method.

### Claude

Claude supports remote MCP custom connectors. Add the public HTTPS endpoint in Claude's Connectors area and choose API key authentication, sent as `Authorization: Bearer ...`, if that option is available in your account's connector setup. Claude's remote connector service must be able to reach the endpoint on standard HTTPS port 443. Plan and organization permissions apply.

### ChatGPT

OpenAI documents custom remote MCP connections in ChatGPT for Business and Enterprise/Edu workspaces on ChatGPT web. Add a custom MCP server from Plugins, enter the public HTTPS endpoint, configure authentication, then review the discovered tools. In Business workspaces, only admins/owners can create and publish custom MCP apps; Enterprise/Edu workspaces have additional RBAC controls. Do not assume arbitrary custom MCP connections are available on every personal plan or mobile app.

### Gemini

The standard Gemini consumer web app should not be assumed to provide a general-purpose “add any remote MCP URL” connector. Google's Gemini CLI does support MCP servers over Streamable HTTP and accepts custom HTTP headers. For Gemini CLI, add this to `~/.gemini/settings.json`:

```json
{
  "mcpServers": {
    "mcpify-site": {
      "httpUrl": "https://YOUR-HOST/mcp/PROJECT-SLUG",
      "headers": {
        "Authorization": "Bearer YOUR-PROJECT-TOKEN"
      },
      "timeout": 30000
    }
  }
}
```

Other Google developer/agent environments may support MCP through their own client configuration and authentication model. Verify the exact environment's current documentation.

## Security checklist before public production

- Use HTTPS only.
- Use a long random admin token and rotate it if exposed.
- Treat each project bearer token as a password.
- Never put admin tokens in extension source code or commit `.env`.
- Restrict who can access the admin API; ideally add user accounts, OAuth, rate limits and audit logs before multi-user public launch.
- Page snapshots may contain private information visible on the page. Review before publishing.
- The extension deliberately excludes cookies, local storage, password values and values typed into forms.
- The current service uses local JSON files. For larger scale, migrate to PostgreSQL and encrypted secret storage.
- Add request size/rate limits, backups, monitoring and token revocation before exposing it to untrusted users.

## API

### Create a project

`POST /api/projects`

Headers:
- `Authorization: Bearer ADMIN_TOKEN`
- `Content-Type: application/json`

Body:
```json
{
  "projectName": "example-site",
  "snapshot": {
    "url": "https://example.com",
    "title": "Example",
    "description": "",
    "headings": [],
    "text": "Captured page text",
    "links": [],
    "forms": [],
    "tables": [],
    "stats": {}
  }
}
```

The response includes the endpoint and one-time project bearer token.

### List projects

`GET /api/projects` with admin bearer token.

### Delete project

`DELETE /api/projects/PROJECT-SLUG` with admin bearer token. Deleting the project revokes its endpoint.

### Health

`GET /health`

## Important

This project is a functional starter implementation, not a fully managed SaaS. It has not been deployed to a cloud account for you. You must configure a cloud provider, domain/HTTPS, secrets, and persistent storage. Verify current official client support before promising direct connection in any specific product.
