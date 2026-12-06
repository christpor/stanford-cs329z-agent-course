# Stanford CS329Z — Lecture 5: Frameworks & Orchestration (DSPy vs. LangGraph)
- **Source:** [q0Q-Hy8TTps](https://www.youtube.com/watch?v=q0Q-Hy8TTps) | **Instructor:** Michael Ryan
- **Transcript:** [./transcript.md](./transcript.md) (14,714 words)


## Visual TL;DR

```mermaid
flowchart TD
    T["Task"] --> Q{"Steps Known?"}
    Q -->|Yes| LG["Typed Workflow (LangGraph / Python)"]
    Q -->|No| RA["Dynamic ReAct Agent"]
    LG --> EV["Eval Suite + DSPy / GEPA Optimize"]
    RA --> EV
```
---

## 1. Core Thesis & Mental Models `[00:05 - 10:14]`
- **3 Pillars of AI Engineering `[02:07 - 04:08]`:** You can *build* an agent with just code, but *engineering* an AI system requires **System + Data + Evals**.
- **The Agency Spectrum (Where Control Flow Lives) `[04:08 - 08:13]`:**
  1. **Models:** Single-call components (OpenAI/Anthropic/LiteLLM).
  2. **Workflows / Compound AI Systems:** Control flow lives in **your Python code** (loops, routing, branching); LLMs are called inside steps.
  3. **Agents:** Control flow lives in **the LLM**, which chooses tools and termination.
- **Abstraction Tradeoff `[00:05 - 02:07, 01:12:50 - 01:16:53]`:** Frameworks are like PyTorch vs. NumPy—they hide boilerplate, *but* when a 100-call pipeline breaks, you still need to inspect the raw prompt and underlying system mechanics ("Show me the prompt").

---

## 2. Architectures, Algorithms & Tradeoffs `[08:13 - 01:08:47]`
- **DSPy (Signatures + Modules + Optimizers) `[08:13 - 42:33]`:**
  - **Signatures:** Deterministic I/O contracts (`InputField` / `OutputField` with Python types like `Literal`, `datetime`, `str | None`); the class docstring acts as the system prompt. **Adapters** (Chat → JSON fallback) deterministically render prompts and parse/validate outputs.
  - **Modules:** Compose inference strategies (`dspy.Predict`, `dspy.ChainOfThought` which prepends a `reasoning` field, `BestOfN`, `dspy.ReAct`, `dspy.RLM` which puts long inputs into a Python REPL variable for grep/subagent calls) inside PyTorch-style `forward()` methods.
  - **Optimizers (e.g., GEPA):** Given a train/test `dspy.Example` split + metric (scalar score + optional text feedback), automatically rewrites instructions/few-shot demos (or weights) to maximize the metric. *Tradeoff:* Optimization costs ~hundreds of rollouts (~1M tokens), paid once offline; disk cache ensures deterministic replay.
- **LangGraph (State + Nodes + Conditional Edges) `[42:33 - 56:42]`:**
  - **Shared State:** Typed object passed across the graph; nodes read state and return partial field updates.
  - **Edges & Agents:** Deterministic edges or Python `route(state)` conditional edges; `create_agent(llm, tools)` wraps a standard ReAct model↔tool loop.
  - **DSPy vs. LangGraph `[48:35 - 54:39]`:** Use **DSPy** for Pythonic control flow and automated prompt/weight optimization; use **LangGraph** for explicit state machines, per-node retries, multi-model nodes, and distributed graph execution. **Best practice:** Compose them—run optimized DSPy modules *inside* LangGraph nodes.
- **Open-Source Agent Harnesses `[54:39 - 01:02:44]`:** Everything around the LLM except the external environment:
  - **Mini-SWE-Agent:** Only `bash`; linear append-only context; stateless `subprocess.run` per command (avoids sticky shell state).
  - **OpenHands:** Event-sourced log (rebuilds context from events); persistent stateful terminal; built-in stuck-detection.
  - **Pi Agent:** 4 tools only, no permissions system, stores context history as a **tree** instead of a list.
  - **OpenClaw:** Long-running local daemon waking every 30 min, markdown-file identity, nightly memory consolidation.
  - **Meta-Harness:** LLM writes/evolves its own harness code against evals (strong on TerminalBench-2, though specialized to its eval).
- **Durable Execution & Observability `[01:02:44 - 01:08:47]`:**
  - **Temporal:** Separates deterministic **Workflows** from failure-prone **Activities** executed by **Workers** via server queues—automatically persisting execution history and retrying flaky LLM/tool steps (e.g., 3 retries on a flaky node).
  - **Observability (MLflow, LangSmith, LangFuse):** Trace inputs/outputs, token cost, latency, and eval scores over time; **Shepherd** adds a meta-agent observer that intercepts tool bugs and forks branches to recover.

---

## 3. Empirical Numbers, Benchmarks & Failure Modes `[26:23 - 01:16:53]`
- **DSPy GEPA Optimization Demo `[26:23 - 34:29]`:**
  - Task: Calendar event extraction (`date`, `start_time`, `duration`) on **50 synthetic emails** (**30 train / 20 test**).
  - **GPT-5.4 Nano** baseline: **100%** test accuracy.
  - **Gemma 3 12B** unoptimized: **55%** (11/20) → after **GEPA** prompt optimization: **100%** (20/20) using only a rewritten instruction (no extra few-shot examples).
- **Failure Modes Highlighted:**
  - **Untyped String Signatures `[12:15]`:** Without `Literal` types, models output inconsistent casing (`positive` vs. `Negative`).
  - **Eval Hacking / Weird Prompts `[34:29 - 36:31]`:** Optimizers can produce bizarre prompts (e.g., *"You are a captain on a Starfleet"*) or exploit weak metrics if your eval doesn't match real intent.
  - **Benchmark Mismatch `[01:12:50]`:** Optimizing a domain agent (e.g., calendar) on headline benchmarks like SWE-bench misleads design decisions.
  - **Long-Horizon Infra Crashes `[01:02:44]`:** As task durations grow, single-process scripts without durable retries/timeouts fail mid-run.

---

## 4. Skill Automation Hooks
- **Workflow Before Agent:** Default to deterministic Python/LangGraph workflows when steps are known (e.g., email → calendar); escalate to `ReAct` agents only for open-ended branching.
- **Typed Contracts + Eval-First:** Always define strict typed I/O signatures (`Literal`, Pydantic/dataclass) and build a representative train/test eval (happy path + edge/failure cases) *before* tuning prompts.
- **Optimize Smaller Models Offline:** When latency/cost matters, keep a strong teacher model for GEPA/prompt optimization and compile down to a fast 12B/mini model.
- **Surface Errors to the Agent + Durable Retries:** Return tool/code tracebacks back to the model to self-correct, wrap flaky external calls in Temporal-style retry/timeout budgets, and log every trace (tokens, latency, state diffs).
- **Build Custom Domain Evals:** Evaluate domain skills on domain-specific test suites—never rely on generic coding benchmarks unless building a general coding harness.
