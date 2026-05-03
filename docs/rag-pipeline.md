# RAG pipeline

End-to-end description of the **retrieval-augmented** coach: categorization, hybrid search, re-ranking, synthesis, **semantic cache**, and **token budgets**. No sport-science formulas—only **system design**.

---

## Pipeline overview (ASCII)

```
User question (natural language)
        |
        v
+-------------------+
| Categorization    |  GPT-4o-mini: map question -> structured category / facets
+-------------------+
        |
        v
+-------------------+
| Query expansion   |  optional: synonyms, sub-queries, facet filters for Qdrant
+-------------------+
        |
        v
+-------------------+
| Embedding         |  text-embedding-3-small -> dense vector
+-------------------+
        |
        v
+-------------------+
| Qdrant retrieval  |  hybrid: dense + sparse (if enabled) + metadata filters
+-------------------+
        |
        v
+-------------------+
| Re-ranking        |  cross-encoder or lightweight scorer: reorder top-k chunks
+-------------------+
        |
        v
+-------------------+
| Synthesis         |  Claude Sonnet (primary) with strict context window + citations policy
+-------------------+
        |
        v
Final answer to client
```

**Operational shortcut:** Before the heavy path, a **semantic cache** lookup may return a cached answer (see below).

---

## Why categorize *before* search?

**Problem — “wrong sources”:** A naive embedding-only search often returns **topically adjacent** but **policy-wrong** chunks (e.g. general endurance text when the user asked about **recovery constraints**, or the opposite). That produces confident but **mis-grounded** answers.

**Mitigation:** A **small, fast classifier model** (GPT-4o-mini) assigns a **category / intent label** and optional **facets** used as **Qdrant filters** and as **hints for query expansion**. That **narrows the corpus** before vector similarity runs, improving **precision** of retrieved passages.

```
Without categorization                With categorization
--------------------------            ---------------------
| broad vector search   |             | filter + narrow set |
| top-k noisy chunks    |             | top-k relevant docs |
| Sonnet sees drift     |             | Sonnet stays on-rail|
```

---

## Semantic cache (Redis)

**Idea:** Many questions are **paraphrases** of prior ones within the same **semantic neighborhood**. Instead of repeating embedding + Qdrant + re-rank + Sonnet, store **fingerprinted** results for a short TTL.

**Flow (ASCII)**

```
Incoming question
        |
        v
 +--------------+
 | Embed query  | (small model) OR reuse embedding from prior step
 +------+-------+
        |
        v
 +---------------------------+
 | Redis: key = hash(bucket)|
 | value = serialized hits   |
 |       + answer metadata   |
 +-------------+-------------+
               |
         hit?  +---- yes ----> return cached answer (optional freshness check)
               |
              no
               |
               v
        full RAG pipeline
               |
               v
        store in Redis with TTL
```

**When it applies**

- **High-traffic coach endpoints** with similar wording (onboarding, FAQ-style coaching).
- **Not** used when user toggles “fresh answer” or when **time-sensitive** context invalidates cache (configurable bypass flags).

**Key design choices**

- **TTL** bounds staleness if knowledge base updates.
- **Bucketed** keys (rounded embedding or min-hash of normalized text) reduce **cache fragmentation** from tiny edits.
- Payload stores **chunk IDs** used so optional **post-validation** can still run against Qdrant if needed.

---

## Token limits — architectural decision

**Goal:** Predictable **latency**, **cost**, and **no context overflow** under load.

| Layer | Role |
|--------|------|
| **Router / service** | Cap **user-visible** prompt size; reject or summarize upstream. |
| **RAG assembly** | Hard **max chunks** and **max chars per chunk** after re-ranking. |
| **LLM call** | Model-specific **output token cap**; **truncation strategy** for system + retrieved docs + user message. |
| **Streaming** | Same caps apply; partial stream aborted server-side if exceeded. |

This is **policy in code**, not an afterthought: budgets are **first-class parameters** per endpoint class (quick reply vs deep analysis), optionally tied to **subscription tier** at the service boundary.

---

## Knowledge base size / quality signal (chunks)

Structured knowledge was expanded and re-segmented to improve **grounding coverage** without bloating individual chunks.

| Milestone | Chunk count (approx.) |
|-----------|------------------------|
| Before major content + splitting pass | **10 358** |
| After curation, re-chunking, dedup | **16 778** |

Interpretation: **more, cleaner atomic units** in Qdrant → better **recall** for specific questions; combined with **categorization + re-ranking**, answer quality improved in internal evals (exact quantitative rubrics omitted here).

---

## Related reading

- [architecture.md](architecture.md) — where RAG sits in the system.
- [tech-stack.md](tech-stack.md) — why Qdrant, Redis, and Claude for this stack.
