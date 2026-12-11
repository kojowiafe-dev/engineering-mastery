# 01 — Software Engineering

Production software engineering is the discipline of writing code that is **correct, readable, resilient under failure, secure, and easy to change six months later**.

## Guides in This Section

1. [Clean Code & Architecture](./clean-code-and-architecture.md) — Modularity, boundaries, error handling, and code review standards.
2. [Testing & Quality Engineering](./testing-and-quality.md) — Practical testing strategies, CI quality gates, and preventing regressions.
3. [System Design & Scalability](./system-design-and-scalability.md) — APIs, databases, caching, asynchronous processing, and reliability patterns.
4. [Algorithms & Data Structures in Real Systems](./algorithms-in-real-systems.md) — How B+ trees, LSM-trees, Bloom filters, HyperLogLog, rate limiters, HNSW, DAGs, and CRDTs power production systems.
5. [Modern Problem-Solving Approaches](./modern-problem-solving-approaches.md) — Functional core/imperative shell, durable execution, transactional outbox, local-first sync, premortems, and deterministic-spine + AI-edge systems.
6. [Production Readiness Checklist](./production-readiness-checklist.md) — Pre-launch verification for security, observability, backups, and deployment.

## Habits of Production-Grade Engineers

- **Readability beats cleverness:** Code is read 10x more often than it is written.
- **Make invalid states unrepresentable:** Use strong types, schemas, enums, and database constraints (`NOT NULL`, `UNIQUE`, `CHECK`, foreign keys).
- **Fail loudly and explicitly:** Never silently swallow exceptions. Return clear domain errors and log rich structured context.
- **Automate repetitive checks:** Formatting, linting, type checking, and tests should run automatically before merge.
- **Design for observability:** If you can't answer "why is it slow or failing right now?" from logs/metrics/traces, it isn't production-ready.
