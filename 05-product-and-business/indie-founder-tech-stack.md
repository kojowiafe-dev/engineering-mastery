# Indie Founder Tech Stack (Pragmatic & Production-Ready)

Optimize for **shipping speed, operational simplicity, low fixed cost, and smooth scaling to your first 100,000+ users**.

---

## Recommended Default Stack

| Layer | Pragmatic Choice | Why It Wins |
| :--- | :--- | :--- |
| **Backend & AI/Data API** | **Python (FastAPI + Pydantic)** or **TypeScript (Next.js / Hono)** | FastAPI gives native access to the entire Python Data/AI ecosystem; TypeScript gives end-to-end full-stack type safety. |
| **Frontend** | **TypeScript + Next.js / React + Tailwind CSS** | Huge ecosystem, fast UI iteration, easy hiring later. |
| **Primary Database** | **PostgreSQL** (Supabase / Neon / managed RDS) | Covers relational data, JSONB, full-text search, Row-Level Security, and `pgvector` in **one** database. |
| **Analytics & Heavy Data** | **DuckDB + Object Storage (S3 / Cloudflare R2)** | Zero idle cost, blazing fast SQL over Parquet files. |
| **Background Jobs / Queues** | **Postgres-backed queues** (e.g., pg-boss / Graphile / Celery + Redis / Trigger.dev) | Avoid heavy broker ops early; isolate long-running AI/data tasks. |
| **Hosting & Deployment** | **Fly.io / Railway / Render / Vercel** (containers + managed DB) | Git-push deploys, zero Kubernetes maintenance, predictable pricing. |
| **Payments & Billing** | **Stripe / Paystack / Lemon Squeezy** (region-dependent) | Never build custom billing/tax logic from scratch. |
| **Observability** | **Sentry** (errors) + **PostHog** (product analytics) + **Langfuse** (AI traces) | Generous free tiers, instant visibility into bugs, funnels, and LLM spend. |

---

## Architectural Guardrails for Lean Founders

1. **One database until proven otherwise:** Postgres can handle relational data, search, vectors, and moderate queues well past $1M ARR when properly indexed.
2. **Automate billing and backups before scaling marketing:** Losing customer data or mis-billing breaks trust permanently.
3. **Track AI margins per customer:** Log every LLM call's token cost by `tenant_id` from day one so power users never silently make your product unprofitable.
4. **Keep vendor lock-in low at the data layer:** Standard SQL, Docker containers, S3-compatible object storage, and clean repository adapters let you migrate clouds anytime.
