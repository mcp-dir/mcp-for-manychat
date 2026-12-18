# Instalação rápida

MCP for ManyChat é um servidor MCP remoto hospedado em `https://api.mcp.ai/p_manychat`. Você não baixa nem roda nada localmente — só aponta seu cliente pra essa URL.

A auth acontece em runtime: clientes com **OAuth 2.1** (Claude Desktop, Cursor, VS Code recentes) abrem o browser na 1ª chamada (magic-link). Clientes sem OAuth recebem a tool `authenticate` — abra `https://app.mcp.ai/agent-auth`, faça login, copie o JWT e cole no chat.

---

## Claude (Web e Desktop)

[➕ Abrir no Claude e conectar](https://claude.ai/new?modal=add-custom-connector#settings/customize-connectors)

Manual: [claude.ai/customize/connectors](https://claude.ai/customize/connectors?surface=cowork) → **+** → **Adicionar conector personalizado** → `MCP for ManyChat` / `https://api.mcp.ai/p_manychat`.

Config file (legado): `~/Library/Application Support/Claude/claude_desktop_config.json` (macOS) ou `%APPDATA%\Claude\claude_desktop_config.json` (Windows):

```json
{ "mcpServers": { "manychat": { "type": "http", "url": "https://api.mcp.ai/p_manychat" } } }
```

## Cursor

[➕ Instalar no Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=manychat&config=eyJ1cmwiOiJodHRwczovL2FwaS5tY3AuYWkvcF9tYW55Y2hhdCJ9)

`.cursor/mcp.json`:
```json
{ "mcpServers": { "manychat": { "url": "https://api.mcp.ai/p_manychat" } } }
```

## VS Code (Copilot Chat)

[➕ Instalar no VS Code](vscode:mcp/install?name=manychat&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fapi.mcp.ai%2Fp_manychat%22%7D)

`.vscode/mcp.json`:
```json
{ "servers": { "manychat": { "type": "http", "url": "https://api.mcp.ai/p_manychat" } } }
```

## Outros clientes MCP

Qualquer cliente com **MCP over HTTP**. URL fixa:

```
https://api.mcp.ai/p_manychat
```

Dúvidas? [manychat@mcp.ai](mailto:manychat@mcp.ai)
