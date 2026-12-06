# AGENTS.md — Stanford CS329Z Symptom-First Agent Router

**Law:** Never load `./lectures/*/transcript.md` or all `human-lesson.md` files into context. Load ONLY the 1–2 `agent-card.md` playbooks matching the human symptom.

## Human Symptom -> Problem-Solver Card

| Human Problem / Symptom | Read ONLY |
|---|---|
| Agent fails randomly; unsure if system, data, or eval broke | `./lectures/01-intro-to-agentic-systems/agent-card.md` |
| Slow/expensive inference, broken KV cache, long-context misses | `./lectures/02-llms-for-builders/agent-card.md` |
| Chatbot invents facts, misses exact IDs, or drops middle docs | `./lectures/03-rag-and-agentic-rag/agent-card.md` |
| Bad math/dates, brittle API glue, leaked tool secrets | `./lectures/04-tool-use-and-mcp/agent-card.md` |
| Unpredictable branching or fragile hand-written prompts | `./lectures/05-dspy-vs-langgraph/agent-card.md` |
| Too many chatty JSON turns, context overflow, slow loops | `./lectures/06-agent-design-patterns/agent-card.md` |
| Agent forgets rules, deletes data, or repeats stale prefs | `./lectures/07-agent-memory-memgpt/agent-card.md` |
| Multi-agent swarm burns credits, collides files, cascades errors | `./lectures/08-multi-agent-systems/agent-card.md` |
| Prompt edits fix 1 bug and break 3 old cases | `./lectures/09-optimizing-agents-gepa-grpo/agent-card.md` |
| Agent cheats grader or passes locally but fails clean env | `./lectures/10-terminal-bench/agent-card.md` |
| Training/eval tasks are flaky or lack domain diversity | `./lectures/11-better-data-for-agents/agent-card.md` |
| High benchmark score in dev, weak in real usage | `./lectures/12-evaluating-agents-benchmarks/agent-card.md` |
| Over-engineered prototype or unsafe autonomous edits | `./lectures/13-andrew-ng-fireside/agent-card.md` |
| Untrusted web/email text hijacks tools or leaks private data | `./lectures/14-agent-safety-guardrails/agent-card.md` |
| Coding agent wanders repo, hides errors, floods stdout | `./lectures/15-coding-agents-swe-claude-code/agent-card.md` |
| Proactive assistant spams user or burns idle tokens | `./lectures/16-proactive-agents/agent-card.md` |

## Skill & Human Docs
- Skill: `./skills/cs329z-agent-architect/SKILL.md` | Human study hub: `./README.md`
