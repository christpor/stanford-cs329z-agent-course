# Memory Systems & Multi-Agent Orchestration (L07–L08)

## L07: Agent Memory Architecture (CoALA & MemGPT)
- **4 Memory Types:**
  - *Working:* Current context window (ephemeral, KV-cached).
  - *Episodic:* Immutable append-only raw logs of past runs/conversations.
  - *Semantic:* Consolidated facts/preferences (`ADD / UPDATE / DELETE` to resolve conflicts).
  - *Procedural:* Reusable skills/scripts (`SKILL.md`, Voyager skill library).
- **File-System First:** Default to Markdown files + `ls`/`grep` before standing up vector DBs or knowledge graphs.
- **Compaction Safety:** Pin non-negotiable constraints ("ask before delete/spend") in an uncompacted system block, never in evictable FIFO history.
- **Privacy & Relevance:** Tag memories with audience/scope boundaries and inject user memories only when task-relevant.

## L08: Multi-Agent Systems — When More Agents Help or Hurt
- **Single-Agent Gate:** Multi-agent debate/swarms rarely beat a single strong frontier model on raw accuracy. Spawn multiple agents **only** when work is cleanly divisible (independent files/worktrees), requires strict data/access isolation, or exceeds one context window.
- **Prefer Agent-as-Tool Over Group Chat:** Keep orchestration centralized with scoped inputs and structured JSON returns; avoid open-ended peer chat loops unless negotiation is essential.
- **Disjoint Ownership + Worktrees:** Give every parallel worker explicit file boundaries and its own Git worktree; never share a mutable working directory.
- **Verify Upstream Outputs:** Run deterministic checks (tests, diff inspection) before downstream agents consume upstream artifacts to stop error cascades and false commitments.
