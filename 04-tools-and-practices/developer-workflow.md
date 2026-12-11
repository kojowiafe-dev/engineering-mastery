# Developer Workflow & Core Toolchain

## 1. Git Discipline

- **Atomic commits:** Each commit represents one coherent change and passes tests.
- **Clear commit messages** (Conventional Commits):
  - `feat(billing): add idempotency key to checkout endpoint`
  - `fix(rag): filter documents by tenant_id before vector search`
  - `refactor(pipeline): extract incremental watermark loader`
- **Branch workflow:** Keep `main` always deployable; work on short-lived feature branches; squash or rebase cleanly before merge.
- **Essential debugging commands:**
  - `git bisect` — binary search commit history to pinpoint the exact commit that introduced a bug.
  - `git blame -L <start>,<end> <file>` — understand *why* a line exists by inspecting its commit context.

---

## 2. Reproducible Environments (Docker & Dependency Hygiene)

- **Pin dependencies** with lockfiles (`uv.lock`, `pnpm-lock.yaml`).
- **Multi-stage Docker builds:** Keep production images slim, non-root, and fast to deploy.
- **`.env.example` committed, `.env` gitignored:** Every project should fail fast on startup if a required environment variable is missing.
- **One-command onboarding:** A `Makefile` or `justfile` with standard targets:
  ```makefile
  dev:       # Start local dependencies + app server
  test:      # Run full test suite
  lint:      # Run formatter, linter, and type checker
  migrate:   # Apply database migrations
  ```

---

## 3. Systematic Debugging Method (Stop Guessing)

When something breaks, follow the scientific method:

1. **Reproduce reliably:** Find the minimal steps or failing test that triggers the bug.
2. **Read the actual error & logs carefully:** Check exact stack trace, HTTP status, query plan, or payload—never skim past the first error.
3. **Isolate the layer:** Is the bug in input validation, network/auth, business logic, SQL/data, or environment config?
4. **Form one falsifiable hypothesis at a time:** Test it directly with logs, debugger, or a focused script.
5. **Fix the root cause (not just the symptom)** and add a regression test.
6. **Write a short postmortem** for any production incident: *What happened? Why did our safeguards miss it? What systemic fix prevents recurrence?*

---

## 4. Using AI Coding Assistants Like a Senior Engineer

- **Own the architecture and invariants:** Never merge generated code you do not understand line by line.
- **Provide clear specs and constraints first:** Share data models, edge cases, and acceptance tests before asking for implementation.
- **Verify with real tools:** Always run type checks, linters, tests, and realistic edge-case inputs against generated code.
- **Review security boundaries carefully:** Double-check auth, SQL parameterization, input validation, and secrets handling.
