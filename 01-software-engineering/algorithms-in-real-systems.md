# Algorithms & Data Structures Inside Real Systems

In production engineering, algorithms are rarely isolated whiteboard puzzles. They are **embedded inside databases, APIs, queues, caches, search engines, and AI retrieval layers** to guarantee speed, predictability, and low cost at scale.

The goal is not memorizing proofs—it is knowing **which algorithmic primitive solves which real-world bottleneck**.

---

## 1. Quick Lookup: Problem -> Algorithm -> Where You Use It

| Real Engineering Problem | Algorithm / Data Structure | Real-World Usage |
| :--- | :--- | :--- |
| Fast range queries & sorted lookups on disk | **B+ Tree** | PostgreSQL / MySQL primary indexes |
| High-throughput write-heavy ingestion | **LSM-Tree (Log-Structured Merge Tree)** | RocksDB, Cassandra, ClickHouse, Kafka internals |
| Avoid expensive DB/disk lookups for missing keys | **Bloom Filter** | Databases, CDNs, caching layers, URL/fraud checks |
| Count unique users/events over billions of rows in KBs of RAM | **HyperLogLog (HLL)** | Analytics engines, Redis `PFADD`, ad/traffic dashboards |
| Protect APIs & LLM budgets from abuse | **Token Bucket / Sliding Window Counter** | API gateways, Stripe/OpenAI rate limiters, per-tenant quotas |
| Distribute data/cache across servers without reshuffling everything | **Consistent Hashing (with virtual nodes)** | Distributed caches, sharded databases, load balancers |
| Execute dependent pipeline/build tasks in valid order | **DAG + Topological Sort** | Dagster, Airflow, dbt, Terraform, Bazel, package managers |
| Fast semantic similarity search over millions of embeddings | **HNSW / IVF-PQ (Approximate Nearest Neighbors)** | `pgvector`, Qdrant, Pinecone, Milvus |
| Full-text search & autocomplete | **Inverted Index + BM25 + Trie / Prefix Tree** | Postgres FTS, Elasticsearch, search bars, command palettes |
| Schedule jobs by urgency, deadline, or retry time | **Binary Heap / Priority Queue** | Job schedulers, OS schedulers, Dijkstra/A* routing |
| Offline-first collaborative editing without central locks | **CRDTs (Conflict-Free Replicated Data Types)** | Figma, Linear, local-first mobile/web apps |
| Deduplicate massive streams or detect exact changes cheaply | **Merkle Tree / Content Hashing (SHA-256)** | Git, rsync, DynamoDB anti-entropy, data pipeline diffing |

---

## 2. Deep Dive: How Key Algorithms Work in Software & Systems

### A. Storage Engine Algorithms: B+ Trees vs. LSM-Trees
- **B+ Tree (Read-optimized):** Keeps keys sorted in fixed-size disk pages (typically 8KB in Postgres). Lookups take $O(\log_B N)$—finding 1 row in 100 million rows takes ~3–4 page reads. Great for point lookups, range scans, and transactional updates.
- **LSM-Tree (Write-optimized):** Appends writes sequentially to an in-memory buffer (`MemTable`) + Write-Ahead Log (WAL), then flushes sorted immutable files (`SSTables`) to disk and merges them in the background (compaction). Turns slow random disk writes into fast sequential writes.
- **Engineering takeaway:** Use B+ trees (PostgreSQL) for transactional apps; understand LSM-trees/columnar appends when ingesting massive telemetry, clickstreams, or logs.

### B. Probabilistic Data Structures (Trading 1% Error for 1000x Less Memory)
- **Bloom Filter:** Uses $k$ hash functions over a bit array. Answers *"Definitely NOT in set"* (100% accurate) or *"Probably in set"* (small tunable false-positive rate).
  - *Embedded in systems:* Before hitting PostgreSQL or S3 for a rarely found key, check an in-memory Bloom filter to reject 99% of misses in nanoseconds.
- **HyperLogLog:** Estimates cardinality (distinct count) of 1 billion items using ~12 KB of memory with <1% error.
  - *Embedded in systems:* Powering real-time "Unique Visitors Today" metrics without running `COUNT(DISTINCT user_id)` over billions of rows.
- **Count-Min Sketch:** Estimates frequency of heavy hitters (top trending queries, DDoS IP addresses, hot cache keys) in constant memory.

### C. Rate Limiting Algorithms (Protecting Infrastructure & AI Spend)
- **Token Bucket:** A bucket holds up to $B$ tokens and refills at rate $r$ tokens/second. Allows short bursts while enforcing a steady average rate. Ideal for API endpoints and LLM token budgets.
- **Leaky Bucket:** Processes requests at a fixed constant outflow rate—smooths bursty traffic before hitting a fragile downstream service.
- **Sliding Window Counter:** Combines current and previous time-window counts weighted by overlap. Memory-efficient (just two counters per user in Redis) and prevents boundary-spike exploits.

### D. Graph & Dependency Algorithms (DAGs in Pipelines & Workflows)
- **Directed Acyclic Graph (DAG) + Topological Sort (Kahn's Algorithm / DFS):**
  - Every `dbt` model graph, Airflow/Dagster pipeline, microservice build graph, and multi-agent workflow is a DAG.
  - Topological sort determines valid execution order, detects circular dependencies immediately, and reveals which nodes have zero unmet dependencies so they can run **in parallel**.
- **Shortest Path (Dijkstra / A*):** Powers logistics/delivery routing, network packet routing, and workflow cost optimization (minimizing latency or API cost across model/tool transitions).

### E. Search & AI Retrieval Algorithms (Hybrid Search)
- **Inverted Index + BM25 (Lexical):** Maps each word/token to the list of documents containing it, scored by term frequency, inverse document frequency, and document length normalization. Excels at exact IDs, acronyms, error codes, and rare terms.
- **HNSW (Hierarchical Navigable Small World — Vector):** Builds a multi-layer proximity graph where upper layers take long "highway" jumps across embedding space and lower layers refine local neighbors. Enables millisecond Approximate Nearest Neighbor (ANN) search over millions of embeddings.
- **Reciprocal Rank Fusion (RRF):** Combines rankings from BM25 and HNSW without needing to normalize incompatible scores:
  $$\text{RRF}(d) = \sum_{r \in R} \frac{1}{k + \text{rank}_r(d)}$$
  where $k$ is typically 60. Simple, parameter-light, and battle-tested in production RAG.

### F. Optimization & Allocation Algorithms (Direct Business Value)
Many high-margin businesses are built on algorithmic decision engines wrapped in clean software:
- **Linear / Integer Programming (OR-Tools, PuLP):** Delivery route optimization, clinic staff scheduling, warehouse inventory allocation, ad budget allocation.
- **Bandits (Thompson Sampling / Upper Confidence Bound):** Dynamic A/B testing, model routing (picking the best LLM/prompt online), and recommendation exploration vs. exploitation.
- **Dynamic Programming / Memoization:** Pricing engines, optimal text chunking/packing into context windows, diff algorithms (Myers diff in `git`).

---

## 3. How to Decide Whether to Write an Algorithm Yourself

1. **First, check if your database or standard library already implements it** (Postgres indexes, `pgvector` HNSW, Redis HyperLogLog/sorted sets, Python `heapq`, `graphlib.TopologicalSorter`, `scipy`/`ortools`).
2. **Profile before optimizing:** Measure wall-clock time, memory, and query plans first. Replacing an $O(N^2)$ loop or N+1 query matters when $N = 100{,}000$; micro-optimizing when $N = 20$ wastes time.
3. **Design for worst-case adversarial inputs:** Always bound input sizes, recursion depth, and memory allocation—algorithmic complexity bugs (like catastrophic regex backtracking or hash collisions) can become Denial-of-Service vulnerabilities.
