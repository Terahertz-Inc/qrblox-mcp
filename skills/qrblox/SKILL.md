---
name: qrblox
description: Create or look up Qrblox QR codes, audio codes, menus, or Voice Agent Phone Book entries for merchants.
---

# Qrblox merchant codes

Every tool named below comes from Qrblox's MCP server at `https://api.qrblox.com/mcp/v1`.

Merchant tools need sign-in: OAuth through the client, or `QRBLOX_API_KEY` (Bearer `sk-qrblox-…` from https://app.qrblox.com/settings). Listing tools and the public `qrblox_voice_agent_lookup` work without a key.

## Steps

1. **Health** — once signed in, call `qrblox_ping` to confirm the server is up.
2. **Public directory** — use `qrblox_voice_agent_lookup` for public phone book entries before asking for a key.
3. **Merchant work** — with a key, create/update/list QR codes, audio codes, or menus only after the user names the merchant and what to change.
4. **Confirm** — after a write, read the returned id/URL back to the user.

## Rules

- Never invent a merchant API key. Ask the user to sign in with OAuth or set `QRBLOX_API_KEY` in Hermes.
- Prefer read tools before writes. Confirm destructive deletes.
- Own-domain docs: https://docs.qrblox.com/mcp

## Done when

- Read answers cite a tool result.
- Writes were confirmed and the new id/URL was shown.

