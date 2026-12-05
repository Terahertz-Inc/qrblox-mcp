# Qrblox MCP

[![npm](https://img.shields.io/npm/v/qrblox-mcp.svg)](https://www.npmjs.com/package/qrblox-mcp)
[![MCP Registry](https://img.shields.io/badge/MCP%20Registry-listed-green)](https://registry.modelcontextprotocol.io/v0.1/servers?search=com.qrblox%2Fmcp)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)


**The Model Context Protocol server for [Qrblox](https://qrblox.com).**
Let any MCP-aware AI agent create and manage QR codes, audio codes,
menus and loyalty challenges, read scan analytics, and use the Qrblox
Voice Agent Phone Book.

- 📚 **Docs:** [docs.qrblox.com/mcp](https://docs.qrblox.com/mcp) · [qrblox.com/ai-assistants](https://qrblox.com/ai-assistants)
- 🌐 **Endpoint:** `https://api.qrblox.com/mcp/v1` (Streamable HTTP, JSON-RPC 2.0)
- 🔐 **Auth:** OAuth 2.1 (sign in with your Qrblox account) or an API key from [app.qrblox.com/settings](https://app.qrblox.com/settings)
- 💻 **Local stdio:** `npx -y qrblox-mcp`
- 🗂️ **Registry name:** `com.qrblox/mcp` (see [`server.json`](server.json))
- 🟢 **No-key sandbox:** `POST https://app.qrblox.com/api/generate-qr-code`

> This is a public listing repo (README, `server.json`, LICENSE). The MCP
> server itself is hosted at the endpoint above; the canonical docs live at
> [docs.qrblox.com/mcp](https://docs.qrblox.com/mcp).

---

## What is it?

`qrblox-mcp` is a hosted MCP server. Point Claude, Cursor, Codex or any
MCP client at `https://api.qrblox.com/mcp/v1`, sign in with OAuth or paste
an `sk-qrblox-` key, and the assistant can create QR codes, audio codes,
menus and loyalty challenges and read scan analytics on your merchant
workspace.

Every code created through the MCP lives on your Qrblox account next to
codes made in the iOS, Android, Canva and web apps.

---

## Authentication

Listing tools (`tools/list`) is open. Merchant tools need one of:

- **OAuth 2.1** (authorization code + PKCE, dynamic client registration).
  Clients that support MCP OAuth discover it from the server's
  `WWW-Authenticate` header and
  [`/.well-known/oauth-protected-resource`](https://api.qrblox.com/.well-known/oauth-protected-resource).
  Authorization server: `https://api.qrblox.com`. Scopes: `merchant:read`,
  `qr:write`, `menu:write`, `audio:write`, `challenge:write`.
- **API key.** Sign in at [app.qrblox.com/settings](https://app.qrblox.com/settings)
  and create a key. Keys look like `sk-qrblox-<64 hex chars>`, are shown
  once and can be revoked anytime. Send it as `Authorization: Bearer sk-qrblox-…`.

The public Voice Agent Phone Book lookup (`qrblox_voice_agent_lookup`)
works without signing in.

---

## Quick start

### 1. Try it free (no signup, no OAuth)

```bash
curl -X POST https://app.qrblox.com/api/generate-qr-code \
  -H 'content-type: application/json' \
  -d '{"url":"https://example.com"}'
```

Returns:

```jsonc
{
  "ok": true,
  "code": {
    "codeId": "…",
    "destinationUrl": "https://example.com",
    "qrImage":    "data:image/png;base64,…",            // inline PNG
    "qrImageUrl": "https://storage.googleapis.com/…",    // hosted PNG
    "claimToken": "…",
    "expiresAt":  "…"
  },
  "upgrade": { "signup": "https://app.qrblox.com", "apiKeys": "https://app.qrblox.com/settings" }
}
```

Sandbox limits: **3 codes / IP / day**, codes expire in **7 days**.

### 2. Connect a client

**Cursor** (`~/.cursor/mcp.json` or `.cursor/mcp.json`). With OAuth, leave
out `headers` and use the client's Connect button:

```json
{
  "mcpServers": {
    "qrblox": {
      "url": "https://api.qrblox.com/mcp/v1",
      "headers": { "Authorization": "Bearer sk-qrblox-..." }
    }
  }
}
```

**Claude Code:**

```bash
claude mcp add --transport http qrblox https://api.qrblox.com/mcp/v1
# or with an API key:
claude mcp add --transport http qrblox https://api.qrblox.com/mcp/v1 \
  --header "Authorization: Bearer sk-qrblox-..."
```

**Claude (custom connector):** add a remote MCP server with the URL
`https://api.qrblox.com/mcp/v1` and sign in when asked.

**Local stdio** (Claude Desktop and other stdio clients):

```json
{
  "mcpServers": {
    "qrblox": {
      "command": "npx",
      "args": ["-y", "qrblox-mcp"],
      "env": { "QRBLOX_API_KEY": "sk-qrblox-..." }
    }
  }
}
```

Then ask: *"Make a QR code for https://my-spring-menu.com."*

### 3. Or curl

```bash
# tools/list: no auth required
curl -X POST https://api.qrblox.com/mcp/v1 \
  -H 'content-type: application/json' \
  -H 'accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'

# tools/call: create a code on your account
curl -X POST https://api.qrblox.com/mcp/v1 \
  -H 'authorization: Bearer sk-qrblox-...' \
  -H 'content-type: application/json' \
  -H 'accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call",
       "params":{"name":"qrblox_qr_create",
                 "arguments":{"title":"Spring menu",
                              "destinationUrl":"https://qrblox.com/menu/spring"}}}'
```

---

## Tools

As of server version 0.1.0 (`tools/list` on the live server is the source of truth).
Merchant tools only reach the workspace that owns the key or sign-in.
Audio codes and challenges are created as drafts; publishing, billing and
destructive changes stay with the merchant.

| Tool | Description |
|---|---|
| `qrblox_ping` | Confirm the server is reachable for the signed-in merchant. |
| `qrblox_voice_agent_lookup` | Look up a business's AI voice agent phone number in the Voice Agent Phone Book by website domain. Public lookups need no sign-in. Read-only. |
| `qrblox_voice_agent_register` | Register a business's voice agent phone number and domain in the Phone Book (free). |
| `qrblox_merchant_get_profile` | The merchant workspace attached to the key or sign-in. |
| `qrblox_qr_list` | List the merchant's QR codes, newest first. |
| `qrblox_qr_create` | Create a QR code: hosted PNG, plus a re-pointable dynamic link for dynamic codes. Optional frames and scan sounds. |
| `qrblox_qr_update` | Re-point a code's destination, change its scan sound, or rename it. |
| `qrblox_qr_get_analytics` | Per-code scan report: totals, daily counts and each scan's date and city/state. |
| `qrblox_audio_create` | Draft an audio code (near-ultrasonic payload). |
| `qrblox_menu_create` / `qrblox_menu_list` / `qrblox_menu_add_item` | Build, list and extend merchant menus. |
| `qrblox_challenge_create` | Draft a scan streak, scan-count game, visit-window or loyalty challenge. |
| `qrblox_analytics_scan_summary` | Total scans and scans per day across all of the merchant's codes. |

Plus two REST endpoints for non-MCP callers:

| Endpoint | Auth | Notes |
|---|---|---|
| `POST https://app.qrblox.com/api/generate-qr-code` | none | 3 / IP / day, sandbox, 7-day expiry. |
| `POST https://app.qrblox.com/api/bulk-qr-codes` | `Bearer sk-qrblox-...` | Up to 50 permanent codes per call, written to your merchant workspace. |

---

## Discovery

| URL | What it returns |
|---|---|
| `GET https://api.qrblox.com/mcp/v1` | Server info (no auth). |
| `POST https://api.qrblox.com/mcp/v1` `tools/list` | JSON-RPC tool discovery (no auth). |
| `GET https://api.qrblox.com/.well-known/oauth-protected-resource` | OAuth protected-resource metadata (RFC 9728). |
| `GET https://api.qrblox.com/.well-known/oauth-authorization-server` | OAuth authorization-server metadata (RFC 8414). |
| `GET https://app.qrblox.com/api/generate-qr-code` | Sandbox manifest: endpoint shape, limits, upgrade path. |

Full reference and connect snippets at
[**docs.qrblox.com/mcp**](https://docs.qrblox.com/mcp).

---

## Errors

| HTTP / JSON-RPC | Meaning |
|---|---|
| `400 / -32600` | Invalid JSON-RPC 2.0 request. |
| `401 / -32001` | Missing or invalid key. `data.code` = `NO_AUTH` / `INVALID_API_KEY` / `INVALID_TOKEN`. |
| `403 / -32001` | Key revoked (`data.code` = `REVOKED`). |
| `200 / -32601` | Unsupported method. |
| `200 / -32602` | Unknown tool. |
| `200 / -32000` | Tool handler threw — read `error.message`. |

---

## Security model

- **Merchant-scoped** — every API key or OAuth grant is tied to one
  merchant workspace and one owner uid; tools can't reach another
  merchant's data.
- **Hashed keys** — plaintext shown once; Firestore stores only a
  SHA-256 hash and a short prefix.
- **Audited** — every tool call writes an audit entry with the caller,
  tool name, and status. Arguments and results are not persisted.
- **Merchant in control** — audio codes and challenges start as drafts;
  publishing, billing and destructive changes stay with the merchant.

---

## Related

- 🌐 [qrblox.com](https://qrblox.com) — marketing site
- 🖥️ [app.qrblox.com](https://app.qrblox.com) — web dashboard
- 📱 [iOS](https://apps.apple.com/us/app/qrblox-ai-chat-with-qr-code/id6737632062) · [Android](https://play.google.com/store/apps/details?id=com.qrblox.app) · [Canva](https://www.canva.com/apps/)
- 📚 [Full Qrblox docs](https://docs.qrblox.com)
- ✉️ Support: support@qrblox.com · [Privacy](https://qrblox.com/privacy)
- 🐙 [Terahertz-Inc/qrblox-com](https://github.com/Terahertz-Inc/qrblox-com) — Qrblox overview repo

---

## License

© Qrblox / Terahertz Inc.
