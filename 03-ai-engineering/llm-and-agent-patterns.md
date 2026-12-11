# LLM & Agent Patterns

## 1. The Complexity Ladder (Start at the Bottom)

Always choose the simplest pattern that meets your accuracy and UX bar:

1. **Single Prompt + Structured Output (JSON Schema / Pydantic / Zod):** Classification, extraction, summarization, routing.
2. **Deterministic Workflow (Prompt Chaining / Parallelization / Routing):** Fixed code orchestrates 2–4 focused LLM calls with validation between steps.
3. **Retrieval-Augmented Generation (RAG):** Grounds answers in up-to-date, private, or verifiable documents.
4. **Bounded Agent Loop:** Model chooses tools iteratively with strict step limits, budgets, and guardrails—use only when the path cannot be known upfront.

---

## 2. Production RAG Architecture

Naive RAG (fixed character splits + top-5 cosine search) fails in production. Production RAG looks like this:

```text
Ingestion:
  Documents -> Parse (preserve structure/tables) -> Semantic/Section Chunking
            -> Add metadata (source, date, tenant_id, permissions)
            -> Index into BOTH Full-Text (BM25) + Vector Index (e.g., Postgres pgvector)

Query Time:
  User Query -> Query Rewriting / Filter Extraction (strict tenant_id ACL filter!)
             -> Hybrid Search (BM25 + Dense Vector via Reciprocal Rank Fusion)
             -> Cross-Encoder Reranking (top 30 -> top 5–8)
             -> Grounded Generation with inline citations + "I don't know" fallback
```

**Critical RAG rule:** Enforce access control (`tenant_id`, `user_role`) **inside the retrieval query filter**, never by telling the prompt "don't mention other users' data."

---

## 3. Production Agent Guardrails

When building tool-using agents:

- **Principle of least privilege:** Give tools narrow scopes; default to read-only tools first.
- **Human-in-the-loop for irreversible actions:** Require explicit confirmation before sending emails, charging cards, deleting data, or mutating external records.
- **Hard execution bounds:** Enforce `max_steps`, `max_tokens`, `max_wall_clock_seconds`, and `max_cost_usd` per run.
- **Validate tool inputs & outputs:** Treat both LLM tool arguments and external tool outputs (which can contain prompt injections!) as untrusted data.
- **Idempotent state & checkpoints:** Persist agent state after each step so interrupted runs can resume cleanly.

---

## 4. Context Engineering Best Practices

- Keep system instructions concise, specific, and structured (role, objective, constraints, output schema, 2–3 concrete few-shot examples of tricky edge cases).
- Put high-signal retrieved context in clearly delimited tags (e.g., `<document id="1">...</document>`).
- Compact or summarize long conversation histories instead of stuffing entire transcripts into the context window.
- Version prompts in Git alongside code—never edit production prompts ad-hoc without review and evals.
