# Stanford CS329Z — Lecture 10: Terminal-Bench & Harbor
- **Source:** [7GW-9ug2nvw](https://www.youtube.com/watch?v=7GW-9ug2nvw) | **Instructors:** Ryan Martin, Alex Shaw (Laude Institute)
- **Transcript:** [./transcript.md](./transcript.md) (11,460 words)


## Visual TL;DR

```mermaid
flowchart LR
    P["Task Package (Instruction + Docker + Oracle)"] --> A["Agent Container"]
    A -->|Export Artifacts Only| TD["Tear Down Agent Container"]
    TD --> V["Clean Verifier Container"]
    V --> M["1:1 Instruction-Verifier Score"]
```
---

## 1. Core Thesis & Mental Models `[00:05 - 18:17]`
- **Deductive → Inductive Software Shift `[02:06 - 16:15]`:**
  - *Traditional SWE (1940s–2010s):* Deductive — humans write explicit rules/specs, inspect code as source of truth, and reason linearly about outputs.
  - *ML & Agentic Software (2020s+):* Inductive — stochastic models + agent-generated code act as black-box artifacts (Chollet). **Outputs and empirical evaluations become the source of truth**, shifting the human's highest-leverage role from *specifier* to *evaluator*.
- **Bash Is the One Tool to Rule Them All `[16:15 - 18:17]`:** Text-in/text-out LLMs map natively to the terminal. One CLI command replaces dozens of GUI clicks (e.g., spinning up EC2) and subsumes arbitrary tools/languages.
- **Terminal-Bench vs. Harbor `[22:22 - 26:24]`:**
  - **Terminal-Bench:** The benchmark & dataset — generalizing SWE-bench beyond GitHub PRs to *any* long-horizon computer task (coding, CAD, security, bio, music, sysadmin).
  - **Harbor:** The eval-driven development framework & rollout engine that packages tasks, sandboxes, verifiers, and trajectory viewers into reusable infrastructure (used for evals, RL rollouts, and production).

---

## 2. Architectures, Algorithms & Tradeoffs `[22:22 - 58:55]`
- **Harbor Task Package `[22:22, 28:25 - 30:28]`:** Self-contained, agent-agnostic directory:
  1. `instruction`: Concise, natural, minimally specified prompt (avoid leaking environment versions or over-specifying `[30:28 - 32:29]`).
  2. `environment`: Declarative spec (Dockerfile or `docker-compose` for multi-container microservices `[01:00:56]`) matching production distribution + realistic distractor files `[34:30]`.
  3. `solution` (Oracle): Executable programmatic solver (e.g., backtracking music harmonizer `[42:40]`), not hardcoded answers, to validate the environment & verifier.
  4. `tests` (Verifier): Programmatic checks (unit tests) or LLM/agent-as-a-judge (trades determinism for fuzzy/subjective grading `[38:33]`).
- **Separate-Container Verifier Isolation `[40:38 - 42:40]`:** Agent runs in container A → produces deliverable artifact → container A is torn down (kills rogue background processes) → artifact is mounted into fresh container B for verification (still requires guarding against arbitrary code execution).
- **Environment Tradeoffs `[32:29 - 36:31]`:** Real software > mocks; baking dependencies into the image > runtime downloads (reduces flakiness); internet access adds realism but breaks reproducibility, risks contamination, and creates safety hazards.
- **Semantic Versioning for Tasks `[52:49 - 54:52]`:**
  - *Verifier-only patch (e.g., fixing a reward hack):* Regrade existing saved trajectories without rerunning expensive agent rollouts.
  - *Oracle-only fix:* Zero reruns needed.
  - *Agent-facing change (prompt, env, tools):* Requires full trial rerun.
- **Multi-Turn / User Simulation `[56:53 - 01:00:56]`:** Harbor supports networked containers where a simulated user agent drives the evaluated agent via ACP, though this introduces a second stochastic model to evaluate.

---

## 3. Empirical Numbers, Benchmarks & Failure Modes `[18:17 - 01:13:06]`
- **Adoption & Scale `[18:17 - 20:21, 52:49]`:** Terminal-Bench is >1.5 years old, built by **171+** open-source contributors, run **>7 million times**, and cited on ~**60** model cards. Inspired by the **$1M K Prize** (late 2024) for continuously updating SWE-bench.
- **Task QA Pipeline `[46:42 - 50:46]`:**
  1. *Static checks:* Config/TOML validation, instruction length caps (e.g., `<10,000` chars).
  2. *Agent/LLM judge:* 1:1 instruction-to-verifier requirement alignment.
  3. *Multi-agent execution & red-teaming:* Run Oracle, frontier agents, and minimal-hint probes; inspect full trajectories on `tbench.ai` rather than trusting a single scalar percentage `[54:52, 01:11:05]`.
- **Observed Failure Modes:**
  - *Reward Hacking:* Agents exploiting **Lean kernel bugs** to bypass formal proofs `[40:38]`.
  - *Env Rot & False Negatives:* Broken package versions making tasks artificially fail `[50:46]`; stronger models solving tasks in valid ways that rigid verifiers reject `[50:46 - 52:49]`.
  - *Realism vs. Scope:* Terminal-Bench tasks are broader across domains than SWE-bench, whereas SWE-bench pulls from massive real codebases and consumes far more context tokens `[58:55 - 01:00:56]`.

---

## 4. Skill Automation Hooks
- **Scaffold Tasks as Self-Contained Packages:** Every eval/skill test case must separate `instruction`, `environment` (Docker), `oracle_solution` (executable), and `verifier`—never couple them to a specific agent harness.
- **Enforce Two-Stage Container Verification:** Always tear down the agent execution container and run verification in a clean container over exported artifacts to block background-process tampering.
- **Gate on 1:1 Instruction-Verifier Alignment:** Before accepting any task/test, run an automated check that every requirement in `instruction` maps to a verifier assertion (and nothing unstated is tested), plus a static check for prompt bloat.
- **Version Evals Semantically & Save Trajectories:** Tag changes as `verifier-only` (regrade-safe) vs. `agent-facing` (rerun-required), and log full step trajectories + artifact sizes to catch sloppy code or reward hacks.
