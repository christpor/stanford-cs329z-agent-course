---
name: cs329z-agent-architect
description: "Stanford CS329Z Engineering AI Agents playbook: Workflow vs. Agent routing, RAG/MCP, MemGPT memory, multi-agent isolation, GEPA/GRPO optimization, eval/benchmark design, safety guardrails, coding & proactive agents."
---

# CS329Z Agent Architect

Apply Stanford CS329Z (*Engineering AI Agents*, Lectures 1–16) principles whenever designing, debugging, optimizing, evaluating, or hardening an AI agent or skill.

## 1. Symptom-First Problem Router (L01–L16)

When solving a real human/engineering problem, diagnose the symptom first, then load the matching `agent-card.md` (in `/home/christ/Documents/Agent course STF/lectures/*/agent-card.md`) or reference module:
- **System / Data / Eval isolation:** L01 (`01-intro-to-agentic-systems`)
- **KV cache / context / model tiering:** L02 (`02-llms-for-builders`)
- **Hallucinations / exact IDs / lost-in-middle:** L03 (`03-rag-and-agentic-rag`) + L04 (`04-tool-use-and-mcp`)
- **Workflow vs. agent / prompt fragility / bloat:** L05 (`05-dspy-vs-langgraph`) + L06 (`06-agent-design-patterns`)
- **Forgotten rules / unsafe deletions / swarm collisions:** L07 (`07-agent-memory-memgpt`) + L08 (`08-multi-agent-systems`)
- **Prompt regressions / flaky evals / benchmark gaming:** L09–L12
- **Prototype-to-prod / prompt injection / coding loops / proactive spam:** L13–L16

### 3-Layer Debug Protocol (L01)
1. **System Layer:** Control flow (Workflow vs. Agent), harness/tools, KV-cache hygiene, memory, sandboxing.
2. **Data Layer:** Trajectories, few-shot demos, synthetic tasks, coverage diversity, prompt/skill wording.
3. **Evaluation Layer:** Metrics (`Pass@k` vs. `pass^k`), final-state grading, leakage/reward-hack checks.

---

## 2. Core Decision Matrices

| Decision | Default Choice | Escalate Only When | Source |
|---|---|---|---|
| **Control Flow** | Deterministic Workflow (Python / typed stages) | Branching is genuinely open-ended → `ReAct` / `CodeAct` | L01, L05, L06 |
| **Tooling** | 4 core tools (`read`, `write`, `edit`, `bash`) + MCP | Domain requires specialized deterministic APIs | L02, L04, L15 |
| **RAG vs. Weights** | Update index / RAG (reranked top-10..20) | Latency/style/reasoning cannot fit in context | L02, L03, L04 |
| **Memory** | Append-only Markdown + `grep` + pinned rules | Multi-session personalization or huge streams → MemGPT/consolidation | L02, L07 |
| **Multi-Agent** | Single strong model | Cleanly divisible worktrees, access boundaries, or context overflow → **agent-as-tool** | L01, L08 |
| **Optimization** | Eval-first → DSPy / GEPA / AutoResearch loop | Context/cost/latency plateaus → SFT / GRPO / on-policy distillation | L05, L09 |
| **Proactivity** | Reactive (wait for user) | Cheap local trigger + `P(useful)*Benefit > (1-P)*Cost_FP` | L16 |

---

## 3. Non-Negotiable Engineering Guardrails

1. **Append-Only Context & Protected Constraints (L02, L07):** Never mutate early system/prefix blocks mid-session (preserves KV cache). Pin destructive-action rules in an immutable header excluded from compaction.
2. **Dual-Context Isolation (L14):** Never pass raw untrusted external text (web pages, emails, issues) directly into a tool-privileged planner—extract via a zero-tool reader or lock tool plans *before* ingestion.
3. **Final-State & `pass^k` Verification (L04, L10, L12, L14):** Never trust agent self-reports. Grade final system/DB/file state in an isolated environment and measure `pass^k` consistency across multiple runs.
4. **4x Determinism & Air-Gap (L11):** Synthetic tasks/tests must pass the oracle 4 consecutive times (and fail starter state) and stay air-gapped from held-out evals.
5. **Clean Observation Formatting (L15):** Emit explicit status on empty stdout (`(exit 0, no output)`), cap file reads, and ban `try/except` error-suppression shortcuts.

---

## 4. Reference Playbooks (Load On Demand)

Read only the reference module matching your current task:
- **Architecture, LLMs, RAG, MCP, DSPy/LangGraph, Patterns (L01–L06):** `references/architecture-and-rag.md`
- **Memory Systems & Multi-Agent Orchestration (L07–L08):** `references/memory-and-multiagent.md`
- **Optimization (GEPA/GRPO), Terminal-Bench, Data & Evals (L09–L12):** `references/optimization-and-evals.md`
- **Build Strategy, Safety, Coding & Proactive Agents (L13–L16):** `references/safety-coding-proactive.md`

### Study / Self-Quiz Mode
If the user asks to **quiz or drill** on CS329Z, pick 1 lecture from `/home/christ/Documents/Agent course STF/lectures/*/human-lesson.md`, ask 3 scenario-based architecture/debugging questions (no trivia), and grade answers against the lesson notes with exact `[MM:SS]` references.
