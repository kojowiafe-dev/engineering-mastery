# 03 — AI Engineering

AI Engineering is **software engineering + data engineering + statistical evaluation** applied to foundation models and machine learning. Demos take an afternoon; reliable, safe, cost-effective AI products require disciplined engineering.

## Guides in This Section

1. [LLM & Agent Patterns](./llm-and-agent-patterns.md) — Context engineering, structured outputs, production RAG, bounded agents, and guardrails.
2. [Embedding AI Into Infrastructure & Data Pipelines](./embedding-ai-in-infrastructure-and-pipelines.md) — Unstructured-to-structured ETL, AI gateways, event-driven vector sync, AIOps triage, and hybrid edge/cloud inference.
3. [Evaluations & Reliability](./evaluations-and-reliability.md) — Eval-driven development, golden datasets, hallucination mitigation, and latency/cost optimization.
4. [MLOps & Deployment](./mlops-and-deployment.md) — Choosing classical ML vs prompting vs RAG vs fine-tuning, tracing, versioning, and production serving.

## Core Principles of Production AI

1. **Don't use an LLM where deterministic code or classical ML is better.** If a regex, SQL query, or gradient-boosted tree solves the task faster, cheaper, and with 99.9% reliability, use it.
2. **Evals are your unit tests.** Never change a prompt, chunking strategy, or model without measuring its effect on a representative evaluation set.
3. **Context is king.** Most "model quality" failures are actually missing, noisy, or poorly formatted context.
4. **Design for failure and human oversight.** Probabilistic outputs will eventually make mistakes—design UX, confidence thresholds, citations, and reversible actions around that reality.
