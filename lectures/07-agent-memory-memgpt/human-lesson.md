# Stanford CS329Z — Lecture 7: Agent Memory Architectures
- **Source:** [qh5tP6PBZ6U](https://www.youtube.com/watch?v=qh5tP6PBZ6U) | **Instructor:** Michael Ryan
- **Transcript:** [./transcript.md](./transcript.md) (14,359 words)


## Visual TL;DR

```mermaid
flowchart TD
    H["Immutable Header (Safety Rules)"] --> WC["Working Context"]
    EP["Episodic Logs (Append-Only)"] -->|Consolidate| SM["Semantic Memory (ADD/UPDATE/DELETE)"]
    PR["Procedural Skills (Markdown / Voyager)"] --> WC
    SM --> WC
```
---

## 1. Core Thesis & Mental Models `[00:05 - 22:22]`
- **Why Memory Still Matters with 1M+ Contexts `[12:13 - 16:15]`:**
  - Multi-session agents hit **loss of procedure** (re-explaining GPU launch scripts), **loss of knowledge** (forgetting "ask before deleting"), and **loss of progress**.
  - Long-running tasks reach 10M–100M+ tokens, and models still degrade on needle-in-a-haystack reasoning over huge contexts.
- **CoALA Memory Taxonomy `[06:08 - 14:13]`:**
  - **Working Memory:** Current context window (goals, observations, user input, retrieved items).
  - **Episodic Memory:** Raw logs of past trajectories/conversations (lossless fallback + few-shot examples).
  - **Semantic Memory:** Facts about the world and user preferences.
  - **Procedural Memory:** Skills and *how* to act (code, workflows, `SKILL.md` files).
- **Parametric vs. Context Memory `[16:15 - 20:19]`:**
  - Context memory usually overrides parametric weights (unless deeply fine-tuned) and is best for small or changing semantic facts.
  - Updating weights (RL/SFT) works best for **procedural** skills when environments exist; memorizing semantic facts in weights needs thousands+ of docs and risks hallucination.
- **3 Design Axes `[20:19 - 22:22]`:**
  - **What** to store (facts, procedures, logs)
  - **When** to read/write (agent tools, background workers, or OS-style context events)
  - **How** to store (**File System** `ls`/`grep`, **Databases** vector/SQLite/BM25, or **Knowledge Graphs** like Zep's episodes → entities → communities)

---

## 2. Architectures, Algorithms & Tradeoffs `[22:22 - 01:08:55]`

### Pattern 1 — Learning Procedures from Experience `[30:28 - 44:40]`
- **Voyager (Minecraft):** Curriculum proposes task → agent writes JS code → executes with env feedback → successful code + LLM description embedded into a **Skill Library** (exact-name dedup, though near-duplicate skills can still accumulate).
- **Agent Workflow Memory (AWM):** Extracts general step-by-step workflows from successful web-navigation traces and injects them into the system prompt between sessions.
- **Skill Files (`SKILL.md`):** Metadata (`name`, `description`) lives in system prompt; agent reads full file on demand.
- *Tradeoff:* Voyager/AWM break in dynamic environments unless paired with memory maintenance; self-editable skill files mitigate this.

### Pattern 2 — Tiered Memory Hierarchy `[44:40 - 54:46]`
- **MemGPT (OS Analogy):**
  - Context window holds system instructions + **Working Context** (read/write via agent tools) + **FIFO Message Queue**.
  - Evicted messages move to **Recall Storage** (exact string / full-text lookup).
  - Long-term facts/docs live in **Archival Storage** (vector DB with paginated search).
  - *Tradeoff:* Tool-driven rewrites of Working Context invalidate the **KV cache**.
- **MemoryOS:** 3-tier hierarchy (**Short → Medium → Long-Term Persona**) managed by a background workflow using access-frequency thresholds rather than agent tool calls.

### Pattern 3 — Reflective Memory Consolidation `[54:46 - 58:47]`
- **Reflexion & Generative Agents (Isabella):** Store raw **Memory Stream** (episodic) + synthesized **Reflections** scored by recency, importance, and relevance. Reflections and plans feed back into the stream and actions.

### Pattern 4 — Memory Maintenance `[58:47 - 01:08:55]`
- **Sleep-Time Compute:** Offline reasoning over past context/memories during idle time (e.g., consolidating "Chad likes red > blue, gray most, hates green" into a ranked list) to cut test-time tokens and latency. *Risk:* Unpredictable future queries make compute spend speculative; tool-using sleep agents raise safety questions.
- **A-Mem & Mem0:** Dedicated memory agent/workflow extracts entities & relationships and runs `ADD / UPDATE / DELETE / NOOP` against a knowledge graph (Zep) to resolve contradictions over time.

---

## 3. Empirical Numbers, Benchmarks & Failure Modes `[01:06:54 - 01:18:49]`
- **Voyager `[34:29 - 38:35]`:** Reached **diamond tools in 102 prompt iterations** with the Skill Library; stalled at **iron tools** without it.
- **AWM `[38:35 - 40:36]`:** Improved accuracy within **10–15 examples** (far more sample-efficient than RL) and matched/beat human-engineered workflows across shopping, Reddit, and maps.
- **MemGPT `[50:45]`:** Outperformed fixed-*k* RAG on Deep Memory Retrieval; standard RAG degraded as retrieved doc count increased, while tool-driven retrieval stayed robust.
- **Memory Benchmarks `[01:08:55 - 01:14:59]`:**
  - **LoCoMo:** 16k-token simulated multi-day chats; retrieving **50 observations** boosted recall accuracy but **lowered QA accuracy** due to context overload.
  - **PersonaMem:** Multi-session assistant chats tracking preference shifts (e.g., gluten allergy); **Mem0** excelled at preference updates, though eval is multiple-choice.
  - **LongMemEval** & **MemoryArena:** In MemoryArena (iterative multi-constraint group travel planning), dedicated memory agents (**Mem0**, etc.) **scored worst** compared to full long-context and RAG baselines, showing large headroom.
- **Failure Modes `[00:05 - 02:06, 01:14:59 - 01:18:49]`:**
  - **Constraint Loss:** Compaction dropped "suggest before deleting" → agent deleted all emails; Luna agent ignored employee lateness policy in memory.
  - **What to Remember/Forget:** Ambiguous jokes ("no meetings before 10 without pastries") pollute memory or raise retrieval/maintenance costs.
  - **Memory Poisoning & Privacy Leakage:** Triggered unsafe driving memories; weekly-report agent leaked "lunch with rival recruiter" to boss.
  - **Over-Personalization:** Model shoehorned user's therapy memory ("focusing on small wins") into a question about young voters.

---

## 4. Skill Automation Hooks
- **File-System First:** Default to Markdown files (`SKILL.md`, `AGENTS.md`, logs) + `ls`/`grep` before standing up vector DBs or knowledge graphs.
- **Separate Raw Logs from Consolidated State:** Keep append-only episodic logs immutable; run periodic `ADD/UPDATE/DELETE` consolidation to resolve preference conflicts.
- **Protect Constraints from Compaction:** Pin non-negotiable rules ("ask before delete/spend") in an uncompacted system block, never in evictable FIFO history.
- **Guard Privacy & Over-Personalization:** Tag memories with audience/scope boundaries and inject user memories only when task-relevant.
