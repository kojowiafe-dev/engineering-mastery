# Architecture Decision Record (ADR) Template

Copy this template into `projects/<project-name>/docs/adr/0001-decision-title.md` whenever you make a significant technical choice (database, framework, AI architecture, auth strategy, deployment platform).

---

```markdown
# ADR-0001: <Short Noun Phrase Title>

- **Date:** YYYY-MM-DD
- **Status:** Proposed | Accepted | Superseded by ADR-XXXX | Deprecated
- **Owner:** <Your Name>

## Context
What problem are we solving? What constraints (scale, budget, latency, compliance, team size, timeline) shape this decision?

## Decision
State the decision clearly in one or two sentences: "We will use X to achieve Y."

## Alternatives Considered
1. **Option A (Chosen):** Pros / Cons
2. **Option B:** Pros / Cons — why rejected
3. **Option C:** Pros / Cons — why rejected

## Consequences
- **Positive:** What becomes easier or better?
- **Trade-offs / Risks:** What technical debt, cost, or operational burden does this introduce?
- **Reversibility:** How hard is it to change this decision later? What migration path exists?

## Validation Criteria
How will we know in 30–90 days if this decision succeeded or needs to be revisited?
```
