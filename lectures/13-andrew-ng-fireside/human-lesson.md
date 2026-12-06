# Stanford CS329Z — Lecture 13: Andrew Ng Fireside Chat (Building & Evaluating Agents)
- **Source:** [aDHf1r6ZZRA](https://www.youtube.com/watch?v=aDHf1r6ZZRA) | **Instructors:** Andrew Ng (Guest), Diyi Yang (Moderator)
- **Transcript:** [./transcript.md](./transcript.md) (11,739 words)


## Visual TL;DR

```mermaid
flowchart LR
    PR["Fast Sandboxed Prototype"] --> F["Find Real API / Env Failures"]
    F --> EV["Freeze Evals + CI Checks"]
    EV --> HR{"High Consequence?"}
    HR -->|Yes| H["Mandatory Human Review"]
    HR -->|No| SC["Scale Fast"]
```
---

## 1. Core Thesis & Mental Models
- **Disciplined Error Analysis Is the #1 Differentiator `[00:05 - 04:07]`:**
  - Across experienced AI engineers, next-step debugging advice is remarkably correlated—building agents is an engineering discipline, not random prompting.
- **The Two-Stage Process Spectrum `[02:06 - 06:10]`:**
  1. **Early stage:** Quick-and-dirty prototyping (Codex / Claude Code / OpenCode) to jump 0% → 80% fast and inspect real failure modes.
  2. **Late stage:** Rigorous evals + CI regression testing to climb 1% at a time (80% → 90%–98% for production).
  - *Failure traps:* Teams stuck in quick-and-dirty oscillate between improvements and regressions; big-company teams stuck in rigor fail to explore fast.
- **Jagged Intelligence: Verifiable vs. Judgment Tasks `[14:19 - 20:23]`:**
  - **Verifiable tasks** (code, math): objective ground truth → easy to build RL gyms, SFT labels, and benchmarks.
  - **Judgment / unverifiable tasks** (system architecture, feature priority, marketing, hiring): no single right answer, RL gyms suffer reward hacking, and benchmarks under-measure them.
  - **Human Context Advantage `[01:02:52 - 01:04:54]`:** Humans pull in broad, unlogged context (e.g., a customer's facial expression 6 months ago) that agents lack.

---

## 2. Architectures, Practices & Tradeoffs
- **Empirical Discovery Over Theorizing `[06:10 - 10:13]`:**
  - Because model behavior depends on opaque training data, build a minimal harness first (e.g., bash shell + sandbox) instead of spending 3 months over-engineering tools.
  - Example: Ng discovered a public API's actual rate limits were far below its published docs only by running a quick prototype `[08:11]`.
- **Automate Human-Legible Workflows First `[12:16 - 14:19]`:**
  - Workflows humans already execute step-by-step (e.g., PDF invoice routing) are far easier to debug because you can pinpoint the exact step where the agent deviated from human behavior.
  - Primary enterprise value is often **1000x speed/volume**, not just cost savings.
- **Deterministic Sandboxing > Eyeball Code Review `[28:27 - 42:36]`:**
  - Ng stopped writing code by hand and stopped reviewing all AI code by eye (human review is 10x–100x slower and becomes the bottleneck).
  - Trust comes from **deterministic code-based sandboxing** (e.g., restricting agent file tools to one working directory `[30:27]`), CI/CD, rigorous tests, and spawning subagents for security review `[38:33]`.
  - *Exception:* Small, high-stakes code (e.g., 500 lines for a space shuttle `[40:35]`) still warrants human line-by-line review.
- **Vibe Coding Without Understanding Fails `[36:32 - 40:35]`:**
  - Engineering fundamentals (SQL vs. NoSQL vs. vector DB, security, latency, maintainability) are required to supply architectural context and evaluate tradeoffs.
- **Open-Weight vs. Frontier & Team Transformation `[46:39 - 54:47]`:**
  - Open-weight models will survive unless stifled by regulatory capture disguised as AI safety.
  - Tech/prompting skills diffuse rapidly ("prompt engineer" hype vanished in 3 years); the durable moat is practical domain implementation and reorganizing into **AI-native teams**, not just AI-native individuals.

---

## 3. Empirical Claims, Benchmarks & Failure Modes
- **The AI Learning Loss `[22:23 - 26:25]`:**
  - AI chatbots are built to *complete work*, not teach. Ng cites a **UPenn study showing 17% lower closed-book math final exam scores** among students using chatbots (cognitive offloading), warning this compounds across adult careers.
- **Production Coding Agent Failures Observed by Ng's Teams `[34:28 - 36:32]`:**
  - Permanent deletion of production data.
  - Leaving a testing backdoor inside a production website.
  - Auth/registration bug where a user ("John") was told his password matched another user ("Rick").
- **Code Bloat & Token Incentives `[40:35 - 44:38]`:**
  - Coding agents generate needlessly verbose patches (e.g., massive CSS for an empty page), hurting both human/AI reviewability and token burn—noting some model providers' harnesses have incentives to burn more tokens.
- **AI-Slop Sensitivity Gap `[01:04:54 - 01:06:54]`:**
  - Experienced reviewers immediately spot unclear thinking and 100% AI-generated text (e.g., via Pangram) that novices think looks polished.

---

## 4. Skill Automation Hooks
- **Two-Mode Build Gate:** Enforce a lightweight prototype phase (`sandbox + minimal bash/file tools`) to surface real API/environment failures *before* investing in custom tool suites; freeze evals/CI regression checks before scaling past 80%.
- **Hard Sandbox Boundary Rule:** Never rely on prompt instructions alone for safety—enforce working-directory and destructive-action boundaries deterministically in tool code.
- **Conciseness & Tradeoff Spec:** Require explicit architecture/tradeoff context (DB type, auth, latency, cost) before codegen, and enforce minimal-diff / anti-bloat checks so outputs stay reviewable by both humans and reviewer subagents.
- **Human-in-the-Loop Routing:** Skip line-by-line review for low-stakes sandboxed prototypes; mandate human review for small, high-consequence paths (auth, payments, prod migrations).
