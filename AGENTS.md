# AGENTS.md — Stanford CS329Z Just-In-Time Router

**Law:** Never load `./lectures/*/transcript.md` or all `human-lesson.md` files into context. Load ONLY the 1 `agent-card.md` matching your task.

## Task -> Agent Card Router

| If your task involves... | Read ONLY |
|---|---|
| Debugging System/Data/Eval layers or Workflow vs. Agent | `./lectures/01-intro-to-agentic-systems/agent-card.md` |
| Model selection, KV-cache hygiene, decoding, context limits | `./lectures/02-llms-for-builders/agent-card.md` |
| Retrieval, chunking, reranking, BM25 vs. Agentic RAG | `./lectures/03-rag-and-agentic-rag/agent-card.md` |
| Function calling, tool schemas, MCP servers, `pass^k` | `./lectures/04-tool-use-and-mcp/agent-card.md` |
| Typed workflows, DSPy vs. LangGraph, durable retries | `./lectures/05-dspy-vs-langgraph/agent-card.md` |
| ReAct, CodeAct, observation masking, minimal harnesses | `./lectures/06-agent-design-patterns/agent-card.md` |
| Episodic/semantic/procedural memory, MemGPT, compaction | `./lectures/07-agent-memory-memgpt/agent-card.md` |
| Multi-agent swarms, git worktrees, agent-as-tool, A2A | `./lectures/08-multi-agent-systems/agent-card.md` |
| Prompt/skill optimization (GEPA, MIPROv2) vs. GRPO/SFT | `./lectures/09-optimizing-agents-gepa-grpo/agent-card.md` |
| Containerized eval tasks, Harbor, instruction-verifier alignment | `./lectures/10-terminal-bench/agent-card.md` |
| Synthetic tasks, 4x determinism gate, trajectory hygiene | `./lectures/11-better-data-for-agents/agent-card.md` |
| Benchmark design, final-state grading, anti-benchmaxing | `./lectures/12-evaluating-agents-benchmarks/agent-card.md` |
| Prototyping vs. scaling, sandbox boundaries, HITL routing | `./lectures/13-andrew-ng-fireside/agent-card.md` |
| Prompt injection, dual-context isolation, STRIDE, anti-collusion | `./lectures/14-agent-safety-guardrails/agent-card.md` |
| Coding agents, bash/edit loops, clean stdout formatting | `./lectures/15-coding-agents-swe-claude-code/agent-card.md` |
| Proactive triggers, interrupt utility gates, local-only observers | `./lectures/16-proactive-agents/agent-card.md` |

## Skill & Human Docs
- Reusable agent skill: `./skills/cs329z-agent-architect/SKILL.md`
- Human study guide: `./README.md` (deep notes in `./lectures/<nn>-<slug>/human-lesson.md`)
