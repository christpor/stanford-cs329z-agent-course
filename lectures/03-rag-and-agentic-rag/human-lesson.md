# Stanford CS329Z — Lecture 3: RAG and Agentic RAG
- **Source:** [psLc-46GqY0](https://www.youtube.com/watch?v=psLc-46GqY0) | **Instructor:** Diyi Yang
- **Transcript:** [./transcript.md](./transcript.md) (10,807 words)


## Visual TL;DR

![L03 Visual TL;DR](./visual-tldr.jpg)

```mermaid
flowchart LR
    Q["Query Rewrite"] --> H["Hybrid BM25 + Dense"]
    H --> R["Rerank Top-K"]
    R --> V{"Evidence Enough?"}
    V -->|No| Q
    V -->|Yes| C["Cited Answer"]
```
---

## 1. Core Thesis & Mental Models `[06:15 - 20:23]`
- **Just-in-Time Evidence Principle `[06:15 - 10:17]`:** Don't force weights to memorize volatile/private facts. Retrieve relevant evidence at query time so you **update the index, not the weights**, and gain **verifiable citations**.
- **Classic Retriever-Reader → RAG `[08:15 - 18:20]`:**
  - Retriever narrows millions of docs $D$ to top-$K$ passages ($K \approx 10\text{–}100$); Reader extracts the answer.
  - **Original RAG (End-to-End):** Query encoder $q(x)$ + MIPS over a **frozen** document index (non-parametric) + sequence generator $p_\theta$ (parametric). Two marginalization variants: **RAG-Sequence** (one passage per whole answer) vs. **RAG-Token** (re-weights passages per generated token).
- **RAG Evolution `[18:20 - 20:23]`:**
  - **Naive RAG:** Index → Retrieve → Generate.
  - **Advanced RAG:** Pre-retrieval (query routing/expansion) + Post-retrieval (reranking, summarization, fusion).
  - **Modular RAG:** Composable modules (search, route, rewrite, rerank, memory, fusion) wired into iterative loops.

---

## 2. Architectures, Algorithms & Tradeoffs `[22:24 - 01:15:11]`
- **Chunking & Indexing `[24:26 - 44:40]`:**
  - **Fixed-size:** 100–500 tokens with **10–20% overlap** (too small = missing context; too large = topic averaging). Alternatives: semantic/heading splits, metadata-enriched, LLM-dynamic breakpoints.
  - **Contextual Retrieval (Anthropic) `[28:28 - 34:34]`:** Prepend a 50–100 token LLM-generated document-situating summary to each chunk, then index in **both** dense embeddings (semantics) and **BM25** (exact IDs/numbers). *Tradeoff:* High upfront LLM indexing cost.
  - **Late Chunking `[34:34 - 36:35]`:** Pass the entire document through a long-context embedding model *first*, then segment token embeddings—giving small chunks document-level semantics.
  - **Hierarchical & Graph Indexing `[36:35 - 42:39]`:** **RAPTOR** embeds → clusters → summarizes bottom-up into a tree for multi-level queries; **GraphRAG** extracts entities/relations, runs community detection, and merges partial cluster answers for corpus-wide synthesis. *Tradeoff:* Higher indexing/query cost; commercial QA often prefers fast flat chunks.
- **Vector Search (ANN) `[44:40 - 48:45]`:** Exact search is $O(Nd)$ per query. **ANN** trades slight recall for speed via **IVF** (cluster probing), **Quantization** (compressed vectors), or **HNSW** (layered proximity graph searched top-down in $O(\log N)$ hops).
- **Sparse vs. Dense vs. Late-Interaction Retrievers `[48:45 - 01:09:06]`:**
  - **BM25:** Unsupervised TF-IDF with IDF sign flip at 50% doc frequency and $k_1$ term-frequency saturation (small $k_1 \approx 0.5$ acts near-binary; large $k_1 \approx 5$ rewards repeats). Unbeatable on exact codes/IDs, misses paraphrases.
  - **DPR (Bi-encoder):** Separate offline passage BERT + online query BERT trained with contrastive loss using in-batch negatives + **BM25 hard negatives**. Fast online dot-product, but compresses each passage into 1 vector.
  - **Cross-Encoder:** Concatenates query + passage for full cross-attention. Highest accuracy, but **cannot precompute** doc embeddings online.
  - **ColBERT (Late Interaction) `[01:03:01 - 01:07:05]`:** Precomputes **one vector per document token** offline, then computes **MaxSim** (sum of max token-token similarities) at query time—bridging bi-encoder speed and cross-encoder precision.
  - **Hybrid Search `[58:55 - 01:03:01]`:** Combine BM25 + dense rankings via **Reciprocal Rank Fusion (RRF)** (merges rank positions, avoiding uncalibrated raw score scales and needing no per-corpus tuning).
- **Agentic RAG `[01:09:06 - 01:15:11]`:** Makes retrieval an agent action (decide *whether* to retrieve, *what* query to issue, *when* to stop):
  - **Self-RAG:** Trains generator with special reflection tokens (`retrieve`, `relevant`, `supported`) to retrieve on demand and critique parallel passage generations.
  - **CRAG (Corrective RAG):** Plug-and-play lightweight evaluator between retriever and generator grades docs (`correct` → refine; `incorrect` → discard, rewrite query, web search; `ambiguous` → both).
  - **Search-R1:** Uses PPO/GRPO RL with outcome-only rewards so the policy learns multi-step `think → search → read → refine` trajectories without hand-coded workflows.

---

## 3. Empirical Numbers, Benchmarks & Failure Modes `[32:33 - 01:16:26]`
- **Evaluation Metrics `[54:51 - 58:55]`:** `Hit@k`, `Failed@k` (failure rate in top-$k$), `Recall@k`, `MRR` (reciprocal rank of first relevant hit), `NDCG@k` (rank-discounted relevance normalized by ideal DCG).
- **Empirical Numbers Directly Reported:**
  - **Contextual Retrieval (`Failed@20`) `[32:33 - 34:34]`:** Contextual embeddings cut retrieval failure rate from **5.7% → 3.7%**; **Contextual Embeddings + BM25 hybrid** drops it from **5% → 2.9%**.
  - **DPR Data Efficiency `[58:55 - 01:00:59]`:** Outperforms BM25 on **4 out of 5** datasets; just **1,000–2,000 annotated pairs** beats end-to-end pre-trained REALM.
  - **Late Chunking `[34:34 - 36:35]`:** Gains are largest when chunk size is small.
- **3-Layer Failure Modes `[01:15:11 - 01:16:26]`:**
  1. **Retrieval Side:** Missing evidence, stale offline embeddings, **permission leaks** (surfacing unauthorized docs).
  2. **Reader Side:** Lost in the middle, distraction by similar-but-irrelevant chunks, **conflicting evidence** across sources.
  3. **Loop Side:** Compounding errors from bad initial queries, **prompt injection** hidden in retrieved documents.

---

## 4. Skill Automation Hooks
- **Default Hybrid Pipeline:** Index chunks (100–500 tokens, 10–20% overlap) into **both** dense vectors + BM25, and fuse with **RRF** before feeding the generator.
- **Prepend Context on Ambiguous Corpora:** For entity-heavy/financial/code docs where pronouns or headers vanish in chunks, run a cheap LLM pass to prepend 50–100 situating tokens (or use late chunking) before embedding.
- **Add a CRAG Gate Before Generation:** Insert a lightweight relevance grader between retriever and generator; if confidence is low, trigger query rewrite + fallback search instead of generating on garbage context.
- **Enforce Access Control at Retrieval:** Filter vector/BM25 queries by caller permissions *before* chunks enter the LLM context to prevent permission leaks, and treat retrieved text as untrusted data (prompt-injection defense).
- **Match Index Structure to Query Scope:** Use flat hybrid chunks for factoid lookup, RAPTOR trees for single-doc thematic synthesis, and GraphRAG only for cross-corpus global questions.
