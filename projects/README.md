# Projects Lab

Theory fades fast without real code in production. Every project in this folder should be built to **production standards**: version-controlled, tested, documented with ADRs, containerized, and designed around a real user problem.

---

## Project Standards (Non-Negotiable for Every Build)

Every subfolder inside `projects/<project-name>/` should include:
- `README.md` — Problem statement, architecture diagram, setup instructions, and trade-offs.
- `docs/adr/` — At least 1–2 Architecture Decision Records using [adr-template.md](../04-tools-and-practices/adr-template.md).
- Automated tests (`unit` + `integration`) + linter/type-checker configured.
- Reproducible setup (`Dockerfile` / `docker-compose.yml` + `.env.example`).
- Passing verification against the [Production Readiness Checklist](../01-software-engineering/production-readiness-checklist.md).

---

## Progressive Capstone Tracks (Pick One to Start!)

### Track 1 — Production Software Service (SWE Core)
**Idea:** *Multi-Tenant Invoice & Expense Tracker API (or Healthcare Appointment & Reminder Service)*
- **Skills practiced:** Modular monolith architecture, PostgreSQL schema & migrations, JWT/session auth + tenant isolation, idempotent payment/webhook handling, background reminder worker, integration tests, structured logging, Docker + CI.
- **Human/business value:** Small businesses and clinics lose revenue every week to missed follow-ups and messy manual billing.

### Track 2 — End-to-End Data Platform (Data Engineering Core)
**Idea:** *Public Market / Agriculture / Energy Open-Data Intelligence Pipeline*
- **Skills practiced:** Idempotent incremental ingestion (`dlt` / Python), Bronze/Silver/Gold modeling in DuckDB/PostgreSQL + `dbt`, data quality tests (freshness, uniqueness, invariants), orchestration with Dagster/Prefect, backfill support, live analytics dashboard.
- **Human/business value:** Transparent price, supply, or weather intelligence empowers small merchants, farmers, and local operators.

### Track 3 — Production AI Application (AI + Data + SWE Combined)
**Idea:** *Domain-Specific Knowledge & Operations Copilot (e.g., Agricultural Extension, Legal/Compliance Docs, or Clinic Triage Support)*
- **Skills practiced:** Document ingestion pipeline, hybrid search (BM25 + `pgvector`) with strict tenant ACLs, structured outputs, inline verifiable citations, automated **eval suite** (30–50 golden Q&A test cases + deterministic & LLM-judge graders), latency/cost tracing per request, streaming UI.
- **Human/business value:** Puts expert-level guidance and document synthesis into the hands of underserved teams at low cost.

### Track 4 — Venture MVP (Full Founder Loop)
**Idea:** *Your Own Validated Problem*
- **Process:** Follow [Problem-to-Product Playbook](../05-product-and-business/problem-to-product-playbook.md) — run 10–20 discovery interviews -> validate demand -> write a 1-page spec -> ship a narrow, rock-solid v1 in 3 weeks -> onboard your first real users.

---

## Active Projects

*(Add each project here as you create it)*

| Project | Track | Status | Tech Stack | Problem Solved |
| :--- | :--- | :--- | :--- | :--- |
| *(Ready for Project #1!)* | — | Planned | — | — |
