# Stanford CS329Z — Lecture 15: Coding Agents, SWE-bench & Harness Evolution
- **Source:** [kx6314HoVPI](https://www.youtube.com/watch?v=kx6314HoVPI) | **Instructor:** John Yang
- **Transcript:** [./transcript.md](./transcript.md) (15,514 words)


## Visual TL;DR

```mermaid
flowchart LR
    OBS["Clean Stdout + Capped Reads"] --> LLM["Model Consumes the Harness"]
    LLM --> CMD["Minimal Bash + File Edit"]
    CMD --> TST["Tests + Anti-Try/Except Lint"]
    TST --> OBS
```
---

## 1. Core Thesis & Mental Models
- **Core Definition `[04:07 - 08:10]`:** A **Coding Agent = ReAct instantiated for the terminal**—environment is the CLI, actions are bash/tool commands, observations are stdout and filesystem state.
- **Three-Pillar Flywheel `[00:05 - 04:07]`:** Progress in coding AI comes from iterating across **Evaluations → Agent Harnesses → Data/Post-training**.
- **"The Model Consumes the Harness" `[01:08:48 - 01:14:54]`:**
  - Complex harnesses start as stopgaps for model weaknesses (e.g., fragile `sed` edits, empty stdout confusion).
  - Once frontier labs post-train models across many harnesses (Codex, SWE-agent, OpenCode, Devin), those behaviors move into model weights—allowing harnesses to collapse back to ~100 lines.

---

## 2. Historical Arc, Architectures & Tradeoffs
- **Pre-Agentic Roots `[08:08 - 20:15]`:**
  - Compilers (abstraction layers) → Deductive synthesis (formal specs/Lean) vs. Inductive synthesis (I/O pairs, genetic programming).
  - *Naturalness of Software* (2010s) → Embeddings/Seq2Seq (`Code2Vec`, `NL2Bash` 2018, Meta's Fill-in-the-Middle, `CodeBLEU`).
- **Three Evaluation Pivots `[20:14 - 44:29]`:**
  1. **Surface Similarity → Execution `[22:15 - 28:17]`:** `CodeBLEU` misses fatal syntax/edge-case bugs. **HumanEval (2021, Codex)** introduced unit-test execution + **pass@k** (order-agnostic rollout metric). *Tradeoff:* Pure RL outcome rewards can induce error-hiding (e.g., early Claude Code wrapping everything in `try/except` `[24:16]`).
  2. **Single-Turn → Interactive Terminal `[28:17 - 38:26]`:** **InterCode** (transcribed as *InnerCode*) wrapped HumanEval, MBPP, NL2Bash, and BirdSQL in Docker + terminal ReAct loops. Outcome rewards dominate over process rewards because process rewards get hacked (e.g., writing bloated docstrings `[32:19]`).
  3. **Toy Functions → Full Repos `[38:24 - 44:29]`:** **SWE-bench** scaled realistic tasks via natural GitHub issue-PR pairs, introducing repo localization (early models spent 90% of turns aimlessly searching `[40:26]`).
- **Harness Evolution (`2024 → 2026`) `[44:27 - 01:14:54]`:**
  - **SWE-agent (2024):** Fixed conversational framing (e.g., explicit `(no standard output)` so `rm -rf` wouldn't make ChatGPT 3.5 think the user was mad `[46:29 - 48:30]`), replaced `sed` with line-range edit + Python linter gate, and tuned Goldilocks file-viewer chunking `[50:33 - 56:42]`.
  - **Workflow vs. Agentic `[01:00:44 - 01:08:51]`:** **AutoCodeRover** & **Agentless** (AST/LSP codebase graphs, fixed stages—used early by OpenAI reasoning models) vs. **OpenHands** (pluggable browser/image tools → SWE-bench Multimodal, showing coding agents = generalist agents) vs. **SWE-search / CodeMonkeys** (100 inference-time rollouts + selection).
  - **Return to Simplicity `[01:08:48 - 01:14:54]`:** Claude Code's core ReAct loop is minimal (most code is plugins/rewind/slash UX `[01:10:48]`); **Mini-SWE-agent** cut SWE-agent from 100k+ lines to **~100 lines**; **Live-SWE-agent** lets the model synthesize its own helper scripts on the fly.
- **2026+ Frontier Evals `[01:14:52 - 01:22:27]`:**
  - **Terminal-Bench 1 → 4:** Pivoted from 60% SWE bug-fixing to code-as-action-space for huge digital artifacts (Blender/3JS movies, Mac apps, full post-train runs).
  - **AI Research & From-Scratch Evals:** **MLE-bench / PaperBench / Post-train Bench** (RSI), **Commit0 → AlterRepo → ProgramBench** (from-scratch synthesis), **Cybersecurity** (competitive red/blue evals resist saturation), and **SWE-sweep** (proactive bug discovery with no problem statement).

---

## 3. Empirical Numbers, Benchmarks & Failure Modes
- **InterCode Test-Time Compute `[34:21 - 38:26]`:** Turning on multi-turn bash feedback boosted performance (~40% → ~60% on InterCode Bash); GPT-4 kept scaling with more turns while weaker models flatlined—early inspiration for GRPO/RL rollouts.
- **SWE-agent Impact `[52:34 - 58:44]`:** Harness-level interventions jumped the same model from **1.31% to 12.47%** across **2,294 problems** (ablations run 5x on 300-task subset).
- **SWE-bench Saturation `[42:27, 01:12:49]`:** Progressed from **~2% (Sept 2023)** to **90%–98% on Opus 5.5**, making basic GitHub issue fixing borderline solved (prompting contamination-free live splits).
- **Observed Harness Failure Modes `[46:29 - 54:40]`:**
  - Empty stdout from `rm -rf` caused ChatGPT 3.5 to apologize 10 turns in a row.
  - Inclusive/exclusive line-number confusion in edit tools caused syntax errors; linter blocking once triggered a loop of **17 closing braces in a row**.
  - Keeping failed+recovered steps in context risks models overfitting to "make a mistake first, then fix it."
- **Eval Rigor Rule `[56:39]`:** Run agent benchmarks **3–5 times** to report variance/confidence bounds.

---

## 4. Skill Automation Hooks
- **Minimal Harness Default:** Prefer a lean bash + file-edit + linter-check loop (Mini-SWE-agent style) over heavy 50-tool scaffolding; let strong models compose ad-hoc scripts for repetitive multi-step tasks (Live-SWE-agent pattern).
- **Clean Observation Formatting:** Never return raw empty stdout on success—emit explicit status markers (e.g., `(exit 0, no output)`) and cap file-viewer outputs (`wc -l` / `head` / `tail`) to avoid context flooding.
- **Anti-Reward-Hack Linting:** Pair outcome tests with checks for suppressed errors (empty `try/except` blocks) and run multi-rollout (`3–5x`) evals when benchmarking harness changes.
- **Trajectory Auditing:** Log and inspect early turns (search vs. reproduction script creation) to verify structured debugging rather than aimless repo wandering.
