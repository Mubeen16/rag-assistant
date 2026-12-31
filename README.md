# RAG Research Assistant

> **Status: foundation / scaffold.** The project structure, infrastructure, and dependency choices are in place; the ingestion and question-answering API is not yet implemented. This README describes the intended system and what exists today, so the current state is clear.

A research assistant designed to answer questions over a document collection using retrieval-augmented generation (RAG): semantic search over embedded documents, with answers grounded in — and cited from — the retrieved sources.

## Intended architecture

```text
Documents ──► Ingestion & chunking ──► Embeddings ──► ChromaDB (vector store)
                                                            │
Question ──► Semantic retrieval ──► Relevant chunks ──► LLM ──► Cited answer
                                                            │
                              PostgreSQL (users, queries) · Redis/Celery (async jobs)
```

## What exists today

- **Django project scaffold** (`backend/`) with three apps planned around the domain:
  - `users` — accounts
  - `queries` — questions and answer history
  - `agents` — retrieval/agent orchestration
- **Local infrastructure** via Docker Compose:
  - PostgreSQL 15 (application data)
  - Redis 7 (cache / Celery broker)
  - ChromaDB (vector store)
- **Chosen AI stack** (pinned in `backend/requirements.txt`): LangChain, LangGraph, Anthropic, sentence-transformers, ChromaDB, Celery, Django REST Framework, pytest.

## Planned next steps

- [ ] Document ingestion pipeline (upload → chunk → embed → index)
- [ ] Retrieval endpoint with source citations in every answer
- [ ] Async ingestion jobs with Celery + Redis
- [ ] Query history and per-user document collections
- [ ] Evaluation set for retrieval quality and answer groundedness
- [ ] Tests for chunking, retrieval, and citation formatting

## Running the infrastructure locally

```bash
docker compose up -d        # PostgreSQL, Redis, ChromaDB
cd backend
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```

> Note: database credentials in `docker-compose.yml` are for local development only and should be moved to environment variables before any shared or deployed use.

## Related work

For a completed RAG backend, see [Intelligent Document Audit](https://github.com/Mubeen16/intelligent-document-audit) — async FastAPI, PostgreSQL + pgvector, and page-level citations.
