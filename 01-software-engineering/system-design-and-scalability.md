# System Design & Scalability

Good system design starts simple, identifies real bottlenecks with data, and applies proven patterns only when needed.

---

## 1. Core Architectural Building Blocks

| Component | When to Use It | Key Engineering Concerns |
| :--- | :--- | :--- |
| **PostgreSQL (Primary DB)** | Default datastore for almost every app (relational, JSONB, full-text, `pgvector`) | Indexing, connection pooling (PgBouncer), transactions, zero-downtime migrations |
| **Cache (Redis / Valkey)** | High read-to-write ratio, rate limiting, session/token state, hot computations | Cache invalidation, TTLs, thundering herd protection, never treat cache as source of truth |
| **Message Queue / Job Worker** | Slow or flaky work (emails, webhooks, AI inference, document ingestion, billing sync) | Idempotent consumers, retries, dead-letter queues (DLQ), visibility timeouts |
| **Object Storage (S3 / R2)** | User uploads, images, PDFs, raw data lakes, backups | Presigned URLs, lifecycle rules, content-type validation, never store large blobs in DB |
| **CDN & Edge** | Static assets, public API responses, TLS termination, DDoS protection | Cache-Control headers, cache key hygiene |

---

## 2. API Design Best Practices

- **Predictable resource design:** Clear nouns, consistent status codes (`200`, `201`, `400`, `401`, `403`, `404`, `409`, `422`, `429`, `500`), and consistent error JSON envelopes.
- **Idempotency keys:** Support `Idempotency-Key` headers on state-mutating endpoints (especially payments, orders, and webhooks) so client retries never double-charge or duplicate records.
- **Pagination from day one:** Never return unbounded lists. Prefer **cursor-based pagination** over `OFFSET` for large or rapidly changing datasets.
- **Rate limiting:** Protect authentication, AI endpoints, and public routes with per-IP and per-user rate limits.
- **Backward compatibility:** Add new optional fields; avoid renaming or removing fields without versioning or deprecation windows.

---

## 3. Database & Query Reliability

- **Prevent N+1 queries:** Fetch related rows with joins or batched `IN` queries, not loops of queries.
- **Index intentionally:** Index foreign keys, frequent `WHERE` / `ORDER BY` predicates, and composite filters—verify with `EXPLAIN (ANALYZE, BUFFERS)`.
- **Keep transactions short:** Never hold a database transaction open while making an external HTTP or LLM API call.
- **Zero-downtime migrations (Expand-and-Contract):**
  1. *Expand:* Add new nullable column/table; deploy code that writes to both old and new.
  2. *Backfill:* Populate historical data in controlled batches.
  3. *Switch:* Read from new column; stop writing to old.
  4. *Contract:* Drop old column in a later release.

---

## 4. Resilience Patterns

- **Timeouts** on every outbound call.
- **Circuit breakers** when a downstream dependency is failing repeatedly.
- **Bulkheads** to isolate heavy workloads (e.g., background AI workers don't exhaust the API's DB connection pool).
- **Graceful shutdown:** Handle `SIGTERM` by stopping new traffic, finishing in-flight requests/jobs, and closing DB pools cleanly.
