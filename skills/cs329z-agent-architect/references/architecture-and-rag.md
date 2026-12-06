# Architecture, LLMs, RAG, MCP & Design Patterns (L01–L06)

## L01–L02: LLM Stack & Inference Hygiene
- **Append-Only Context:** Never mutate or prepend early system/prefix blocks mid-session; append tool outputs sequentially to preserve KV-cache hits.
- **Decoding & Effort:** Low $T$ for deterministic math/code; RLVR reasoning (`high`) + self-consistency only when verification is absent.
- **RLM / Externalized Prompts:** For >50% context-window inputs or multi-doc aggregation, store raw text in files/variables and let the agent slice/search rather than stuffing the prompt.

## L03–L04: RAG, Tools & MCP
- **Just-in-Time Evidence:** Prefer updating a retrieval index over fine-tuning volatile facts into weights; always cross-check generated citations against retrieved source IDs.
- **Context Capping & Placement:** Rerank and keep top-$k$ passages $\le 10\text{–}20$; place highest-relevance evidence at the **start or end** of context to avoid lost-in-the-middle drops.
- **Deterministic Offload:** Route $>2$-digit math, date math, and exact state lookups to Python/calculator/API tools.
- **MCP Boundary:** Expose external tools via MCP (`tools/list` + `tools/call`) with auth enforced outside agent context so raw secrets never enter the prompt.

## L05–L06: Frameworks & Control-Flow Patterns
- **Workflow Before Agent:** Encode deterministic stages in typed Python/LangGraph (`Literal`, Pydantic/dataclass) first; use `ReAct`/`CodeAct` only for open-ended branching.
- **CodeAct Over Chatty JSON Loops:** Prefer single-script execution (`bash`/Python) for multi-item loops/aggregation to cut turns and token bloat.
- **Observation Masking Before Compaction:** Drop/truncate stale tool outputs on a fixed turn cadence (batching KV-cache invalidations) before paying LLM summarization latency.
- **Minimalist Harness + Progressive Disclosure:** Start with 4 core tools (`read`, `write`, `edit`, `bash`), expose only skill names/descriptions upfront, load full `SKILL.md` on demand, and keep an immutable event log for replay.
