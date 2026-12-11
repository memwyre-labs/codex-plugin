# Memwyre Plugin for OpenAI Codex

Persistent cross-session memory, semantic search, Inbox moderation, and durable knowledge capture for **OpenAI Codex**.

## Included Components
- **`.codex-plugin/plugin.json`**: Official Codex plugin manifest with `interface` metadata, categories, default prompts, and Memwyre icons.
- **`.mcp.json`**: Connects to Memwyre's Streamable HTTP MCP server (`https://api.memwyre.tech/mcp`) supporting OAuth 2.1 (PKCE S256 / CIMD) and persistent API keys.
- **`skills/`**: `memwyre-search`, `memwyre-save`, `memwyre-inbox`, `memwyre-status`.
- **`.agents/plugins/marketplace.json`**: Marketplace descriptor for local / team Codex distribution.

> Note: Per OpenAI Codex Public Plugin Directory guidelines, this package intentionally omits shell hook scripts so it can be distributed cleanly via the official Codex directory.

## Installation
1. Open Codex Plugins (`@memwyre` or add this repository's `.agents/plugins/marketplace.json` to your workspace `.agents/plugins/`).
2. Run any prompt referencing Memwyre; Codex negotiates OAuth 2.1 directly against `https://api.memwyre.tech/mcp`.
