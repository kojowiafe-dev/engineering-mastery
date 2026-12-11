# Engineering & Founder Mastery Roadmap

This roadmap moves in **four progressive phases**. Do not wait to finish Phase 1 before building real things—each phase includes concrete shipping milestones.

---

## Phase 1: Solid Software Engineering Foundations
**Goal:** Write clean, well-tested, maintainable code and ship reliable backend/full-stack services.

- [ ] Master Git workflows (atomic commits, rebasing, clean PRs, bisecting bugs)
- [ ] Write modular, strongly typed code (Python with type hints / Pydantic, or TypeScript)
- [ ] Practice automated testing: unit, integration, and API contract tests
- [ ] Containerize applications cleanly with Docker & Docker Compose
- [ ] Set up CI/CD (linting, type-checking, tests, automated builds on every push)
- [ ] Master relational database fundamentals (PostgreSQL, indexing, transactions, migrations)
- **Milestone:** Ship a production-ready REST/GraphQL API with auth, database migrations, tests, structured logging, and CI/CD.

*Guides:* [Software Engineering](./01-software-engineering/README.md) · [Developer Workflow](./04-tools-and-practices/developer-workflow.md)

---

## Phase 2: Production Data Engineering
**Goal:** Design reliable data systems that turn messy real-world data into trustworthy insights and ML/AI inputs.

- [ ] Master advanced SQL (CTEs, window functions, query plans with `EXPLAIN ANALYZE`)
- [ ] Understand OLTP vs OLAP and dimensional modeling (star schemas, slowly changing dimensions)
- [ ] Build idempotent, incremental ETL/ELT pipelines with backfill support
- [ ] Orchestrate workflows with modern schedulers (Dagster / Airflow / Prefect) and transform with dbt
- [ ] Enforce data quality (schema validation, freshness, row-count anomalies, data contracts)
- [ ] Understand columnar formats (Parquet) and open table formats (Iceberg / Delta)
- **Milestone:** Build an end-to-end automated data pipeline that ingests external API/event data, validates quality, transforms into analytics models, and serves a live dashboard or API.

*Guides:* [Data Engineering](./02-data-engineering/README.md)

---

## Phase 3: Production AI Engineering
**Goal:** Build dependable, evaluated, cost-effective AI systems—not fragile demos.

- [ ] Master structured outputs, tool calling, and context engineering
- [ ] Build production RAG pipelines (chunking, hybrid search: BM25 + vector, reranking, citations)
- [ ] Adopt **Eval-Driven Development**: golden datasets, automated graders, regression suites
- [ ] Design bounded agent workflows with human-in-the-loop, retries, timeouts, and guardrails
- [ ] Monitor AI in production: latency, token cost per task, failure modes, and user feedback loops
- [ ] Understand classical ML fundamentals (tabular models, embeddings, fine-tuning vs prompting trade-offs)
- **Milestone:** Ship a domain-specific AI application with an automated evaluation suite, observability tracing, cost guardrails, and sub-3s perceived latency.

*Guides:* [AI Engineering](./03-ai-engineering/README.md)

---

## Phase 4: Systems Scale, Product & Business
**Goal:** Turn technical mastery into products that solve real human problems and generate sustainable revenue.

- [ ] Conduct 20+ structured problem-discovery interviews before writing product code
- [ ] Scope and ship an MVP in 2–4 weeks using pragmatic architecture
- [ ] Instrument product analytics, billing/payments, onboarding, and error tracking
- [ ] Apply system design patterns as real bottlenecks emerge (caching, async queues, rate limiting, read replicas)
- [ ] Run disciplined weekly iteration cycles driven by user retention and revenue metrics
- **Milestone:** Launch a live micro-SaaS or data/AI product with real paying users, SLA-level reliability, and a repeatable acquisition channel.

*Guides:* [Product & Business](./05-product-and-business/README.md) · [Projects Lab](./projects/README.md)
