# Evaluations & Reliability (Eval-Driven Development)

Without evals, improving an AI system is just "vibes-based debugging"—fixing one prompt breaks three other cases silently.

---

## 1. How to Build an Eval Suite From Day One

1. **Start small (30–100 real examples):** Collect real user inputs, tricky edge cases, adversarial prompts, and historical failures.
2. **Error Analysis First:** Read 50–100 real traces manually, categorize failure modes (e.g., *bad retrieval*, *wrong tool chosen*, *hallucinated citation*, *invalid JSON*), and build targeted evals for the top failure categories.
3. **Layer Three Types of Graders:**
   - **Deterministic Code Checks (Fastest & Cheapest):** Valid JSON schema, required fields present, regex/format checks, latency/token budget, citation IDs actually exist in retrieved docs, exact match for classification.
   - **LLM-as-a-Judge (Scalable Rubric Scoring):** Use a strong model with binary (`PASS`/`FAIL`) rubrics and explicit criteria (e.g., *faithfulness to context*, *completeness*). Calibrate the judge against human labels first!
   - **Human Expert Review (Ground Truth):** Periodically audit a stratified sample of production traces and update the golden dataset.

---

## 2. Core AI Metrics to Track

| Layer | Key Metrics |
| :--- | :--- |
| **Retrieval (RAG)** | Recall@K, MRR / NDCG, context precision (is the right chunk even in the top K?) |
| **Generation Quality** | Faithfulness/groundedness, task completion rate, schema validity, refusal accuracy |
| **UX & Performance** | Time-to-first-token (TTFT), total latency (p50/p95), streaming smoothness |
| **Unit Economics** | Cost per successful task, tokens per request, cache hit rate |
| **Safety** | Prompt injection resistance, PII leakage rate, unauthorized tool-call attempts |

---

## 3. Reducing Latency & Cost in Production

- **Model routing:** Use smaller, faster models for routing, classification, and simple extraction; reserve frontier reasoning models for hard synthesis and planning.
- **Prompt caching:** Keep static system prompts and shared reference documents at the prefix of your prompt to maximize provider prompt-cache hits.
- **Semantic & exact caching:** Cache identical/normalized queries where freshness allows.
- **Streaming:** Stream tokens and progress states to the UI so perceived latency drops dramatically.
- **Parallelize independent calls:** Run retrieval, guardrails, or independent sub-tasks concurrently.
