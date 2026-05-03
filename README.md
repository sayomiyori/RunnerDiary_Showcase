# Runner Diary — AI Sports Coach Platform

[![Python](https://img.shields.io/badge/Python-3.11+-3776AB?style=flat&logo=python&logoColor=white)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.100+-009688?style=flat&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-15+-4169E1?style=flat&logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![Redis](https://img.shields.io/badge/Redis-7+-DC382D?style=flat&logo=redis&logoColor=white)](https://redis.io/)
[![Qdrant](https://img.shields.io/badge/Qdrant-vector_DB-FF6B00?style=flat&logo=qdrant&logoColor=white)](https://qdrant.tech/)
[![Claude](https://img.shields.io/badge/Claude-AI-CC785C?style=flat&logo=anthropic&logoColor=white)](https://www.anthropic.com/)
[![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?style=flat&logo=docker&logoColor=white)](https://www.docker.com/)
[![React](https://img.shields.io/badge/React_19-61DAFB?style=flat&logo=react&logoColor=black)](https://react.dev)
[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)](https://typescriptlang.org)

Production-grade **sports training diary** with an **AI neuro-coach** grounded on curated knowledge. Two client surfaces—**Telegram Mini App (TMA)** and a **web dashboard**—share one **async FastAPI** backend, vector search, and LLM orchestration.

---

## About the project

- **Domain:** Endurance-focused training tracker with conversational coaching and activity sync.
- **Clients:** Telegram Mini App for on-the-go use; web app for deeper review and configuration.
- **Backend:** Single API surface, shared auth concepts, unified domain services.
- **Status:** **Live production** deployment with ongoing **beta testing** and iterative quality improvements.

This repository is a **case-study / architecture showcase** only. It documents how the system is built—not runnable product code.

---

## What I implemented

| Area | Highlights |
|------|------------|
| **FastAPI backend** | **40+** HTTP endpoints, **async** stack end-to-end, **Clean Architecture** (routers → services → repositories → models). |
| **RAG pipeline** | **Qdrant** vector store, **`text-embedding-3-small`**, **query categorization** via **GPT-4o-mini**, **hybrid** retrieval, **re-ranking** before synthesis. |
| **Neuro-coach** | **Claude Haiku / Sonnet** routing, **four-layer context** assembly, **semantic cache** (Redis), **hard token budgets** per request class. |
| **Strava** | **OAuth 2.0**, **webhook ingestion**, **background jobs**, **Telegram** notifications with **inline keyboard** for user actions. |
| **Dual platform** | **TMA + web** on **one backend**; shared services, different auth entry paths. |
| **Deploy** | **Docker Compose**, **VPS**, **`deploy.sh`**, **Alembic** schema migrations. |

---

## High-level architecture (ASCII)

```
                         +------------------+
                         |   End users    |
                         +--------+-------+
                                  |
            +---------------------+---------------------+
            |                                           |
            v                                           v
   +------------------+                       +------------------+
   | Telegram (TMA)   |                       | Web dashboard   |
   | + Bot webhooks   |                       | (SPA)           |
   +--------+---------+                       +--------+---------+
            |                                          |
            +--------------------+---------------------+
                                 |
                                 v
                    +------------------------+
                    |   FastAPI application   |
                    |  (API + Bot handlers)   |
                    +------------+------------+
                                 |
     +------------+--------------+--------------+------------+
     |            |              |              |            |
     v            v              v              v            v
+---------+  +---------+   +-----------+  +---------+  +---------+
|PostgreSQL| | Redis   |   | Qdrant    |  | OpenAI  |  |Anthropic|
| (OLTP)   | | cache / |   | (vectors) |  |embeddings| | Claude  |
|          | | sessions|   |           |  | + mini   | | Haiku / |
+---------+  +---------+   +-----------+  +---------+  | Sonnet  |
                                                        +---------+
     ^
     |
+---------+
| Strava  |
| API     |
+---------+
```

See **[docs/architecture.md](docs/architecture.md)** for service-level detail, auth flows, and backend layering.

---

## Outcome

- **Production** environment is **stable** and **operational**.
- **Beta program** is active; feedback drives RAG and UX iterations.
- **User base:** growing closed beta (exact figures under NDA / client request).

---

## Stack (summary)

| Layer | Technologies |
|--------|----------------|
| **Backend** | Python 3.11+, FastAPI, SQLAlchemy (async), Alembic, Pydantic v2, httpx |
| **Frontend** | **React 19**, **TypeScript**, **Vite**, **Tailwind CSS**, **Zustand**, **recharts**, **framer-motion** (TMA + web SPA, shared API contract) |
| **AI / data** | OpenAI (embeddings + small classifier model), Anthropic Claude, Qdrant |
| **Infra** | Docker Compose, Redis, PostgreSQL, VPS, shell-based `deploy.sh` |

---

## Documentation map

| Document | Topic |
|----------|--------|
| [docs/architecture.md](docs/architecture.md) | Services, layers, dual UX, auth (TMA + web) |
| [docs/rag-pipeline.md](docs/rag-pipeline.md) | Retrieval, categorization, cache, token limits, chunk metrics |
| [docs/strava-integration.md](docs/strava-integration.md) | OAuth, webhooks, drafts, Telegram confirmation |
| [docs/tech-stack.md](docs/tech-stack.md) | Technology choices and trade-offs |

---

**Commercial project.** Source code is **not public** at the client’s request. **Architecture and technical decisions** are described in **`/docs`** for portfolio and interview discussion.
