# 02 — Data Engineering

Data engineering builds the reliable arteries that move, clean, model, and serve data for analytics, products, and AI/ML systems. **Garbage data guarantees garbage analytics and garbage AI.**

## Guides in This Section

1. [Data Modeling & Storage](./data-modeling-and-storage.md) — OLTP vs OLAP, dimensional modeling, Medallion architecture, and open table formats.
2. [Pipelines & Orchestration](./pipelines-and-orchestration.md) — Idempotency, incremental loads, backfills, dbt, orchestration, and streaming basics.
3. [Data Quality & Observability](./data-quality-and-observability.md) — Data contracts, automated tests, freshness/volume monitors, and lineage.
4. [Modern Data Engineering Techniques](./modern-data-patterns.md) — Log-based CDC, zero-copy Iceberg branching, DuckDB/Polars single-node scale, semantic layers, and multimodal AI data pipelines.

## Core Mental Model of a Modern Data Platform

```text
Sources (App DBs, APIs, Events, Files)
   │
   ▼  [1. Ingestion / Extract & Load]  (dlt, Airbyte, Kafka, custom Python)
Raw / Bronze Layer (Immutable, append-only, exact copy of source)
   │
   ▼  [2. Cleaning & Conforming]       (SQL / dbt / DuckDB / Spark)
Staging / Silver Layer (Typed, deduplicated, validated, joined)
   │
   ▼  [3. Business Modeling]           (Dimensional star schemas / feature tables)
Marts / Gold Layer (Clean metrics, BI dashboards, ML features, RAG indices)
```

## Golden Rules of Data Engineering

1. **Preserve raw data:** Never destroy source records during ingestion; transformations should always be replayable from raw.
2. **Design every pipeline to be idempotent:** Running Tuesday's pipeline twice must produce the exact same result as running it once.
3. **Treat SQL and data pipelines like production software:** Version control, code review, automated tests, CI/CD, and alerting.
4. **Right-size your compute:** Don't reach for Spark when PostgreSQL or DuckDB processes your dataset in 2 seconds on one machine.
