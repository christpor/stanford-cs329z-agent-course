# Stanford CS329Z — Lecture 9: Optimizing Agents (MIPRO, GEPA, GRPO, Distillation)
- **Source:** [e_m99aR7_3Q](https://www.youtube.com/watch?v=e_m99aR7_3Q) | **Instructor:** Michael Ryan
- **Transcript:** [./transcript.md](./transcript.md) (15,143 words)


## Visual TL;DR

```mermaid
flowchart LR
    E["Eval + Failed Traces"] --> G["GEPA / MIPROv2 Prompt Mutate"]
    G --> C["Git Commit -> Re-Eval"]
    C -->|Better| K["Keep Variant"]
    C -->|Worse| R["Git Revert"]
    K -->|Plateaus| D["Distill to Weights (SFT / GRPO)"]
```
---

## 1. Core Thesis & Mental Models `[00:05 - 10:15]`
- **Optimization = Specifying Intent via Data & Evals:** You cannot guess a priori which prompt/config works best (e.g., on PaLM 2-L, *"Take a deep breath..."* beat *"Let's think step by step"*).
- **3 Prerequisites:** **Data** (rollouts/demos), **System** (LM/workflow/agent), and **Metric/Eval** (pass rate, LLM judge, cost/latency).
- **Why Optimize Today?**
  - **Last-mile adaptation:** Enforce implicit requirements (e.g., ISO-8601 date formatting, multi-event handling) that are hard to specify upfront.
  - **Domain specialization & cost/latency:** Distill or tune smaller models to match larger ones.
  - **Model-upgrade portability:** Re-run optimization automatically when GPT-N+1 ships.

---

## 2. Architectures, Algorithms & Tradeoffs `[10:15 - 01:20:29]`

### A. Context Optimization `[10:15 - 52:50]`
1. **Few-Shot & Bootstrapped Reasoning:**
   - **Ordering Sensitivity (*Fantastically Ordered Prompts*):** Permute train examples; select orderings via **global entropy** over a probing set (even without ground-truth labels) to prevent label collapse.
   - **STaR & DSPy Bootstrap Random Search:** Rejection-sample model reasoning traces (`question → rationale → answer`). Keep traces that pass the metric (STaR adds ground-truth hints on failures for SFT), then sample combinations of *k* successful demos on the devset.
2. **Reflective & Evolutionary Prompt Optimization:**
   - **OPRO:** Feed sorted `(past_instruction, score)` pairs into a meta-prompt so the LLM proposes better instructions.
   - **MIPROv2 `[28:34 - 38:40]`:**
     - Bootstrap few-shot traces via rejection sampling.
     - Propose instructions grounded in **program code**, **data summaries**, **successful traces**, and prompting tips.
     - Run **Bayesian search** (Tree-structured Parzen Estimator / Optuna, framed as a multi-armed bandit) over `(instruction, demo_set)` pairs using mini-batches + periodic full dev evals.
   - **TextGrad `[38:40 - 40:41]`:** Backpropagates natural-language critique ("gradients") backward through multi-stage programs.
   - **GEPA (Genetic Pareto Prompt Evolution) `[40:41 - 52:50]`:** Maintains a **Pareto frontier** of prompts (keep only the best prompt per dev task, discarding Pareto-dominated candidates). Iteratively creates new candidates via:
     - **Reflective Prompt Mutation:** Run mini-batch, reflect on metric feedback `μ`, rewrite prompt.
     - **System-Aware Merge:** Crossover modules from two Pareto-optimal multi-module programs.

### B. Weight Optimization `[52:50 - 01:17:09]`
1. **SFT / Hard Distillation `[52:50 - 58:56]`:** Roll out a capable teacher on diverse tasks, filter trajectories (length/correctness), and cross-entropy train the student. *OpenThoughts-Agent insight:* Don't pick a teacher *too* far ahead (e.g., GPT-5.6 → 3B student) or the student can't learn the distribution. **FireAct** fine-tuned Llama-2 on GPT-4 ReAct/CoT/Reflection traces.
2. **RL — PPO vs. GRPO `[58:56 - 01:11:05]`:**
   - **PPO:** Requires **4 models in memory** (Policy, Reference, Value, Reward), trains **2 models** (Policy + Value), and computes per-token GAE.
   - **GRPO (DeepSeekMath / DeepSeek-R1):** Drops the Value model (**only Policy + Reference** needed when reward is verifiable). Samples a **group** of outputs per prompt, scores each output, and computes group advantage via **z-score** `(r_i - mean(r)) / std(r)` with clipped policy ratio + token-level KL penalty. DeepSeek-R1 alternated RL and cold-start SFT.
3. **On-Policy Distillation `[01:11:05 - 01:17:09]`:** Student generates **on-policy** rollouts; white-box teacher scores every student token via **reverse KL divergence** (dense per-token signal vs. sparse RL reward, and on-policy vs. off-policy SFT). Used for **Qwen3** models `<32B`.

### C. Agents as Optimizers & Strategy Selection `[01:17:09 - 01:20:29]`
- **Self-Modifying Harnesses:** **Darwin Gödel Machine** (archive of repo commits; samples parents proportional to score and inversely proportional to child count for open-ended exploration; discovered compaction and granular file viewing) & **Meta-Harness** (agent edits harness code using past traces).
- **AutoResearch (Karpathy):** Agent reads repo, proposes/commits code changes, runs experiments, keeps wins and reverts losses (used on `nanoGPT`/`nanochat` speedruns).
- **When to Use What (`BetterTogether`):** Context + weight optimization compose (`Prompt → Weights → Prompt`).
  - **Context Opt (GEPA):** Best for API-only models, frequent/daily updates, or expensive env rollouts (high sample efficiency).
  - **Weight Opt:** Best when small models ignore prompts, you want to distill a teacher into a cheaper model, or prompts grow too bloated.

---

## 3. Empirical Numbers, Benchmarks & Failure Modes
- **OPRO (PaLM 2-L) `[24:32]`:** *"Take a deep breath..."* hit **80%** vs. *"Let's think step-by-step"* at **71.8%** and *"Let's figure it out"* at **61%**.
- **Fantastically Ordered Prompts `[16:22]`:** Prompt ordering search via global entropy yielded up to **~8% lifts** over random orderings on GPT-3 (2.7B/175B).
- **GEPA (Papillon privacy task & suite) `[48:46 - 50:47]`:** Reflective mutations gave an **+8%** boost on privacy preservation; GEPA with system-aware merging achieved top accuracy across benchmarks and improved much faster (fewer rollouts) than **GRPO**.
- **FireAct `[56:54 - 58:56]`:** Fine-tuned **Llama-2-13B** reached **34%** accuracy, beating prompted **GPT-3.5 ReAct** (**31%**).
- **Qwen3 On-Policy Distillation on AIME `[01:13:06 - 01:15:09]`:** **74%** accuracy (on-policy distillation) vs. **67%** (RL) vs. **55%** (SFT / off-policy distillation), in fewer GPU hours.
- **Failure Modes `[36:39, 54:51, 01:13:06]`:** Eval **reward hacking** (unfaithful reasoning traces still score high); **teacher-student capability gap** breaking SFT; **sparse RL rewards** failing to pinpoint which token/step erred.

---

## 4. Skill Automation Hooks
- **Evals Before Tweaking:** Never hand-tune prompts without a devset + verifiable metric (exact match, unit tests, or rubric judge); re-run optimization on every base-model upgrade.
- **GEPA Loop for Skills:** Keep a Pareto pool of prompt/skill variants per failure mode; mutate using failed rollout traces and merge winning sub-sections.
- **AutoResearch Pattern:** For any iterative repo optimization, enforce `propose → commit → run eval → keep or git revert → log` so agents never accumulate unverified edits.
- **Distill Only After Context Plateaus:** Start with GEPA/MIPROv2 for API models; escalate to SFT/GRPO/on-policy distillation only when latency, cost, or context bloat demands a smaller model.
