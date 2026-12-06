# Stanford CS329Z — Lecture 4: Tool Use and MCP
- **Source:** [s0S38lz6O7M](https://www.youtube.com/watch?v=s0S38lz6O7M) | **Instructor:** Diyi Yang
- **Transcript:** [./transcript.md](./transcript.md) (11,868 words)


## Visual TL;DR

```mermaid
flowchart LR
    U["Host / Agent"] <-->|JSON-RPC| M["MCP Server"]
    M --> L["tools/list + Schema"]
    M --> E["tools/call (Auth Outside Context)"]
    E --> S["Deterministic API / Python"]
```
---

## 1. Core Thesis & Mental Models `[00:05 - 30:31]`
- **RAG Wrap-Up & Context Reality `[00:05 - 16:18]`:** RAG still fails on permission leaks, conflicting knowledge, prompt injection, **lost in the middle** (U-shaped position bias), and **hallucinated citations**.
- **Why LLMs Need Tools `[16:18 - 24:25]`:** Standalone LLMs fail at exact multi-step computation (multiplication, DP, logic), post-cutoff/private/live state, and non-language interfaces (APIs, DBs, browsers, physical actions).
- **Tool Definition `[24:25 - 30:31]`:** A tool is an **external program** exposed via a **textual function interface** (name, signature, typed parameters). Anything external—calculators, code sandboxes, web search, other ML models (translation, image gen)—can be a tool.
- **Paradigm Shift `[01:03:03 - 01:05:05]`:** Early research **trained models to fit tools** (retraining needed for every new API). Modern industry **standardizes tool descriptions** so any model can discover and invoke tools at runtime.

---

## 2. Architectures, Algorithms & Tradeoffs `[30:31 - 01:15:12]`
- **Learning-Based Tool Use (4 Classic Systems) `[30:31 - 01:03:03]`:**
  1. **Toolformer (5 tools) `[30:31 - 44:46]`:** Fine-tunes GPT-J self-supervised: pick candidate position $i$ → sample & **execute** API calls → filter using distance-weighted cross-entropy loss ($L_i^+$ with call+output vs. $\min(L_i^{\text{no call}}, L_i^{\text{no output}})$). *Limit:* Fragile to server downtime/format errors; tiny fixed toolset.
  2. **ToolkenGPT `[44:46 - 50:53]`:** Represents each tool as a learnable **token embedding ("toolken")**. When emitted, generation pauses, fills arguments via in-context learning, executes, and resumes. *Limit:* Multi-hop tool chains fail badly due to combinatorial search space.
  3. **ToolLLM / ToolBench (16,000+ APIs) `[50:53 - 56:59]`:** Crawls real APIs → uses ChatGPT to synthesize user queries + multi-step solution trees → SFT-distills traces into **ToolLlama**.
  4. **Gorilla (1,600 APIs) `[56:59 - 01:03:03]`:** Uses **retrieval-aware training** (mixing both correct and *incorrect* retrieved docs in prompts so the model learns to reject bad docs) and evaluates via **Abstract Syntax Tree (AST)** subtree matching to separate API hallucinations from argument errors.
- **3 Generations of Standard Tool Interfaces `[01:03:03 - 01:15:12]`:**
  1. **REST APIs:** Human-facing HTTP (`GET/POST/PUT/DELETE`); model must memorize exact URL params and response shapes.
  2. **Function Calling (JSON Schema):** Model-facing schemas (introduced by OpenAI in 2023); model outputs structured tool name + typed args, but schemas must be rewritten per app/integration.
  3. **MCP (Model Context Protocol):** Ecosystem-facing universal protocol between **Hosts** (Claude Desktop, IDEs), **Clients** (1:1 stateful connection per server), and **Servers** (local files, DBs, Slack, Git via e.g. `FastMCP`).
     - **Runtime Flow:** `tools/list` returns `{name, description, JSON input schema}` → model selects & fills args → `tools/call` executes.
     - **Auth & Isolation `[01:13:10 - 01:15:12]`:** MCP server acts as an inbound/outbound auth gate; the agent never sees underlying API/LMS tokens, and the backend never sees the agent's token.

---

## 3. Empirical Numbers, Benchmarks & Failure Modes `[04:08 - 01:19:10]`
- **Lost in the Middle & Citations `[04:08 - 16:18]`:**
  - GPT-3.5-Turbo closed-book QA: **56%** → **88%** with relevant doc at start/end, but degrades back to **~no-search baseline** when placed in the middle.
  - Reader accuracy saturates around **10–20 documents** (**~50–60%**), even as retriever recall reaches **~90% at 50 docs**.
  - Search engines (Bing, Perplexity, YouChat) score **~4.5/5** perceived utility, yet citation precision is only **~75%** (1 in 4 citations wrong/hallucinated).
  - NeurIPS proceedings audit found **100+ hallucinated citations** (ICLR adopted desk-rejection for hallucinated references).
  - Needle-in-a-Haystack: Claude 2.1 (200K) and GPT-4 (128K, degrading around **73K** with **10–15%** errors in middle boxes) fail disproportionately in the middle.
- **Arithmetic & Tool Benchmarks `[18:19 - 50:53, 01:15:12 - 01:19:10]`:**
  - GPT-4 3-digit multiplication (`999 × 867`) achieves only **59% accuracy**; `o1` also degrades into red failures starting around **4+ digits** and multi-step DP/puzzles.
  - **ToolkenGPT:** Single-hop accuracy **0.5–0.7** collapses to **0.03–0.09** on multi-hop tool sequences.
  - **Benchmarks:** **BFCL** (Berkeley Function-Calling Leaderboard: AST matching, execution, state-based multi-turn, relevance/abstention detection), **ToolBench**, and **Tau-bench** (retail/airline user-agent-tool simulation, expanded to Tau²/knowledge/voice).
  - **Pass@k vs. Pass^k `[01:17:13 - 01:19:10]`:** `pass@k` (≥1 success in $k$ tries) overstates production readiness; user-facing multi-turn agents require **`pass^k`** (all $k$ of $k$ runs succeed).

---

## 4. Skill Automation Hooks
- **Offload Exact Work to Deterministic Tools:** Never let an LLM do >2-digit arithmetic, date math, or exact state lookups in text—route to calculator/Python/API tools.
- **Cap Retrieved Context & Rerank:** Keep top-$k$ passages $\le 10\text{–}20$ and place highest-relevance evidence at the **start or end** of context to avoid lost-in-the-middle degradation.
- **Expose Tools via MCP + Auth Boundary:** Wrap external APIs in an MCP server (`tools/list` + `tools/call`) with inbound/outbound permission checks so raw credentials never enter agent context.
- **Evaluate with AST + Abstention + `pass^k`:** Test tool callers on (a) AST/schema validity, (b) abstaining when no tool fits (BFCL relevance check), and (c) `pass^k` consistency rather than single-run `pass@k`.
- **Verify Citations Before Output:** Treat LLM-generated citations as unverified claims; cross-check URLs/quotes against retrieved source IDs programmatically.
