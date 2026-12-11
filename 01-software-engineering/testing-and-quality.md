# Testing & Quality Engineering

Good tests give you **speed and confidence** to refactor and ship daily without breaking production.

---

## 1. The Practical Testing Trophy

Focus most of your effort where confidence per unit of maintenance cost is highest:

1. **Static Analysis (Cheapest & Always On)**
   - Strict type checking (`mypy` / `pyright` / TypeScript `strict: true`)
   - Linters & formatters (`ruff`, `eslint`, `prettier`)
   - Secret scanning & dependency vulnerability checks
2. **Unit Tests (Fast, Pure Logic)**
   - Test complex business calculations, parsers, state machines, and edge cases.
   - No real network or database required; run in milliseconds.
3. **Integration Tests (Highest ROI for Backend/Data Apps)**
   - Test your real API routes + real database (using Docker/Testcontainers or ephemeral test schemas) + real migrations.
   - Mock only third-party paid/external HTTP services at the HTTP boundary.
4. **End-to-End (E2E) Smoke Tests (Few, Critical Paths Only)**
   - Cover the "money paths": sign up, core user action, checkout/billing. Keep this suite small so it stays fast and non-flaky.

---

## 2. Rules for High-Signal Tests

- **Test behavior, not implementation details:** Assert on observable outputs, HTTP responses, and database state—not private helper calls.
- **Use the Arrange–Act–Assert (AAA) structure:** Keep each test readable at a glance.
- **Avoid over-mocking:** If you mock the database, you won't catch SQL syntax errors, constraint violations, or transaction bugs.
- **Make tests deterministic:** Never depend on real wall-clock time, network availability, random seeds without fixing them, or test execution order.
- **Write a regression test for every production bug:** Reproduce the bug in a failing test first, then fix it so it can never return.

---

## 3. Continuous Integration (CI) Quality Gates

Every push / pull request should automatically run:

1. Format & lint check
2. Static type check
3. Unit + integration test suite (with real Postgres/Redis service containers)
4. Database migration up-check on a fresh database
5. Container build verification
