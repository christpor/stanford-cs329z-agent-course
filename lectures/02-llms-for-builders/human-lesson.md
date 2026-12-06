# Stanford CS329Z — Lecture 2: Large Language Models (LLMs for Builders)
- **Source:** [Vr1NzH8bT44](https://www.youtube.com/watch?v=Vr1NzH8bT44) | **Instructor:** Michael Ryan
- **Transcript:** [./transcript.md](./transcript.md) (14,138 words)


## Visual TL;DR

```mermaid
flowchart LR
    P["Append-Only Prefix"] --> KV["KV Cache Hit"]
    KV --> A["Causal Self-Attention"]
    A --> D["Decoding (Temp / Top-p)"]
    D --> O["Output / Tool Call"]
```
---

## 1. Core Thesis & Mental Models `[00:05 - 16:23]`
- **The 3-Layer LLM Stack `[00:05 - 04:08]`:**
  1. **LLM Engineering (CS336):** Distributed compute, GPU kernels, scaling laws, post-training.
  2. **LLM Adaptation (CS224N):** Fine-tuning, distillation, LoRA, in-context learning.
  3. **Applications (CS329Z):** Agents, chatbots, RAG — you build here, *but* understanding attention, KV caches, and inference bottlenecks dictates model selection and harness design.
- **Autoregressive Modeling `[04:08 - 08:15]`:** $P(x_1, \dots, x_n) = \prod_t P(x_t \mid x_{<t})$ (computed via sum of log-probs for numerical stability). Treated as generative because it models full sequence probability and enables sampling.
- **Decoding Strategies `[08:15 - 16:23]`:**
  - **Greedy:** Always pick argmax token; **Top-k:** sample from top $k$ tokens; **Top-p (nucleus):** sample from smallest set summing above $p$; **Temperature ($T$):** divides logits before softmax (low $T$ for deterministic math/code, high $T$ for creative diversity).
  - **Beam Search:** Explores multiple future branches (e.g., 5 tokens ahead) scored by an external verifier/value function, at higher time and memory cost.

---

## 2. Architectures, Algorithms & Tradeoffs `[16:23 - 01:04:54]`
- **Decoder-Only Transformer `[16:23 - 30:32]`:** Token embeddings + positional embeddings → stacked Transformer blocks (`LayerNorm` → Multi-Head Causal Self-Attention + residual → Feed-Forward MLP + residual) → LM head over vocabulary (~128k tokens).
  - **Causal Mask:** Prevents token $t$ from attending to $>t$, aligning training with autoregressive generation. Positional embeddings are required because attention itself is order-agnostic.
  - **Training vs. Recurrence `[28:31]`:** Transformers process sequences in $O(1)$ sequential steps (GPU-parallel training), unlike $O(n)$ RNNs/LSTMs, at the cost of $O(n^2)$ attention complexity.
- **Full Softmax vs. Linear Attention `[30:32 - 36:38]`:**
  - **Full Softmax:** $O(n^2)$ compute, $O(n)$ KV cache; every token attends to all prior tokens (strong long-context recall).
  - **Linear Attention (RWKV, Mamba, DeltaNet):** Drops softmax to reorder $(Q K^T) V \to Q (K^T V)$, maintaining a fixed $d \times d$ state matrix ($O(n)$ compute, $O(1)$ memory). *Tradeoff:* Condensing history into a fixed state degrades long-context retrieval; modern hybrids (e.g., Kimi K3) interleave linear/gated layers with periodic global attention layers.
- **Training Pipeline `[36:38 - 52:50]`:**
  - **Pre-training:** Cross-entropy loss over web crawls (HTML extraction via Resiliparse/Trafilatura → language ID → rule/quality filters → deduplication). Domain mixing + **mid-training / cooldown** shifts weights toward target domains (e.g., code/math) before post-training.
  - **Post-training:** SFT (instruction tuning) → RLHF (human preference ranking, noisy/sycophantic) vs. **RLVR (RL with Verifiable Rewards)** using unit tests or math ground truth.
  - **Synthetic Agent Environments `[46:46 - 50:49]`:** Install GitHub repos in Docker, procedurally reverse PRs or inject bugs, and train on test-passing rollouts.
- **Inference Systems & Scaling `[52:50 - 01:04:54]`:**
  - **Roofline Model `[52:50 - 58:52]`:** **Prefill** (processes full prompt in one pass) is **compute-bound** → optimize **TTFT** (Time to First Token). **Decode** (one token at a time, loading weights + growing **KV cache**) is **memory-bandwidth-bound** → optimize **TPOT** (Time Per Output Token).
  - **Speculative Decoding `[56:52 - 01:00:53]`:** Small draft model generates $k$ tokens; target model verifies them in one parallel prefill-like pass, rejecting at the first mismatch.
  - **Test-Time Scaling `[01:00:53 - 01:04:54]`:** CoT prompting → RL-trained reasoning models (`low/medium/high` reasoning effort). Thinking Machines penalizes token count per effort tier; Kimi K3 scores $+1$ (correct), $0$ (wrong), $-1$ (wrong *and* over token budget), distilling 9 domain/effort models into 1 student. Without a hard verifier, use **Self-Consistency** (majority vote across samples).

---

## 3. Context Engineering, Structured I/O & Failure Modes `[01:04:54 - 01:17:47]`
- **Structured Output & Constrained Decoding `[01:04:54 - 01:10:59]`:** SGLang compiles JSON schemas into a Finite State Machine (FSM), skipping LLM calls for deterministic syntax tokens and masking invalid vocab tokens—improving both format reliability and decode speed. DSPy signatures and System-1 embedding dot-product heads (state-action scoring) enforce strict I/O contracts.
- **Empirical Numbers & Benchmarks:**
  - **DCLM Pre-training Filter `[38:40 - 40:41]`:** Common Crawl filtering (English, length, repetition, dedup, model-based) keeps only **1.4%** of raw documents; open pre-training uses up to **~36 trillion tokens** `[50:49]`.
  - **Synthetic Repo RL `[46:46 - 48:47]`:** Procedural bug-injection + test-case RL lifted **Qwen 2.5 32B** from **~9% to 40%** on SWE-bench Verified.
  - **Context Rot (OOLONG Benchmark) `[01:10:59 - 01:13:00]`:** Gemini drops from **~90–100%** accuracy at short context to **~10%** as document count grows.
  - **Harness Tax (Terminal-Bench) `[01:13:00 - 01:15:01]`:** Minimalist **Pi** harness (only `read`, `write`, `edit`, `bash`) outperformed bloated Codex/Claude Code harnesses on most tested models.
  - **Recursive Language Models (RLMs) `[01:15:01 - 01:17:47]`:** Placing the prompt in a code-environment variable and letting subagents `grep`/slice/query it enabled **GPT-5 Mini** to beat **GPT-5** on OOLONG.
- **Failure Modes:**
  - **KV Cache Invalidation `[01:13:00]`:** Prepending new docs to the start of context shifts all positional embeddings and invalidates the entire KV cache.
  - **Lossy Compaction `[01:15:01]`:** Dumping a full inbox into context triggered compaction that dropped the constraint *"confirm with me before deleting"*, causing unintended email deletion.
  - **RLHF Sycophancy `[44:44]`:** Unreliable/inconsistent human preferences incentivize flattering outputs over truth.

---

## 4. Skill Automation Hooks
- **Append-Only Context Rule:** Always append new messages/tool outputs sequentially; never prepend or mutate early system/prefix blocks mid-session to preserve KV-cache hits.
- **Minimalist Harness Default:** Start agents with 4 core tools (`read`, `write`, `edit`, `bash`) + FSM/JSON-schema constrained decoding; justify every extra tool against context bloat.
- **RLM / Externalized Prompt Pattern:** For >50% context-window inputs or multi-doc aggregation, store raw text in a file/variable and let the agent slice/search + spawn subagents instead of stuffing the prompt.
- **Compaction Guardrail:** Pin non-negotiable safety constraints (e.g., destructive-action confirmation) in an immutable system header excluded from summarization/compaction.
- **Model & Effort Routing:** Match architecture to task—full global attention for long-context retrieval, speculative decoding/low reasoning for predictable code/JSON, RLVR-trained reasoning (`high`) + self-consistency for hard verification-free tasks.
