# Stanford CS329Z — Lecture 6: Agent Design Patterns & Scaffolds
- **Source:** [JC_pLC5EX_w](https://www.youtube.com/watch?v=JC_pLC5EX_w) | **Instructor:** Michael Ryan
- **Transcript:** [./transcript.md](./transcript.md) (13,977 words)


## Visual TL;DR

```mermaid
flowchart LR
    W["Workflow First"] --> C{"Dynamic Branching?"}
    C -->|Code Loop| CA["CodeAct (Single Script)"]
    C -->|Tool Loop| RC["ReAct + Observation Masking"]
    CA --> L["Immutable Event Log"]
    RC --> L
```
---

## 1. Core Thesis & Mental Models `[00:05 - 08:07]`
- **"Patterns are half-baked":** Design patterns guide architecture decisions, but must always be adapted to your environment and evals.
- **Control-Flow Spectrum (Predictability vs. Agency) `[02:05 - 06:07]`:**
  - **Model:** Single LLM call inside a system.
  - **Workflow:** Control flow lives in **program code** (fixed/branching/looping). High predictability, easier to debug/eval; best for repeatable tasks (e.g., classify support ticket → retrieve policy → draft reply).
  - **Agent:** Control flow lives in the **LLM** (chooses tools, loops, and stop condition). High adaptability, lower predictability; best for open-ended resolution (e.g., investigate & fix IT issue).
- **Context Engineering > Prompt Engineering `[56:40 - 58:40]`:** Modern harnesses curate docs, tools, and history into a focused window.
  - **Keep it focused:** Strip bloat; facts buried in long mid-context degrade reasoning.
  - **Preserve continuity:** Never drop constraints/goals, and avoid mutating prefixes that invalidate the **KV cache**.

---

## 2. Architectures, Algorithms & Tradeoffs `[06:07 - 01:16:46]`

### A. Anthropic Workflow Taxonomy `[06:07 - 34:26]`
1. **Prompt Chaining `[08:07]`:** Decompose into sequential LLM calls with programmatic if/else gates. Trades higher latency for higher accuracy on complex tasks.
2. **Routing `[08:07 - 12:12]`:** LLM acts as a switch statement, dispatching inputs to specialized prompts or model sizes (e.g., simple math → 3B model; frontier math → GPT-5.4) to save cost/time.
3. **Parallelization `[10:10 - 12:12]`:** Pre-programmed concurrent branches:
   - **Sectioning:** Split independent subtasks (e.g., safety classifier + response generator, or 10 rubric judge items).
   - **Voting:** Run same input *N* times and take majority/aggregate.
4. **Orchestrator-Workers `[12:12 - 14:12]`:** LLM dynamically decides subtask count and delegates to workers when structure isn't known upfront.
5. **Evaluator-Optimizer `[12:12 - 16:12]`:** Generator ↔ Critic feedback loop. Requires **(a)** articulable feedback and **(b)** an LLM or external verifier capable of judging it.
- **Composing Patterns — STORM `[16:12 - 24:20]`:** Generates Wikipedia-style articles by combining:
  - **Parallelization** (direct outline branch vs. research branch)
  - **Orchestrator-Workers** (dynamic perspective generation)
  - **Evaluator-Optimizer** (perspective Q&A loop with search)
  - **Prompt Chaining** (survey → outline → article)
- **Automated Workflow Search — Archon `[24:20 - 34:26]`:** Bayesian search over inference-time building blocks (`Generator`, `Fuser`, `Critic`, `Ranker`, `Verifier`, `Unit Test Generator/Evaluator`) under a token budget.

### B. Agent Reasoning & Action Loops `[34:26 - 56:40]`
- **ReAct `[34:26 - 38:29]`:** Interleave `Thought → Action → Observation`. Grounding prevents CoT hallucination; post-training models for agentic tool use is now standard.
- **Reflexion & CRITIC `[38:29 - 46:32]`:** Actor trajectory → Evaluator → natural-language self-reflection stored in memory. External tool-grounded verifiers (unit tests, search in **CRITIC**) outperform pure LLM self-reflection.
- **CodeAct `[46:32 - 50:33]`:** Emit executable code (e.g., Python calling tool functions) instead of JSON/text tool calls. Enables loops, conditionals, and `min()`/`max()` in a single turn.
- **Plan-Then-Execute (ReWOO & LLM Compiler) `[50:33 - 54:39]`:** Pre-compile a tool-call **DAG** with variable references (ReWOO) or parallel execution + dynamic replan on verifier failure (LLM Compiler). Largely superseded by CodeAct + parallel tool calling.

### C. Context Management & Production Harness (`Pi`) `[56:40 - 01:16:46]`
- **5 Context Patterns:**
  - **Persistent Event Log (OpenHands):** Append-only tagged stream; rebuild LLM messages on each call, enabling non-destructive views and observer hooks.
  - **Memory Offloading:** Store facts/files externally and retrieve via tools (MemGPT).
  - **Compaction:** Summarize turns before a cutoff; adds summarization latency.
  - **Observation Masking (*The Complexity Trap*):** Programmatically truncate/drop old tool outputs (the main token driver in coding agents)—simpler and lower latency, though prefix edits invalidate KV cache.
  - **Context Isolation:** Spawn sub-agents for noisy search + **Progressive Disclosure** via `SKILL.md` metadata snippets loaded on demand.
- **Case Study — Pi `[01:12:55 - 01:16:46]`:** Minimalist, extensible ReAct harness (*"adapt Pi to your workflows"*).
  - **4 default tools:** `read`, `bash`, `edit`, `write` (`bash` acts as CodeAct).
  - **Context:** Branchable tree event log, progressive disclosure skills, cutoff-ID compaction.
  - **Safety & Philosophy:** No permission pop-ups, sub-agents, or plan mode (always auto-mode). Strong models need minimal harnesses; weaker models need stronger harnesses.

---

## 3. Empirical Numbers, Benchmarks & Failure Modes
- **ReAct Scaling `[36:27 - 38:29]`:** In prompting-only tests on a 540B model, parametric knowledge beat ReAct prompting; **fine-tuning** on ReAct reversed this, making reasoning+acting significantly stronger than acting without reasoning.
- **Self-Correction Failure `[40:30 - 42:30]`:** *Large Language Models Cannot Self-Correct Reasoning Yet* showed pure intrinsic self-reflection **degraded** performance on **GSM8K** and **CommonsenseQA** when baselines were controlled; external feedback (CRITIC) or native reasoning traces are required.
- **CodeAct vs. JSON/Text `[48:32]`:** Higher success rate across all tested models and fewer turns than JSON or text tool calling.
- **Archon `[32:22 - 34:26]`:** Discovered multi-model pipelines (20 samples across GPT-4o, Llama 3.1, Qwen 2.5, Wizard → Claude 3.5 Sonnet critique/rank → fusers → GPT-4o verifier) that outperformed **o1** on math once token budget scaled.
- **Observation Masking `[01:06:47 - 01:08:50]`:** Achieved comparable (sometimes higher) solve rates vs. LLM summarization compaction at lower complexity and without summarization latency.
- **Pi Tradeoff `[01:14:57 - 01:16:46]`:** Zero built-in safety guards (runs with caller process permissions) trades safety for simplicity.

---

## 4. Skill Automation Hooks
- **Default to Workflow, Escalate to Agent:** Encode deterministic stages as code/workflows first; use ReAct/CodeAct loops only where branching is dynamic.
- **CodeAct Over Chatty JSON Loops:** Prefer single-script execution (`bash`/Python) for multi-item iteration or aggregation to cut turns and context bloat.
- **Observation Masking Before Compaction:** Drop/truncate stale tool outputs after *N* turns on a fixed cadence (batching KV-cache invalidations) before paying LLM compaction latency.
- **Progressive Disclosure + Event Log:** Expose only skill names/descriptions in system prompt; load full `SKILL.md` on demand and keep an immutable event log for branching/replay.
