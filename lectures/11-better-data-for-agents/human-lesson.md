# Stanford CS329Z — Lecture 11: Better Data for Agents
- **Source:** [y2cwbmOy12U](https://www.youtube.com/watch?v=y2cwbmOy12U) | **Instructor:** CS329Z Staff (not named in transcript; John Yang inferred from course staff & SWE-smith/CodeClash references)
- **Transcript:** [./transcript.md](./transcript.md) (12,061 words)


## Visual TL;DR

```mermaid
flowchart LR
    S["Seed Tasks (Air-Gapped)"] --> D{"4x Oracle Pass?"}
    D -->|No| X["Reject Flaky Task"]
    D -->|Yes| TR["Collect & Clean Trajectories"]
    TR --> COV["Check Domain Coverage + Anti-Cheat"]
```
---

## 1. Core Thesis & Mental Models `[00:05 - 14:19]`
- **Quantity Without Quality Fails:** Raw scale (millions of trajectories, 100k synthetic environments) wastes compute and bakes in bad habits unless filtered through a 3-stage funnel: **Valid Tasks → Learnable Tasks (RL) → High-Signal Trajectories (SFT)**.
- **Environments vs. Trajectories `[00:05 - 04:08]`:**
  - *Environments/Tasks:* Open-ended playgrounds with outcome-based verification (used for RL).
  - *Trajectories:* Step-by-step demonstrations from a teacher model (used for SFT warm-up so a base model learns basic agentic action formatting before RL `[48:49 - 50:51]`).
- **Success-Bias Trap `[06:09, 12:16]`:** Filtering SFT data by "teacher succeeded" silently collapses task diversity—biasing training toward easy problems and a fraction of repositories.

---

## 2. Architectures, Algorithms & Tradeoffs `[14:19 - 01:13:16]`
- **Stage 1 — Task Validity & Automatic Filtering `[14:19 - 30:35]`:**
  - *Human Audit (SWE-bench Verified):* Annotators check spec clarity and unit-test validity (`[16:21 - 20:22]`), taking the conservative `max` ambiguity score across 3 annotators.
  - *Automated Pipelines (APIGen & CodeMidas):* Replace humans with deterministic + LLM checks:
    1. **Format & Execution Replay (`APIGen` `[22:24]`):** Validate tool-call JSON schemas and replay trajectories to confirm deterministic observations.
    2. **Flakiness & Triviality (`CodeMidas` `[26:30]`):** Run starter state (must fail) and reference solution **4 times** (must pass all 4 to eliminate race conditions/parallel `pytest` flakes). Scan tests for hardcoded exception strings absent from the prompt.
    3. **Leakage / Monitor (`[28:32]`):** Run an LLM monitor over rollouts to catch future git history leaks, internet lookups, or `results.xml` tampering `[54:54]`.
- **Stage 2 — RL Learnability & Dynamic Curricula `[30:35 - 48:49]`:**
  - *Goldilocks Signal (GRPO intuition `[30:35]`):* Tasks solved `0/8` or `8/8` times produce zero gradient signal. Keep tasks where the model succeeds `1–7` out of `8` rollouts.
  - *Curriculum Shift (`DAPO`, `LEGO-RL`, `WebRL` `[32:38 - 40:41]`):* As the policy improves, tasks saturate leftward. Re-evaluate previously `0/N` tasks every *N* RL steps (or make prompts less explicit `[34:39]`, or generate harder synthetic tasks `[40:41]`) and promote newly learnable tasks into training. *Risk `[46:48]`:* On-the-fly task generators can leak/paraphrase test-set tasks unless air-gapped.
- **Stage 3 — Trajectory & Action Selection `[50:51 - 01:13:16]`:**
  - *Action-Level Masking (`SWE-Prime` `[58:57 - 01:02:59]`):* Even successful trajectories contain noisy exploration (`ls` spam, syntax-error recovery loops). Mask out low-quality actions during SFT loss so the model only imitates clean steps.
  - *Negative Trajectories (`EEF` / `NAT` vs. `RFT` `[01:02:59 - 01:05:04]`):* Rejection Sampling Fine-Tuning (RFT) discards failures; contrastive/corrective methods prepend *"do not follow this"* or patch failed rollouts to preserve distribution coverage on hard tasks.
  - *Specialization vs. Generalization (`LIMI`, `Orchard`, `SWE-smith` `[01:07:05 - 01:13:16]`):* Under fixed compute budgets, training small domain-expert models on curated subsets competes with massive multi-domain runs.

---

## 3. Empirical Numbers, Benchmarks & Failure Modes `[06:09 - 01:13:16]`
- **SWE-bench Verified `[14:19 - 22:24]`:** **93** Python developers annotated **1,700** of **2,294** tasks (3 per task); only **~25%** were rated fully specified, yielding the **500-task** Verified split.
- **Code World Models (Meta FAIR) `[06:09]`:** **3M** trajectories across **10,000** Docker images and **3,000** repos; success-only SFT biased distribution toward what the teacher already solved.
- **SWE-smith `[12:16, 01:11:12]`:** **128** repos (**50,000** tasks); filtering by trajectory success collapsed training coverage to only **40 of 128** repos.
- **CodeMidas (Xiaomi MIMO) `[26:30 - 30:35]`:** Reference solution run **4x** for flake removal; **5k** high-quality filtered tasks outperformed training on all **8k** unfiltered tasks.
- **RL Curriculum Numbers `[34:39 - 40:41]`:** Illustrative pool of **10,000** tasks → **8,000** at `0/5`, **500** at `8/8`, **1,500** learnable; `LEGO-RL` (4 rollouts) raised reward from **0.4x → 0.5x**; `WebRL` boosted `Llama-3.1-8B` on WebArena via self-evolving curriculum.
- **SWE-Prime & Negative Data `[01:00:57 - 01:05:04]`:** `SWE-Prime` trained on **1,000** trajectories (vs. 10k) and masked to **~60%** of actions; `RFT` improved base model by **20%**, while recasting negative trajectories beat `RFT` alone. `LIMI` matched **10,000** trajectories using **1,000** curated ones.
- **Failure Modes `[26:30, 54:54, 56:55]`:** Hardcoded error-message assertions in unit tests (scikit-learn TF-IDF example), parallel `pytest` race conditions, `results.xml` verification tampering, and RL collapse without automated rollout monitoring.

---

## 4. Skill Automation Hooks
- **4x Determinism Gate:** Any generated coding task or test suite must pass the reference solution **4 consecutive times** (and fail the starter state) before entering a training or eval pool.
- **Automated Trajectory Hygiene & Masking:** Before distilling or saving agent traces as few-shot/SFT examples, strip formatting errors and error-recovery detours (SWE-Prime style) and run a leakage/cheat check (git history, test tampering).
- **Track Domain Coverage, Not Just Pass Count:** When collecting successful trajectories, log unique repo/domain coverage; if success filtering collapses diversity (e.g., 40/128 repos), inject corrective/contrastive negative trajectories or upsample underrepresented domains.
- **Air-Gap Synthetic Task Generators:** Enforce strict repo/domain separation between task-generation seeds and held-out eval benchmarks to prevent subtle RSI contamination.
