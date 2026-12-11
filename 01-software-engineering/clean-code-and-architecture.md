# Clean Code & Architecture

## 1. Core Design Principles

- **Cohesion & Loose Coupling:** Group things that change together; separate things that change for different reasons.
- **Single Responsibility (Practical View):** A module or function should have one clear job and one reason to change.
- **Dependency Inversion at Boundaries:** Keep core business logic independent of external frameworks, databases, and third-party APIs so it is trivial to test and evolve.
- **Explicit Over Implicit:** Prefer explicit arguments, explicit return types, and explicit state transitions over hidden globals or magic side effects.
- **Rule of Three Before Abstracting:** Duplication is far cheaper than the wrong abstraction. Wait until you see a pattern three times before building a generic framework around it.

---

## 2. Recommended Application Structure (Modular Monolith)

Start almost every product as a **well-structured modular monolith**, not microservices.

```text
src/
├── api/            # HTTP routes, request/response schemas, auth middleware
├── domain/         # Pure business rules, entities, value objects, domain errors
├── services/       # Use cases / application orchestration
├── repositories/   # Database queries & external API adapters
├── workers/        # Background jobs & async consumers
└── config/         # Typed environment configuration & startup wiring
```

**Why this works:**
- Business rules stay clean and fast to unit test.
- Swapping a payment provider, LLM client, or database query stays localized to `repositories/`.
- If one module genuinely needs independent scaling years later, its boundary is already clean.

---

## 3. Error Handling & Resilience Rules

1. **Validate at the edges:** Parse and validate all external inputs (HTTP bodies, webhooks, env vars, CSV/JSON files) at entry using Pydantic / Zod / schema validators.
2. **Distinguish expected errors from bugs:**
   - *Domain/expected errors* (e.g., `InsufficientBalance`, `ResourceNotFound`) -> return structured 4xx responses.
   - *Unexpected failures* (DB down, unhandled exception) -> log full stack trace + request ID, alert, return safe generic 500 response (never leak internals to users).
3. **Always set timeouts on network calls:** Every HTTP client, DB query, and external SDK call must have explicit connect and read timeouts.
4. **Use retries with exponential backoff + jitter** *only* for transient failures on **idempotent** operations.

---

## 4. Self-Review Checklist Before Opening a PR

- [ ] Are names clear and aligned with the business domain?
- [ ] Are functions small, flat (using early returns), and free of deeply nested conditionals?
- [ ] Are edge cases handled (`null`/empty inputs, zero/negative values, duplicate requests, timeouts)?
- [ ] Are secrets, credentials, or PII kept completely out of code and logs?
- [ ] Does every behavioral change have a corresponding test?
- [ ] Is the diff focused on one logical change?
