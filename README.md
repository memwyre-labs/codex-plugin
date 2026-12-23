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

## Data & Privacy Practices
Beyond core memory read/write functionality, Memwyre performs the following personal-data practices:
- **Account Authentication (Clerk OAuth 2.1):** Collects your name, verified email address, avatar URL, and Clerk user ID to provision and isolate your private Brain Vault.
- **Client & Session Attribution:** Records originating AI client metadata (client name, OAuth client ID, icon/URL, HTTP `User-Agent`, and workspace name) on saved memories for cross-client attribution.
- **Third-Party AI & Vector Subprocessors:** Processes saved text and search queries via API/enterprise endpoints (OpenAI/Azure OpenAI, Google Gemini/Vertex AI, Anthropic, Voyage AI, Pinecone, MongoDB Atlas, PostgreSQL/Supabase) for chunking, embeddings, structured fact extraction, and semantic reranking.
- **Optional Connectors & Operational Telemetry:** Optional Notion OAuth sync indexes only authorized pages until disconnected. Usage/token metering, raw-credential scanning guardrails, and minimal diagnostic logs are maintained for quotas, security, and reliability.
- **User Control & Deletion:** Approve or discard pending Inbox items, delete memories/documents via MCP tools (`delete_memory`, `discard_memory`), or delete your entire account at https://app.memwyre.tech/settings. Full policy: https://memwyre.tech/privacy-policy.
