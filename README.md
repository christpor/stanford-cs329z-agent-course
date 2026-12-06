# Stanford CS329Z: Engineering AI Agents — Dual-Track Study & Agent Knowledge Repo

A dual-track engineering repository for all 16 lectures of Stanford CS329Z (*Engineering AI Agents* — Diyi Yang, Michael Ryan, John Yang, plus guest lectures from Alex Shaw, Ryan Marten, and Andrew Ng).

Raw lecture transcripts total ~285,000 tokens, which overwhelms context windows and degrades agent reasoning. This repository splits every lecture into a **human study track** (`human-lesson.md` with `[MM:SS]` timeline anchors) and an **agent execution track** (`agent-card.md`, <=13 lines / <=950 bytes each) routed on demand via [AGENTS.md](./AGENTS.md).

## Course Architecture Map

```mermaid
flowchart LR
    P1["1. System & RAG (L01-L06)"] --> P2["2. Memory & Multi-Agent (L07-L08)"]
    P2 --> P3["3. Optimize & Eval (L09-L12)"]
    P3 --> P4["4. Safety, Coding & Proactive (L13-L16)"]
```

## 30-Second Setup

<details>
<summary>Option 1: Clone for Human Study</summary>

```bash
git clone https://github.com/christpor/stanford-cs329z-agent-course.git
cd stanford-cs329z-agent-course
```

Open any `./lectures/<nn>-<slug>/human-lesson.md` for timestamped breakdowns, or `transcript.md` for the full lecture text.

</details>

<details>
<summary>Option 2: Install the Agent Skill (Antigravity / Claude Code / Codex)</summary>

```bash
cp -r ./skills/cs329z-agent-architect ~/.gemini/antigravity-cli/skills/cs329z-agent-architect
```

Or copy `./skills/cs329z-agent-architect` into your agent harness's `skills/` directory and invoke `/cs329z-agent-architect`.

</details>

<details>
<summary>Option 3: Use AGENTS.md Just-In-Time Routing</summary>

Point your coding agent at [AGENTS.md](./AGENTS.md). It maps each engineering problem (RAG, MCP, MemGPT, multi-agent isolation, GEPA/GRPO, evals, prompt-injection safety) to a single 13-line `./lectures/<nn>-<slug>/agent-card.md`.

</details>

## Why This Exists

### 1. Context Bloat -> Just-In-Time Agent Cards
- **Problem:** Loading raw transcripts (~285k tokens) or even full study notes (~25k tokens) into an agent prompt wastes budget and dilutes attention.
- **Fix:** [AGENTS.md](./AGENTS.md) routes agents to a single <=950-byte `agent-card.md` (`WHEN / DO / NEVER / VERIFY`) per task—cutting context load by ~99%.

### 2. Scattered Notes -> Clean Per-Lecture Folders
- **Problem:** Separating transcripts and summaries across unrelated directories makes it hard to cross-reference claims against source timestamps.
- **Fix:** Each lecture lives in `./lectures/<nn>-<slug>/` with three consistent files: `human-lesson.md`, `agent-card.md`, and `transcript.md`.

### 3. Passive Reading -> Reusable Agent Skill
- **Problem:** Watching 16 hours of university lectures rarely translates into consistent engineering guardrails in daily coding.
- **Fix:** [cs329z-agent-architect](./skills/cs329z-agent-architect/SKILL.md) encodes the course's 3-layer debug protocol, decision matrices, and 4 modular [references](./skills/cs329z-agent-architect/references/architecture-and-rag.md) directly into your agent workflow.

## Lecture Reference

<details>
<summary>All 16 Lectures (Human Lessons, Agent Cards, and Transcripts)</summary>

| # | Topic | Human Lesson | Agent Card | Transcript |
|---|---|---|---|---|
| 01 | Introduction to Agentic Systems | [human-lesson.md](./lectures/01-intro-to-agentic-systems/human-lesson.md) | [agent-card.md](./lectures/01-intro-to-agentic-systems/agent-card.md) | [transcript.md](./lectures/01-intro-to-agentic-systems/transcript.md) |
| 02 | Large Language Models for Builders | [human-lesson.md](./lectures/02-llms-for-builders/human-lesson.md) | [agent-card.md](./lectures/02-llms-for-builders/agent-card.md) | [transcript.md](./lectures/02-llms-for-builders/transcript.md) |
| 03 | RAG Explained: BM25 to Agentic RAG | [human-lesson.md](./lectures/03-rag-and-agentic-rag/human-lesson.md) | [agent-card.md](./lectures/03-rag-and-agentic-rag/agent-card.md) | [transcript.md](./lectures/03-rag-and-agentic-rag/transcript.md) |
| 04 | Tool Use: Function Calling & MCP | [human-lesson.md](./lectures/04-tool-use-and-mcp/human-lesson.md) | [agent-card.md](./lectures/04-tool-use-and-mcp/agent-card.md) | [transcript.md](./lectures/04-tool-use-and-mcp/transcript.md) |
| 05 | DSPy vs. LangGraph | [human-lesson.md](./lectures/05-dspy-vs-langgraph/human-lesson.md) | [agent-card.md](./lectures/05-dspy-vs-langgraph/agent-card.md) | [transcript.md](./lectures/05-dspy-vs-langgraph/transcript.md) |
| 06 | AI Agent Design Patterns | [human-lesson.md](./lectures/06-agent-design-patterns/human-lesson.md) | [agent-card.md](./lectures/06-agent-design-patterns/agent-card.md) | [transcript.md](./lectures/06-agent-design-patterns/transcript.md) |
| 07 | Agent Memory & MemGPT | [human-lesson.md](./lectures/07-agent-memory-memgpt/human-lesson.md) | [agent-card.md](./lectures/07-agent-memory-memgpt/agent-card.md) | [transcript.md](./lectures/07-agent-memory-memgpt/transcript.md) |
| 08 | Multi-Agent Systems | [human-lesson.md](./lectures/08-multi-agent-systems/human-lesson.md) | [agent-card.md](./lectures/08-multi-agent-systems/agent-card.md) | [transcript.md](./lectures/08-multi-agent-systems/transcript.md) |
| 09 | Optimizing Agents: GEPA vs. GRPO | [human-lesson.md](./lectures/09-optimizing-agents-gepa-grpo/human-lesson.md) | [agent-card.md](./lectures/09-optimizing-agents-gepa-grpo/agent-card.md) | [transcript.md](./lectures/09-optimizing-agents-gepa-grpo/transcript.md) |
| 10 | Terminal-Bench: Evaluating Agents | [human-lesson.md](./lectures/10-terminal-bench/human-lesson.md) | [agent-card.md](./lectures/10-terminal-bench/agent-card.md) | [transcript.md](./lectures/10-terminal-bench/transcript.md) |
| 11 | Better Data for AI Agents | [human-lesson.md](./lectures/11-better-data-for-agents/human-lesson.md) | [agent-card.md](./lectures/11-better-data-for-agents/agent-card.md) | [transcript.md](./lectures/11-better-data-for-agents/transcript.md) |
| 12 | Evaluating Agents: Benchmark Design | [human-lesson.md](./lectures/12-evaluating-agents-benchmarks/human-lesson.md) | [agent-card.md](./lectures/12-evaluating-agents-benchmarks/agent-card.md) | [transcript.md](./lectures/12-evaluating-agents-benchmarks/transcript.md) |
| 13 | Andrew Ng on Building AI Agents | [human-lesson.md](./lectures/13-andrew-ng-fireside/human-lesson.md) | [agent-card.md](./lectures/13-andrew-ng-fireside/agent-card.md) | [transcript.md](./lectures/13-andrew-ng-fireside/transcript.md) |
| 14 | Agent Safety & Guardrails | [human-lesson.md](./lectures/14-agent-safety-guardrails/human-lesson.md) | [agent-card.md](./lectures/14-agent-safety-guardrails/agent-card.md) | [transcript.md](./lectures/14-agent-safety-guardrails/transcript.md) |
| 15 | Coding Agents: SWE-agent & Claude Code | [human-lesson.md](./lectures/15-coding-agents-swe-claude-code/human-lesson.md) | [agent-card.md](./lectures/15-coding-agents-swe-claude-code/agent-card.md) | [transcript.md](./lectures/15-coding-agents-swe-claude-code/transcript.md) |
| 16 | Proactive AI Agents | [human-lesson.md](./lectures/16-proactive-agents/human-lesson.md) | [agent-card.md](./lectures/16-proactive-agents/agent-card.md) | [transcript.md](./lectures/16-proactive-agents/transcript.md) |

</details>

## License

Original study notes, agent cards, router files, and the `cs329z-agent-architect` skill are licensed under the [MIT License](./LICENSE). Lecture content and transcripts are derived from the publicly available Stanford CS329Z YouTube lectures for educational study.
