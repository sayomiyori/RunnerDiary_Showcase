# Technology choices

Concise **engineering rationale** for the main components. Portfolio-oriented; no domain formulas.

---

## Why FastAPI instead of Django?

| Factor | FastAPI | Django (typical API) |
|--------|---------|----------------------|
| **Async-first** | Native `async`/`await` across routes and many DB drivers fits **high concurrency** I/O (webhooks, LLM streaming, parallel integrations). | Async exists but many **ecosystem pieces** remain sync-first; mixing styles adds friction. |
| **API surface** | **OpenAPI** generation is first-class—useful for **TMA + web** clients and contract tests. | Achievable with DRF; not as **central** to the framework identity. |
| **Dependency injection** | Built-in `Depends` maps cleanly to **per-request clients** (DB session, Redis, Qdrant, HTTP clients). | Doable; often more **convention + boilerplate**. |
| **Scope fit** | Project is primarily a **JSON API + workers**, not admin-heavy CRUD CMS. | Django shines when **admin**, **ORM-centric CMS**, and **batteries** justify weight. |

**Bottom line:** FastAPI matches an **I/O-bound, API-centric** service with **typed** boundaries and **async** SQLAlchemy—without carrying Django’s full stack cost for this shape of product.

---

## Why Qdrant instead of pgvector?

| Factor | Qdrant | pgvector (PostgreSQL) |
|--------|--------|-------------------------|
| **Purpose-built** | **Hybrid** search, **payload filters**, **quantization**, **multi-collection** ops are **first-class**. | Excellent for **co-located** vectors; advanced retrieval patterns need more **custom SQL** and tuning. |
| **Load isolation** | Vector traffic and **ANN** tuning do not compete with **OLTP** transaction patterns on the same engine. | Same database instance handles **both**; spike in embedding search can **couple** to user-facing DB latency unless carefully partitioned. |
| **Ops model** | Dedicated service aligns with **horizontal scaling** of retrieval independently. | Simpler **single-DB** story when team is small and volumes modest—trade-off accepted consciously here. |

**Bottom line:** Qdrant was chosen to **scale and iterate on retrieval** (hybrid, re-rank handoff, collection versioning) **without risking** core relational **OLTP** stability.

---

## Why Claude Haiku *and* Sonnet—not GPT-only?

| Model role | Rationale |
|------------|-----------|
| **Haiku** | **Low-latency** paths: short clarifications, lightweight transformations, guard-railed **pre-steps** where full reasoning is unnecessary. **Cost-efficient** at volume. |
| **Sonnet** | **Primary synthesis** for long, grounded answers after RAG assembly—strong **instruction following** and **citation discipline** in this product’s prompting style. |
| **Not GPT-only** | **Vendor diversity** reduces single-provider **rate-limit** blast radius; **model strengths** differ by task (classification/embeddings stayed on OpenAI for ecosystem fit). |

OpenAI remains in the stack for **embeddings** and **mini** classification—**right tool per stage**, not dogma.

---

## Why Redis for semantic cache?

| Requirement | How Redis helps |
|-------------|-----------------|
| **Sub-millisecond reads** | In-memory GET for **hot** coach queries. |
| **TTL natively** | **EXPIRE** aligns with “stale answer is worse than slow answer” trade-offs. |
| **Simple key patterns** | **Hash(bucket)** keys; no need for a second vector index just for cache. |
| **Already present** | Used for **web auth poll**, **session** snippets, or **rate limit** counters—**operational symmetry** (one fewer moving part than introducing a dedicated cache DB). |

Alternatives considered: **in-process LRU** (does not survive **multi-worker**), **PostgreSQL** (higher write amplification for ephemeral keys). **Redis** was the pragmatic default.

---

## Related reading

- [architecture.md](architecture.md) — where each piece lives.
- [rag-pipeline.md](rag-pipeline.md) — how Redis participates in RAG.
