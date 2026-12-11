# Modern Approaches to Solving Engineering Problems

Senior and staff engineers rarely start by typing code. They approach hard problems using **mental models, architectural patterns, and disciplined constraints** that eliminate entire classes of bugs before implementation begins.

---

## 1. Modern Thinking Frameworks for Problem Solving

### A. Constraint-First Decomposition
Instead of asking *"What tools should I use?"*, ask:
1. **What are the hard invariants?** (e.g., *"A wallet balance can never go negative"*, *"Tenant A must never read Tenant B's vectors"*)
2. **What are the scale & latency bounds?** (e.g., 50 requests/sec vs 50,000; 200ms p95 vs async batch)
3. **What is the cost of being wrong?** (Sending a duplicate notification is annoying; double-charging a card or giving bad medical advice is catastrophic.)
4. **What is the simplest system that satisfies all constraints?**

### B. Premortem & Failure-Mode Design
Before building a feature or system, assume **it failed catastrophically in production 3 months from now** and list the 5 most likely causes:
- Network timeout halfway through a payment + DB write? -> Use **idempotency keys** + **transactional outbox**.
- Upstream API changes JSON schema? -> Add **strict edge validation** + **dead-letter queue**.
- LLM starts hallucinating or provider has an outage? -> Add **eval gates, structured schema checks, fallback model, graceful degradation**.
- Single user spikes traffic and bankrupts your API budget? -> Add **per-tenant rate limits & spend caps**.

### C. Back-of-the-Envelope Capacity Estimation
Always check the physics of your problem in 2 minutes before choosing architecture:
- 1 million rows × 1 KB = **1 GB** (fits easily in RAM on a single cheap server!).
- 100,000 requests/day ≈ **1.15 requests/second** (peak ~5–10 req/s—a single PostgreSQL instance handles thousands of req/s).
- **Rule of thumb:** Know your order of magnitude ($10^3$, $10^6$, $10^9$). Most teams over-engineer for $10^9$ when their business is at $10^4$.

---

## 2. Modern Software Architecture Patterns

### A. Functional Core, Imperative Shell
Separate **pure decision logic** from **messy I/O** (databases, HTTP, LLMs, clocks, randomness):
- **Imperative Shell (thin):** Fetches data from DB/API -> passes plain data structures to the core -> persists the returned decisions/effects.
- **Functional Core (thick):** Pure functions (`input -> output`) with zero side effects.
- **Why it's transformative:** Your hardest business logic, pricing rules, risk scoring, and workflow transitions become 100% deterministic and testable in milliseconds with zero mocks.

### B. Durable Execution (Workflows as Code)
Traditional distributed workflows break down into fragile webs of cron jobs, queues, state columns, and manual retry logic.
- **Modern approach (Temporal, Restate, Inngest, DBOS, Trigger.dev):** Write long-running multi-step processes (onboarding flows, multi-day payment retries, multi-step AI agents, data pipelines) as normal code.
- The runtime checkpoints every completed step automatically: if a server crashes mid-workflow—or pauses for 48 hours waiting for human approval—it resumes from the exact line where it stopped without repeating completed side effects.

### C. The Transactional Outbox Pattern (Reliable Events Without Dual-Write Bugs)
**The classic bug:** Saving an order in PostgreSQL succeeds, then publishing `order.created` to Kafka/RabbitMQ fails—now your system is permanently out of sync.
- **The modern fix:**
  1. Write the domain row (`orders`) AND an event row (`outbox_events`) inside the **same single PostgreSQL ACID transaction**.
  2. A background relay (or Postgres CDC via Debezium) reads unpublished rows from `outbox_events`, delivers them to the broker/webhook, and marks them published.
  3. Consumers stay **idempotent** by tracking processed `event_id`s.

### D. Spec-Driven & Invariant-Driven Engineering
Especially powerful in the era of AI-assisted development:
1. Write a concise **1-page design spec** (problem, data schema, state transitions, invariants, API contract, failure modes).
2. Encode invariants as **types, database constraints, and property-based tests** (e.g., Python `Hypothesis` generates hundreds of edge-case inputs to verify invariants like *"serialize then deserialize always equals original"* or *"sum of splits always equals total"*).
3. Only then implement (by hand or with AI coding tools) against that strict verification harness.

### E. Local-First & Sync-Engine Architectures
For interactive productivity, field-ops, and mobile/offline-capable products (especially crucial in regions with intermittent connectivity):
- Store working state locally (SQLite / IndexedDB) so UI reads and writes happen in **<16ms** with zero loading spinners.
- Sync deltas asynchronously in the background with conflict resolution (CRDTs or server-authoritative mutation logs, e.g., ElectricSQL, PowerSync, Zero, Replicache).

### F. Compound Systems: Deterministic Spine + Probabilistic Edges
The defining software pattern of the AI era:
- **Deterministic Spine:** Auth, permissions, billing, state machines, database transactions, audit logs, and policy enforcement are written in strict, predictable code.
- **Probabilistic Edges:** LLMs and ML models handle messy unstructured inputs (documents, voice, images, natural language intent) and output **validated structured objects** back into the deterministic spine.
- Never let a probabilistic component directly bypass deterministic business invariants.
