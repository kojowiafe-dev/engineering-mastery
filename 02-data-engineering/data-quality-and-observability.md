# Data Quality & Observability

Silent data corruption is worse than a crashed pipeline—users make wrong decisions and AI models learn wrong patterns without anyone noticing.

---

## 1. The Five Pillars of Data Observability

1. **Freshness:** Did the table update on schedule? Is the latest timestamp within SLA?
2. **Volume:** Did row counts suddenly drop to zero or spike 10x?
3. **Schema:** Did an upstream API or engineering change rename, drop, or change the type of a column?
4. **Distribution:** Did null rates, unique ratios, or key metric averages shift unexpectedly?
5. **Lineage:** If table `X` breaks, which downstream tables, dashboards, and AI/ML models are impacted?

---

## 2. Automated Data Tests (Implement on Every Core Table)

Using `dbt tests`, `Great Expectations`, `Soda`, or `Pandera` / `Pydantic`:

- **Primary key integrity:** `unique` and `not_null` on every table's grain key.
- **Referential integrity:** Every foreign key in a fact table exists in its dimension table.
- **Accepted values & ranges:** E.g., `status IN ('pending', 'paid', 'refunded')`, `amount_cents >= 0`, `timestamp <= NOW()`.
- **Business invariant checks:** E.g., `gross_revenue - discounts == net_revenue`; sum of daily rollups matches raw transaction totals.

---

## 3. Data Contracts

A **data contract** is an explicit, versioned agreement between a data producer (e.g., backend service) and consumers (analytics, ML, AI):

- Defined schema (field names, types, nullability, semantics)
- Ownership (who gets paged when it breaks)
- SLA (freshness & availability targets)
- Evolution rules (additive changes allowed; breaking changes require a new version and deprecation window)

**Practical tip:** Enforce contracts in CI so backend PRs cannot silently break downstream data tables or ML features.
