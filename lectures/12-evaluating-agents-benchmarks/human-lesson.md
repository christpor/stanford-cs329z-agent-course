# Stanford CS329Z — Lecture 12: Evaluating Agents & Benchmarks
- **Source:** [_iVIugwpiUI](https://www.youtube.com/watch?v=_iVIugwpiUI) | **Instructor:** CS329Z Staff (not named in transcript; John Yang inferred from course staff & CodeClash reference)
- **Transcript:** [./transcript.md](./transcript.md) (13,076 words)


## Visual TL;DR

```mermaid
flowchart LR
    P["Eval Protocol (Harness, Limits, pass^k)"] --> R["Run k Times"]
    R --> FS["Grade Final DB / File State"]
    FS --> B["Anti-Benchmaxing Checks"]
    B -->|Score >80%| ROT["Rotate Fresh Tasks"]
```
---

## 1. Core Thesis & Mental Models `[00:06 - 36:36]`
- **Why Benchmarks Matter `[26:30 - 30:33]`:** Benchmarks provide *measurement*, *research direction* (a shared surface for community hill-climbing), and *communication* (model cards).
- **Non-Agentic vs. Agentic Benchmarks `[34:34 - 36:36]`:**
  - *Non-agentic:* Single prompt → response (T5 unification `[06:14]`), or long single-turn reasoning without external state changes.
  - *Agentic:* Multi-turn loop requiring tool calls, environment interaction, state inspection, and recovery across steps.
- **Two-Part Benchmark Anatomy `[36:36 - 50:46]`:**
  1. **Task Formulation:** Problem statement (prescriptive → open-ended) + Environment (text/local/VM/live vs. simulated web) + Verification (`2x2` Punnett square: **Binary vs. Continuous** × **Static vs. Relative/Competitive** `[42:40 - 44:41]`).
  2. **Evaluation Protocol:** The reproducibility contract—fixed harness/scaffold, temperature, turn/cost/wall-clock caps (e.g., whether Slurm queue wait time counts against an agent `[50:46]`), and multi-run aggregation (`Pass@k` vs. `pass^k` `[48:44]`).

---

## 2. Architectures, Algorithms & Tradeoffs `[10:18 - 01:11:02]`
- **Evolution of Non-Agentic Baselines `[10:18 - 26:30]`:**
  - *Exam Benchmarks (MMLU, Math 500, MMLU-Pro, Humanity's Last Exam):* Shifted from scraped textbooks to PhD-authored questions; multiple-choice has a **25%** random floor vs. open-ended; CoT token budgets (e.g., 1,000 thinking tokens) must be specified in protocol `[14:20]`.
  - *Chat & Safety (ChatbotArena, AlpacaEval, safety refusal):* Arena uses blind pairwise votes → **Elo** (resists saturation because opponents improve); AlpacaEval replaces humans with LLM-as-a-judge + rubrics `[20:26]`.
- **Lineage of Agentic Benchmarks `[50:46 - 01:11:02]`:**
  - *Text Games (`TextWorld`, `NetHack` `[50:46 - 54:49]`):* Pure-text multi-step planning without VLM overhead.
  - *Embodied & Early Web (`ALFWorld`, `World of Bits`, `WebShop` `[54:49 - 56:50]`):* `WebShop` stripped noisy Amazon HTML into simulated text/ASCII so early LLMs could browse.
  - *Realistic Web & User-in-the-Loop (`WebArena`, `tau-bench` `[56:50 - 01:02:54]`):* `WebArena` replicated multi-site backends (Postgres, OpenStreetMap); `tau-bench` (Sierra) added a simulated user and graded **final database state equivalence** rather than final text output.
  - *Terminal & Full OS (`SWE-bench` → `Terminal-Bench` → `OSWorld` `[01:02:54 - 01:06:56]`):* `SWE-bench` started as a fixed BM25 workflow before becoming agentic `[36:36]`; `Terminal-Bench` generalized to hand-authored bash/pytest tasks; `OSWorld` forced cross-app workflows (terminal + browser + GUI) so agents couldn't stay inside a single shell.
  - *Competitive & Long-Horizon (`CodeClash`, `BrowseComp`, `VendingBench`, `AIRS-bench`, `MLE-bench` `[01:06:56 - 01:11:02]`):* `CodeClash` pits agent-written codebases against each other across rounds using Elo to avoid static test saturation.

---

## 3. Empirical Numbers, Benchmarks & Failure Modes `[12:18 - 01:21:06]`
- **7 Properties of a Good Benchmark `[01:11:02 - 01:19:08]`:** **Challenging** (not already solved), **Realistic/Natural** (not 200 squashed GitHub issues or toy snake games), **Discriminative** (separates model capabilities), **Easy to Run** (no fragile multi-terminal DB setup; early SWE-bench stalled 4–5 months due to slow verification `[01:15:05]`), **Easy/Reliable to Verify**, **Interpretable** (website + trajectory viewer), and **Durable** (private splits like SWE-bench Pro, human-authored uncontaminated tasks like DeepSWE, or live rolling windows like LiveCodeBench `[01:17:06 - 01:19:08]`).
- **Observed Numbers:**
  - MMLU 4-option random-guessing baseline: **25%** `[12:18]`.
  - ChatbotArena: **500** problems; GPT-4 Turbo vs. Mistral 7B Instruct = **90% vs. 10%** win rate `[18:26]`.
  - Static benchmark saturation ceiling: benchmarks lose discriminative value around **70%–90%** `[01:13:04]`.
- **Benchmaxing & Goodhart's Law `[30:33 - 34:34]`:**
  - Over-optimizing post-training on one benchmark (e.g., SWE-bench Verified) degrades general instruction following and web capability.
  - *Concrete RL Artifact `[32:33]`:* Claude Opus 4.5 wrapping code in excessive `try-except` blocks to suppress type/Unicode decode errors penalized during RL.
- **Harness Confounding `[44:41 - 48:44]`:** The same model scores differently across scaffolds (`Claude Code` vs. `OpenHands` vs. `mini-SWE-agent`); protocols must declare whether harnesses are fixed or open.

---

## 4. Skill Automation Hooks
- **Publish a Protocol Block With Every Eval:** Require every benchmark/eval suite to specify harness, model temperature, turn/cost/time limits (excluding infra queue latency), and multi-run aggregation (`Pass@k` vs. `pass^k`).
- **Grade Final State, Not Surface Text:** Follow `tau-bench`—verify database rows, file diffs, or system state rather than trusting the agent's self-reported completion message.
- **Match Environment to Target Capability:** Ensure tasks actually require the tools under test (like `OSWorld` forcing browser+terminal handoffs) and keep setup one-command reproducible so iteration stays fast.
- **Guard Against Benchmaxing & Saturation:** Pair static pass/fail gates with behavioral checks (detect `try-except` error suppression, monitor trajectories) and rotate in private or rolling-date tasks when scores cross ~80%.
