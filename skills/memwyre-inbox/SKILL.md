---
name: memwyre-inbox
description: Review, approve, or discard pending memories in your Memwyre Inbox and inspect workspace tags.
---

# Manage Memwyre Inbox

Keep captured memories clean and high-signal:
1. Call `get_inbox` to inspect pending captured items awaiting approval.
2. Call `approve_memory` on verified, durable items so they are embedded for semantic recall.
3. Call `discard_memory` on noisy or obsolete captures.
4. Use `get_all_tags` to align memory taxonomy across sessions.
