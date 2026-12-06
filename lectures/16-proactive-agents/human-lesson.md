# Stanford CS329Z — Lecture 16: Proactive Agents
- **Source:** [qGPH0rxoBwE](https://www.youtube.com/watch?v=qGPH0rxoBwE) | **Instructor:** Diyi Yang
- **Transcript:** [./transcript.md](./transcript.md) (9,788 words)


## Visual TL;DR

```mermaid
flowchart LR
    EV["Cheap Local Trigger / Timer"] --> WP["Wake Proxy"]
    WP --> IG{"P(useful)*Benefit > (1-P)*Cost?"}
    IG -->|No| SL["Stay Silent"]
    IG -->|Yes| ACT["Propose / Confirm Outbox"]
    ACT --> FB["Log Accept / Reject / Edit"]
```
---

## 1. Core Thesis & Mental Models
- **Reactive vs. Proactive `[02:05 - 06:10]`:**
  - *Reactive agents* wait for explicit prompts and user-supplied context.
  - *Proactive agents* anticipate needs, prefill goals/preferences, and maintain an evolving user model—cutting user prompting burden and working in the background.
- **Classical Roots & Mixed-Initiative Utility `[06:07 - 10:12]`:**
  - Traces from Ashby (a regulator needs a model of the system) → GOMS / Keystroke-Level Model (1980s) → Interface Agents (1990s) → **Eric Horvitz's Mixed-Initiative Systems** (1990s: 2×2 utility table of *Agent Acts vs. User Has Goal*, reasoning under uncertainty).
- **4-Stage Pipeline + 3 Proactive Primitives `[10:11 - 14:16]`:**
  - **Perceive → Model → Predict (optional) → Act**.
  - Extends the classic 5-box agent with: (1) **Trigger** (events/timers), (2) **Interrupt Gate** (when to chime in), and (3) **Feedback** (accept/reject/edit signals).

---

## 2. Architectures, Algorithms & Tradeoffs
- **Always-On Event/Timer Architectures `[12:13 - 18:17]`:**
  - **OpenClaw** (transcribed *Open Cloud*/*open clock*): Chat app → Mac Mini CPU gateway → **Wake Proxy** filters status checks so cloud/GPU inference only wakes on real events, using skills, MCPs, and cron schedules.
  - **Anthropic Always-On Pattern:** Sleeps until inbox/timer event → reads memory + **permissions** → executes → writes **outbox** → updates memory → sleeps.
- **General User Model (GUM / Gumball) `[18:14 - 28:24]`:**
  - Ubiquitous screen observation extracts calibrated propositions with confidence scores (e.g., *wakes up at 5 AM: 0.9*) + RAG retrieval over recent context (e.g., last 2–3 weeks) to handle preference drift `[28:20]`.
- **Mixed-Initiative Interrupt Gate `[22:17 - 26:21]`:**
  - Quantify interrupting vs. staying silent via expected utility: `P(useful) * Benefit - (1 - P) * Cost_FP` vs. `-P * Cost_missed`.
  - Instead of brittle feature-engineered classifiers that cascade errors, query the user model directly for `P`, `Benefit`, and `Cost_FP`.
- **Long-Context Next Action Prediction (Long-NAP) `[30:21 - 40:30]`:**
  - Predicts user actions over the next 5 minutes using retrieval-augmented **in-context learning** (fast adaptation without slow weight updates) and **self-supervised waiting** (wait 2s–1m, score prediction against what the user actually did, store best reasoning traces in memory).
- **Dual-Agent On-Device Split (Coco) `[50:30 - 54:33, 58:33 - 01:00:36]`:**
  - **Local Observer Agent** (always-on, DGX Spark): captures screen, maintains user model, triggers help.
  - **Remote/On-Demand Execution Agent:** handles heavy task execution; user edits/accepts/rejects feed back to tune the local observer. Memory manager swaps training state to host RAM during inference.
- **Privacy as Contextual Integrity `[54:31 - 58:36]`:**
  - More context = higher utility *and* higher exposure. Mitigate via contextual integrity audits, minimal local capture, **bystander data removal** (Slack/video participants), opt-in/out for sensitive topics (health/finance), confirmation before external sends, and incentive alignment (*"Whose agent is it?"* `[01:00:34]`).

---

## 3. Empirical Numbers, Benchmarks & Failure Modes
- **GUM Validation `[24:18 - 28:24]`:** Evaluated on **3,600 emails from 18 users** (propositions stayed conservatively calibrated) plus a **5-user 1-week study** (e.g., inferred a student's Seattle internship move, budget, and schedule backward from moving date even when half the chat was non-English).
- **Long-NAP on Screenomics `[32:23 - 38:29]`:** Trained on 20 sampled users (**1,800 hours / 1.9M screenshots** + clicks/scrolls); outperformed SFT and few-shot prompting, though predictability varied sharply across individuals.
- **Synthetic Gym & Timing vs. Content Gap `[46:29 - 50:32]`:**
  - Generated **6,000 training events** via user simulator + environment gym; reward model matched human accept/reject at **91.8%**.
  - Fine-tuning open models raised F1 (**60 → 67**) and cut false alarms (56 → ~50), meaning **~50% of proactive suggestions were still rejected**.
  - Scoring *when* to assist reached **60%–70%**, while *how* to assist (content) topped out at **~38%**.
- **Coco Deployment `[52:30 - 54:33]`:** In a **10-user 1-week study**, learning from user reactions and edits raised F1 from **0.2 to 0.5**.
- **Key Failure Modes:** Stale/conflicting memory propositions `[28:20]`, annoying interruptions during deep focus `[44:29]`, bystander privacy leaks `[54:31]`, and unprompted public disclosure `[56:32]`.

---

## 4. Skill Automation Hooks
- **Trigger + Wake-Proxy Gate:** Separate cheap event/timer polling (CPU/local script) from expensive LLM wakeups; only invoke the model when an actionable state change occurs.
- **Utility-Threshold Interrupts:** Before surfacing proactive suggestions, estimate `P(useful) * Benefit > (1 - P) * Cost_FP`; stay silent during deep-focus flows or when the user is already about to fix the issue.
- **Local-Observer / Remote-Executor Split:** Keep raw screen/workspace observation local with a rolling retention window (e.g., 2–3 weeks) and minimal context sent to remote execution tools; require explicit user confirmation before any external outbox action.
- **Feedback Loop:** Log accept, reject, and user-edit diffs on every proactive suggestion to calibrate future interrupt thresholds.
