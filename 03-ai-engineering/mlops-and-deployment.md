# MLOps & Deployment

Shipping ML and AI reliably means managing **code + data + prompts + model weights + evaluation results** as a single reproducible system.

---

## 1. Decision Matrix: Choosing the Right AI Technique

| Approach | Best For | Avoid When |
| :--- | :--- | :--- |
| **Classical ML (XGBoost, LightGBM, Logistic Regression)** | Tabular prediction (churn, pricing, fraud, demand forecasting) | Unstructured language/vision reasoning |
| **Prompting + Structured Outputs** | Fast iteration, general reasoning, extraction, summarization | Ultra-high-volume low-margin tasks where a small fine-tuned model is 20x cheaper |
| **RAG** | Knowledge that changes frequently, private customer data, verifiable citations | Teaching a fundamentally new output style or narrow domain syntax |
| **Fine-Tuning (LoRA / SFT / Distillation)** | Consistent style/format, lower latency/cost by distilling a large model into a small one, specialized domain behavior | Injecting rapidly changing facts (use RAG instead) |

**Rule of progression:** `Prompting -> RAG + Better Evals -> Model Routing -> Fine-tuning` (only after proving the product value and collecting clean training data).

---

## 2. Production AI Observability (Tracing)

Every production AI request should emit a structured trace recording:

- `trace_id`, `user_id` / `tenant_id`, `prompt_version`, `model_name`
- Retrieved document IDs & similarity scores
- Every LLM call (inputs, outputs, latency, input/output/cached tokens, USD cost)
- Every tool invocation (args, result status, duration)
- User feedback signal (thumbs up/down, copy, edit distance, task abandoned)

Tools to know: **OpenTelemetry**, **Langfuse** (open-source), **Braintrust**, **Arize Phoenix**, **MLflow** (classical ML).

---

## 3. Safe Rollout Practices

- **Shadow mode:** Run a new prompt/model in the background on live traffic without showing outputs to users, and compare against baseline.
- **Canary / A/B rollout:** Route 5% -> 25% -> 100% of traffic while monitoring eval metrics, latency, cost, and user feedback.
- **Provider fallback:** Wrap LLM clients behind a clean interface with timeouts, circuit breakers, and fallback model configuration for provider outages.
- **Data flywheel:** Turn thumb-down traces and user edits (with proper privacy consent) into next week's regression test cases.
