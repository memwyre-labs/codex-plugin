---
name: memwyre-save
description: Save finalized architectural decisions, codebase conventions, recurring bug fixes, and user preferences to Memwyre persistent memory.
---

# Save to Memwyre Vault

Persist durable project knowledge using the Memwyre `save_memory` MCP tool (or `update_memory` to refine an existing note).

## Guidelines
- Save decisions, invariants, root causes, and team conventions—not transient scratch output.
- Include concise tags covering the workspace and topic (for example: `["backend", "auth"]`).
- Never store API keys, OAuth secrets, passwords, private keys, or PII.
