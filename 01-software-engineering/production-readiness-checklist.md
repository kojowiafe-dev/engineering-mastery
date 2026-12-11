# Production Readiness Checklist

Run through this checklist before shipping any real service or customer-facing product.

---

## 1. Security & Access Control
- [ ] All secrets live in a secret manager / environment variables (never committed to Git).
- [ ] Authentication and **authorization** (object-level access checks / RLS) verified on every endpoint.
- [ ] Passwords hashed with Argon2id or bcrypt; sessions/tokens have expiry and revocation strategy.
- [ ] HTTPS enforced everywhere; CORS restricted to known origins.
- [ ] Rate limiting enabled on auth, webhooks, and expensive endpoints (especially AI/LLM routes).
- [ ] SQL queries parameterized; user-supplied HTML/markdown sanitized; file uploads restricted by size and MIME type.

## 2. Reliability & Data Safety
- [ ] Automated daily database backups enabled **and restore tested at least once**.
- [ ] Database migrations are versioned, automated, and safe to run without downtime.
- [ ] Explicit timeouts configured on all external API, DB, and cache calls.
- [ ] Background jobs are idempotent and route exhausted failures to a dead-letter queue.
- [ ] Health check endpoints implemented (`/healthz` liveness and `/readyz` dependency check).

## 3. Observability (Logs, Metrics, Traces, Alerts)
- [ ] Structured JSON logging with correlation/request IDs (and zero PII/secrets in logs).
- [ ] Error tracking configured (e.g., Sentry) with release version tags.
- [ ] Key Golden Signals tracked: **Latency (p50/p95/p99), Traffic, Error rate, Saturation (CPU/RAM/DB connections)**.
- [ ] Actionable alerts configured for high 5xx rates, DB disk/connection exhaustion, and failed background/data jobs.

## 4. Deployment & Operations
- [ ] One-command reproducible build and deploy via CI/CD.
- [ ] Fast, documented rollback procedure tested before launch.
- [ ] Environment parity: dev, staging, and prod use consistent runtime versions and containers.
- [ ] Cost alerts / spending caps configured on cloud provider and AI API accounts.
