# Pipelines & Orchestration

A pipeline is only production-ready if it can **fail safely, recover cleanly, and be re-run for any historical date without corrupting data**.

---

## 1. ETL vs. ELT

- **ETL (Extract -> Transform -> Load):** Transform data before loading into the destination. Essential when scrubbing PII/sensitive fields before storage or when destination compute is constrained.
- **ELT (Extract -> Load -> Transform):** Load raw data into storage/warehouse first, then transform in SQL/dbt. Preferred default for analytics because raw history is preserved and transformations can be iterated rapidly.

---

## 2. Non-Negotiable Pipeline Properties

1. **Idempotency:**
   - Re-running a partition (e.g., `2026-12-10`) must yield identical output.
   - Pattern: `DELETE` + `INSERT` by partition key, `MERGE` / `UPSERT` on deterministic primary keys, or atomic table/partition swap (Write-Audit-Publish).
2. **Incremental Processing:**
   - Avoid full-table reloads as data grows. Track high-water marks (`updated_at`, cursor IDs, or CDC logs) with a small lookback window to catch late-arriving data.
3. **Backfillability:**
   - Parameterize pipelines by logical execution window (`start_date`, `end_date`), never hardcode `NOW()` or `CURRENT_DATE` inside business logic.
4. **Write–Audit–Publish (WAP):**
   - Write new data to a staging table/branch -> run automated data quality checks -> atomically swap/publish to production only if all checks pass.

---

## 3. Batch vs. Streaming

- **Start with Batch** (hourly/daily/every 15 min) unless the business genuinely requires sub-minute latency. Batch is simpler, cheaper, and easier to debug and backfill.
- **Use Streaming** (Kafka / Redpanda / PubSub / Postgres CDC via Debezium) for real-time fraud detection, live inventory, instant user notifications, or high-throughput event ingestion.
- **Streaming pitfalls to plan for:** out-of-order events, duplicate delivery (design for *at-least-once* + idempotent consumers), schema evolution (Schema Registry), and dead-letter queues.

---

## 4. Recommended Pragmatic Data Stack

| Layer | Lightweight / Indie Scale | Growth / Team Scale |
| :--- | :--- | :--- |
| **Ingestion** | Python + `dlt` (data load tool) | `dlt`, Airbyte, Debezium CDC |
| **Storage & Compute** | PostgreSQL + DuckDB + S3/R2 Parquet | Snowflake / BigQuery / ClickHouse / Iceberg |
| **Transformation** | `dbt-core` (SQL) | `dbt-core` + SQLMesh |
| **Orchestration** | Dagster / Prefect / GitHub Actions cron | Dagster / Apache Airflow |
| **BI / Visualization** | Metabase / Evidence / Superset | Metabase / Lightdash / Looker |
