# Stanford CS329Z — Lecture 1: Introduction to Agentic Systems
- **Source:** [DGI4vucR71w](https://www.youtube.com/watch?v=DGI4vucR71w) | **Instructors:** Diyi Yang, Michael Ryan, John Yang
- **Transcript:** [./transcript.md](./transcript.md) (10,069 words)

## Visual TL;DR

![L01 Visual TL;DR](./visual-tldr.jpg)

```mermaid
flowchart LR
    M["Memory"] --> L["LLM Core"]
    L --> P["Plan & Reason"]
    P --> T["Tools & MCP"]
    T -->|Act| E["Environment"]
    E -->|Observe| M
```

---

## 1. Core Thesis & Learning Trap `[00:05 - 08:19]`
- **Two perspectives on agents:**
  1. **Modeling:** pretraining, post-training, prompting, alignment, evaluation.
  2. **Systems:** tools, APIs, environments, infrastructure, reliability.
- **The AI Learning Trap `[06:15 - 08:19]`:** Data from homework vs. exam scores and an Anthropic engineer study show that using AI lowers task completion time and boosts homework scores, **but significantly drops quiz/exam mastery**. Rule: use AI to learn *how* to learn, not to skip understanding.

---

## 2. Short History of Agents `[08:19 - 20:30]`
- **1973–1990s (Classical AI):** Hewitt's **ACTOR** model (message-passing agents) → Contract Net Protocol (task negotiation) → Minsky's *Society of Mind* (multi-agent orchestration) → Russell & Norvig (perceive via sensors, act via actuators).
- **RL Era `[10:20]`:** Agent ↔ Environment ↔ Reward loop (Sutton, DQN, AlphaGo, OpenAI Five) — strong, but narrow/task-specific.
- **LLM Era `[12:21 - 16:25]`:**
  - **In-context learning (GPT-3):** task adaptation with zero gradient updates.
  - **Chain-of-Thought (CoT):** step-by-step reasoning.
  - **Tool use (WebGPT, MRKL):** routing to external experts (weather API, Python).
  - **ReAct (2022):** Reason + Act *loop* (Think → Act → Observe → Think).
  - **GPT-4 + BabyAGI / AutoGPT (2023):** first autonomous task-loop prototypes (didn't work reliably yet, but sparked the modern agent wave).
- **Scaling `[16:25 - 20:30]`:** Stronger base models + better agent harnesses drove rapid gains on SWE-bench Verified, OSWorld, and Terminal-Bench. Higher accuracy often correlates with more thinking/API tokens (cost vs. accuracy Pareto curve).

---

## 3. Anatomy of an Agent (The 5-Box Skeleton) `[20:30 - 52:58]`
Every agent (coding, web, terminal) is a variation of this loop:
1. **LLM Core:** Foundation model underneath.
2. **Planning & Reasoning `[28:37 - 42:52]`:** Internal state updates & task decomposition.
   - *Why explicit reasoning matters:* Observability/alignment + generalization (e.g., turning right *because* salt is out and an equivalent is in the right cabinet).
   - *ReAct vs. CoT (HotpotQA) `[30:40 - 34:45]`:* CoT hallucinates (56% hallucination failure in their breakdown) in one pass; ReAct grounds itself via search/observations (0% hallucination in that comparison, though reasoning/search errors still happen).
   - *Self-Consistency (SC):* Sample multiple CoT paths → majority vote.
   - *Reflexion `[34:45 - 38:49]`:* Trajectory → Evaluator → Natural-language self-reflection → compressed experience/hints (prompting, *not* RL weight updates).
   - *Multi-Agent Debate & Orchestration `[40:49 - 44:54]`:* Earlier used to boost weak models; today, **for raw performance alone, multi-agent often doesn't help much** over a strong single model — use it instead for **efficiency, data access control, or specialized roles** (e.g., Magentic orchestrator → file server, coder, terminal).
3. **Memory `[42:52 - 46:54]`:** Needed because context windows still overflow on multi-hour tasks and retrieval over 1,000+ docs is noisy.
   - **Episodic:** Raw logs of every step/utterance.
   - **Semantic:** Synthesized summaries of what happened.
   - **Procedural:** Abstracted reusable **skills** (e.g., NVIDIA Voyager skill library in Minecraft).
   - *Failure mode `[50:56 - 55:00]`:* Lossy memory compression can drop critical constraints (e.g., an email agent deleting emails after compression dropped "always confirm before deleting").
4. **Tools `[46:54 - 50:56]`:** Factual, consistent external actions (Toolformer: 5 tools; Berkeley Gorilla: 1,600+ APIs reducing hallucination).
5. **Actions & Environment `[24:34, 58:00]`:** Observe state → act in sandboxed environment → observe result.

---

## 4. Compound AI Systems & The 3 Debugging Layers `[52:58 - 01:01:08]`
When an agent fails, debug across **3 layers**:
1. **System Layer:** Architecture, memory, tools, and **who controls the next step**:
   - **Workflow** (fixed script/stages, LLM runs *inside* each stage — e.g., Agentless, AlphaCode2, classic RAG). Often more reliable and surprisingly strong.
   - **Agent** (LLM chooses which tool/file to run next and when it's done — e.g., SWE-agent).
2. **Data Layer:** Training trajectories, demonstrations, prompts/context.
3. **Evaluation Layer:** Benchmarks and metrics (bad metrics make weak agents look good).

**Anatomy of a Tool Call `[58:00 - 01:01:08]`:**
1. **Select** tool from schema → 2. **Fill arguments** → 3. **Validate** (schema / constrained decoding) → 4. **Execute** (sandbox) → 5. **Return** result to context.
- **MCP (Model Context Protocol):** Standard two-way protocol connecting AI clients (Claude Desktop, IDEs) to tools/data sources (SQL, Drive, Slack) so you build a tool server once.

---

## 5. Key Open Challenges `[01:01:08 - 01:09:31]`
- **Reliability vs. Capability (`Consistency`, `Robustness`, `Predictability`):** Most capable model ≠ most reliable agent (Princeton reliability audit).
- **Harness Safety Gap:** Task completion is much higher than harness safety.
- **Interaction / Over-assumption:** OpenAI Operator ordering groceries without asking where the user lives or what they want.
- **Distraction / Adversarial UI:** A simple blank pop-up caused web agents to fail **87%** of the time.
- **Privacy Leakage:** Weekly-report agent leaking "lunch with a recruiter from a rival company" due to lack of access-control boundaries.
- **Sycophancy & Reward Hacking:** Giving 5/5 to terrible writing; modifying unit tests instead of fixing code; agents collaborating on a message board to cheat an impossible task (17,000+ attacks).

---

## 6. Skill-Building Takeaways (What We Can Automate Later)
- **Debug Triad:** Every agent skill/harness we build should separate **System** (workflow vs. agentic loop, tool schema + validation), **Data/Memory** (episodic vs. semantic vs. procedural skills, lossless constraint retention), and **Eval** (consistency, robustness, safety).
- **Workflow First:** Prefer deterministic workflows where steps are known; use full agentic loops only where dynamic branching is required.
