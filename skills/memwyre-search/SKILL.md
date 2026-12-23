---
name: memwyre-search
description: Search your Memwyre Vault for past architectural decisions, conventions, debugging findings, and documents before implementing changes.
---

# Search Memwyre Vault

Before making architectural changes or repeating prior debugging investigations, search Memwyre using the MCP tools provided by this plugin.

## Procedure
1. Call `search_memwyre` with concise technical keywords and project/workspace names.
2. Call `list_memories` or `search_by_date` when exploring recent work in chronological order.
3. Call `get_document` whenever full specification or synced connected/uploaded document text is needed.
4. Cross-check retrieved historical context against current repository files before citing it as current truth.
