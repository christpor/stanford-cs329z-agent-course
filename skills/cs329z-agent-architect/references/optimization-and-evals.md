# Optimization, Data & Evaluation (L09–L12)

## L09: Optimizing Agents — Prompts vs. Weights
- **Eval-First Rule:** Never hand-tune prompts without a devset + verifiable metric; re-run optimization on every base-model upgrade.
- **Context Optimization First (DSPy / MIPROv2 / GEPA):** Keep a Pareto pool of prompt/skill variants per failure mode, mutate using failed rollout traces, and merge winning sub-sections.
- **AutoResearch Pattern:** For iterative repo/skill optimization, enforce `propose → commit → run eval → keep or git revert → log`.
- **Weight Escalation:** Move to SFT (FireAct), GRPO, or on-policy distillation only after context optimization plateaus and latency/cost demands a smaller model.

## L10–L12: Terminal-Bench, Data Quality & Benchmark Design
- **Self-Contained Task Packages (Harbor):** Separate `instruction`, `environment` (Docker), `oracle_solution`, and `verifier`.
- **Two-Stage Container Verification:** Tear down the agent container and run verification in a clean container over exported artifacts to prevent background-process tampering.
- **1:1 Instruction-Verifier Alignment:** Every requirement in `instruction` must map to a verifier assertion (and nothing unstated should be tested).
- **4x Determinism Gate & Air-Gap:** Synthetic tasks must pass the oracle **4 consecutive times** (and fail starter state), strip formatting/detour noise from trajectories, track domain coverage (not just pass count), and stay air-gapped from held-out evals.
- **Eval Protocol & Final-State Grading:** Always report harness, temperature, turn/cost/time limits, and `pass^k` consistency; grade final DB/file state (`tau-bench` style) rather than agent self-reports, and rotate tasks when scores exceed ~80%.
