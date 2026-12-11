# Data Modeling & Storage

Good data modeling makes queries simple, fast, and unambiguous—preventing "two dashboards showing different revenue numbers."

---

## 1. OLTP vs. OLAP

| Dimension | OLTP (Transactional) | OLAP (Analytical) |
| :--- | :--- | :--- |
| **Purpose** | Power live application features | Analytics, reporting, ML features, forecasting |
| **Workload** | Many small reads/writes by primary key | Large scans, aggregations, joins across millions of rows |
| **Storage Layout** | Row-oriented (PostgreSQL, MySQL) | Column-oriented (Parquet, DuckDB, BigQuery, Snowflake, ClickHouse) |
| **Schema Style** | Normalized (3NF) to prevent write anomalies | Dimensional (Star Schema) or wide denormalized tables |

**Rule of thumb:** Never run heavy analytical queries directly against your production OLTP primary database. Use a read replica or replicate data into an analytical store.

---

## 2. Dimensional Modeling (Kimball Star Schema)

The cleanest way to expose data to humans, dashboards, and AI text-to-SQL systems:

- **Fact Tables (`fct_*`):** Business events or measurements at an explicit **grain** (e.g., `fct_orders` = one row per order; `fct_order_items` = one row per line item). Contain numeric measures and foreign keys to dimensions.
- **Dimension Tables (`dim_*`):** Descriptive context (`dim_customers`, `dim_products`, `dim_date`).
- **Always declare the grain:** Every model's documentation should state in one sentence what a single row represents.

### Slowly Changing Dimensions (SCD)
- **SCD Type 1:** Overwrite the old value (e.g., fixing a typo in a customer email).
- **SCD Type 2:** Keep full history with `valid_from`, `valid_to`, and `is_current` columns (e.g., tracking a customer's subscription tier over time so historical revenue reports stay accurate).

---

## 3. Medallion Architecture (Bronze / Silver / Gold)

- **Bronze (Raw):** Exact append-only landing zone with ingestion metadata (`_ingested_at`, `_source`, `_batch_id`). No business logic.
- **Silver (Cleaned / Staging):** Standardized naming (`snake_case`), parsed timestamps (always UTC), deduplicated records, validated types.
- **Gold (Marts / Serving):** Business-ready fact/dimension tables, metric aggregations, ML feature tables, and vector-ready document corpora.

---

## 4. Modern Storage Formats

- **Parquet:** Columnar, compressed, schema-aware file format—standard for analytical storage.
- **Open Table Formats (Apache Iceberg / Delta Lake):** Bring ACID transactions, time-travel queries, schema evolution, and partitioning on top of Parquet files in object storage (S3/R2/GCS).
- **DuckDB:** In-process analytical SQL engine that queries Parquet, CSV, JSON, Postgres, and Iceberg at lightning speed—ideal for local dev, solo founders, and medium-scale production workloads (up to hundreds of GBs).
