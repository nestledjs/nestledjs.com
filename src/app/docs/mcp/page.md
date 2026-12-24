---
title: MCP Server
nextjs:
  metadata:
    title: MCP Server
    description: Connect AI assistants to your Nestled app over the Model Context Protocol — server URL, personal and organization API tokens, Claude/Cursor configuration, OAuth with consent, adding your own tools, and running behind Cloudflare.
---

Nestled ships a built-in [Model Context Protocol](https://modelcontextprotocol.io) (MCP) server, so AI assistants like Claude and Cursor can call your app's tools directly. It runs inside the API service — there is nothing extra to deploy.

The endpoint and its OAuth authorization server come from the [`@nestledjs/mcp`](https://www.npmjs.com/package/@nestledjs/mcp) package, built on the v2 MCP SDK. Your app keeps only what is its own, in `libs/api/custom/src/lib/plugins/mcp/`: its tools, and a host adapter that connects the package to your users, sessions, organizations, and API tokens.

---

## Server URL

The MCP server is mounted at `/api/mcp` on your API origin:

```text
{API_URL}/api/mcp
```

- **Local:** `http://localhost:3000/api/mcp`
- **Production:** `https://api.yourdomain.com/api/mcp`

`{API_URL}` is your `API_URL` environment variable (origin only — see [Deployment](/docs/deployment#required-environment-variables)). Every URL the server emits (discovery documents, the `401` challenge, the resource a token is bound to) is built from this configured origin, never from the request's `Host` header.

The endpoint is stateless Streamable HTTP: each request gets its own server and there are no sessions, so any API instance can answer any request. It serves both the 2025-era protocol (`initialize`, plain JSON-RPC) and the 2026-07-28 protocol on the same URL.

---

## Authentication with an API token

MCP requests can authenticate with an API token sent as a bearer token:

```text
Authorization: Bearer <your-token>
```

There are two kinds:

- **Personal tokens** — created by any signed-in user on **Settings → API Tokens**, scoped to that user.
- **Organization MCP tokens** — created on **Settings → AI & MCP**, scoped to the active organization. That page is limited to members whose role can update the organization (Owners and Admins by default).

**To generate one:**

1. Open **Settings → API Tokens** (personal) or **Settings → AI & MCP** (organization).
2. Create a token and give it a name. You confirm the action with your current password (or, for an account that signs in only through a provider, a code emailed to you).
3. Copy it immediately — the token is shown **only once** and cannot be retrieved later. If you lose it, revoke it and generate a new one.

Tokens can be revoked at any time from the same page; each token shows when it was created, last used, and when it expires. A token that the API would refuse is labeled with the reason (expired, credentials reset, owner disabled, or left the organization).

{% callout title="Where the setup snippet comes from" %}
The token pages render a ready-to-paste MCP config with your server URL already filled in the moment you create a token — the JSON below is exactly what they produce.
{% /callout %}

---

## Connecting Claude

Add the server to your Claude MCP configuration:

```json
{
  "mcpServers": {
    "nestled": {
      "type": "http",
      "url": "https://api.yourdomain.com/api/mcp",
      "headers": {
        "Authorization": "Bearer <your-token>"
      }
    }
  }
}
```

Replace the `url` with your own `API_URL` origin plus `/api/mcp`, and paste your token into the `Authorization` header. Cursor and other HTTP-based MCP clients use the same URL and bearer-token pattern. Keep a file containing a token out of version control.

---

## OAuth-capable clients

MCP clients that support OAuth (for example a custom connector added in claude.ai) can connect through the built-in OAuth authorization server instead of a static token. The client discovers it from the endpoint's `401` challenge and the well-known metadata documents, registers itself (Dynamic Client Registration, or a Client ID Metadata Document), and sends the user to sign in.

Nothing is issued until the user approves: the API stores the request and sends the browser to the web app's consent page (`/mcp-connect`), which shows which client is asking, where the code will be sent, and which account and organization it will act on. If a user belongs to more than one organization, they choose one there. On **Approve**, the client receives a token bound to your MCP endpoint; it appears in the user's API tokens as `MCP: <client name> (<date>)` and can be revoked there.

The flow requires S256 PKCE, binds each token to the `/api/mcp` resource, and rate limits every OAuth route per API instance.

### Configuration

| Variable                    | Default  | Effect                                                                           |
| --------------------------- | -------- | -------------------------------------------------------------------------------- |
| `MCP_TOKEN_TTL_DAYS`        | `90`     | Days a token issued to an OAuth client lives. Existing tokens keep their expiry. |
| `MCP_RATE_LIMIT_PER_MINUTE` | no limit | Requests per user per minute, counted by each API instance; over it, `429`.      |

When the API cannot reach a dependency it needs (for example a lost database connection), the endpoint answers `503` with `Retry-After`, so clients wait and try again instead of reporting a broken server.

---

## Built-in tools

The template registers a small set of tools for the signed-in user:

- `get_profile` — the caller's profile and memberships
- `get_organization` and `list_organizations` — the caller's organizations

Platform superadmins can also mint an **admin data token** (on **Settings → API Tokens**) that unlocks data tools over the database (`data_models`, `data_list`, `data_get`, `data_count`, and, with write access, create/update/delete tools). These tokens expire in at most 90 days, work only at `/api/mcp`, are never issued through OAuth, and every write is recorded in the audit log. Hidden and credential fields are excluded or redacted.

### Adding your own tools

Add a registrar to `templateMcpTools` in `libs/api/custom/src/lib/plugins/mcp/mcp.module.ts`, and register each tool with `registerStrictTool` from `@nestledjs/mcp` (as the files in `tools/` do), so an argument the tool does not declare is refused by name instead of being silently dropped. The package's README (`node_modules/@nestledjs/mcp/README.md`) documents every option.

---

## Managing AI & MCP access

Organization MCP tokens are managed on the **Settings → AI & MCP** page, which is limited to members whose role can update the organization (Owners and Admins by default). Generating a personal token (above) is available to any signed-in user.

---

## Behind Cloudflare

If your API hostname is proxied by Cloudflare with bot protection on (Bot Fight Mode, Super Bot Fight Mode, or a WAF challenge rule), MCP clients cannot connect: they are servers, not browsers, so they get a challenge page instead of JSON and report a vague "couldn't connect" or "invalid metadata" error. The API's logs show nothing, because the requests never reach it.

Fix it on the API hostname only, either by setting its DNS record to **DNS only** (grey cloud), or by adding a WAF custom rule with the action **Skip** for bot protection on paths that start with `/api/mcp`, `/.well-known/oauth-`, or `/.well-known/openid-configuration`. To check, run this from a server; it should return `200` with JSON, not an HTML challenge:

```shell
curl -i https://<api-host>/.well-known/oauth-protected-resource/api/mcp
```
