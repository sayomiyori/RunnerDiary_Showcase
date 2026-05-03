# System architecture

Technical overview of the Runner Diary platform: services, backend layering, dual client surfaces, and authentication—**no training-domain formulas or business rules**.

---

## Service topology (ASCII)

```
                                    INTERNET
                                        |
        +-------------------------------+-------------------------------+
        |                               |                               |
        v                               v                               v
 +--------------+              +---------------+              +------------------+
 |   Strava     |              |  Telegram     |              |  User browsers   |
 |  OAuth + API |              |  Bot API      |              |  (Web SPA)       |
 |  Webhooks    |              |  Mini App UI  |              |                  |
 +------+-------+              +-------+-------+              +--------+---------+
        |                              |                               |
        | HTTPS                        | HTTPS                         | HTTPS
        |                              |                               |
        v                              v                               v
 +====================================================================================+
 ||                         REVERSE PROXY / TLS TERMINATION (optional)                ||
 +====================================================================================+
        |                              |                               |
        |                              v                               v
        |                     +--------+--------+            +--------+--------+
        |                     |  FastAPI app   |            |  FastAPI app    |
        |                     |  - REST API    |            |  (same process) |
        |                     |  - Bot updates |            |  - REST API    |
        |                     +--------+-------+            +--------+--------+
        |                              |                               |
        |                              +---------------+---------------+
        |                                              |
        |                      +-----------------------+-----------------------+
        |                      |                       |                       |
        v                      v                       v                       v
 +-------------+      +---------------+       +---------------+       +---------------+
 |  Strava     |      |  PostgreSQL   |       |    Redis      |       |   Qdrant      |
 |  (external) |      |  OLTP data    |       |  sessions /   |       |  collections  |
 |             |      |  users,       |       |  semantic     |       |  chunk        |
 |             |      |  drafts,      |       |  cache keys   |       |  vectors      |
 |             |      |  audit fields |       |  short-lived  |       |  hybrid idx   |
 +-------------+      +---------------+       +---------------+       +---------------+
        |
        |  (outbound HTTPS from workers / API)
        |
        v
 +-------------+      +---------------+       +---------------+
 |  OpenAI     |      |  Anthropic    |       |  (same Redis  |
 |  embeddings |      |  Messages API |       |   for rate /  |
 |  + GPT-mini |      |  Haiku/Sonnet |       |   aux state)  |
 +-------------+      +---------------+       +---------------+
```

**Legend**

- **FastAPI** is the single application boundary for HTTP from TMA, web, and Telegram webhook callbacks.
- **PostgreSQL** holds authoritative relational state.
- **Redis** backs short-lived auth/session artifacts and semantic cache entries for RAG.
- **Qdrant** stores chunked knowledge with dense (and optionally sparse) indices for hybrid search.
- **OpenAI / Anthropic** are called from service layer workers or request handlers according to pipeline stage.

---

## Backend layering (Clean Architecture style)

```
HTTP / Webhook
      |
      v
 +-----------+
 |  Routers  |   Pydantic request/response, dependency injection, status codes
 +-----+-----+
       |
       v
 +-----------+
 | Services  |   Use cases: orchestration, transactions, calls to AI & integrations
 +-----+-----+
       |
       v
 +--------------+
 | Repositories |   SQLAlchemy queries, Qdrant clients, Redis accessors
 +------+-------+
       |
       v
 +-----------+
 |  Models   |   ORM entities + domain types (persistence mapping only)
 +-----------+
```

**Principles used in practice**

- **Routers** stay thin: validation, auth dependencies, delegate to services.
- **Services** own a use case (e.g. “ingest Strava activity”, “answer coach question”); they coordinate repositories and external APIs.
- **Repositories** isolate I/O; swapping Qdrant collection strategy or SQL schema touches fewer files.
- **Models** reflect storage shape; they do not embed LLM prompts or integration URLs.

---

## Two UX contours, one backend

```
Contour A — Telegram Mini App                Contour B — Web dashboard
-------------------------------               -------------------------------
User opens TMA inside Telegram               User opens HTTPS web origin
        |                                            |
        v                                            v
Same-origin to Telegram WebApp               Browser -> API (CORS configured)
initData signed by Telegram                  Login Widget -> short-lived server-side flow
        |                                            |
        +--------------------+-----------------------+
                             v
                    Shared FastAPI routers
                    Shared services + repositories
```

Both contours:

- Hit the **same** route modules for domain operations (training list, coach chat, settings where applicable).
- Differ primarily in **how identity is established** (see below) and in **UI affordances** (inline keyboards vs rich web components).

---

## Authentication flows

### A) Telegram Mini App — `initData`

```
Client (TMA)                         Backend
     |                                   |
     |  POST /api/.../auth/tma           |
     |  body: raw WebApp initData string |
     |---------------------------------->|
     |                                   | verify HMAC with bot token
     |                                   | parse user id, auth_date, hash
     |                                   | reject stale / invalid signature
     |                                   | issue internal session/JWT or opaque token
     |<----------------------------------|
     |  200 + credentials                |
     |                                   |
     |  subsequent requests              |
     |  Authorization: Bearer ...        |
     |---------------------------------->|
```

**Notes:** Verification uses Telegram’s documented algorithm over sorted key-value pairs; clock skew and replay are bounded via `auth_date` checks.

### B) Web — Login Widget + Redis poll

```
Browser                         Backend                         Redis
   |                               |                              |
   |  GET login page               |                              |
   |  embeds Telegram Login Widget |                              |
   |------------------------------>|                              |
   |                               |                              |
   |  Widget callback ->           |                              |
   |  POST /auth/web/telegram/start|                              |
   |------------------------------>|  create poll_id + secret    |
   |                               |----------------------------->| SET poll:{id} pending
   |<------------------------------|  return poll_url / id       |
   |                               |                              |
   |  (user completes Telegram)    |                              |
   |                               |  POST from Telegram redirect |
   |                               |  validate + bind user        |
   |                               |----------------------------->| SET poll:{id} done + token
   |                               |                              |
   |  GET /auth/web/poll/{id}      |                              |
   |------------------------------>|  GET poll:{id}               |
   |<------------------------------|                              |
   |  200 when ready + session     |                              |
```

**Why Redis:** The Login Widget flow is **disconnected** from the browser’s first tab—short TTL keys bridge the callback to the SPA without long-polling the database or exposing long-lived secrets in URLs.

---

## Related reading

- [rag-pipeline.md](rag-pipeline.md) — retrieval and LLM assembly.
- [strava-integration.md](strava-integration.md) — OAuth and webhooks.
- [tech-stack.md](tech-stack.md) — rationale for core technology choices.
