<h1 align="center">Python & Java · AI Application Development · Test Engineering</h1>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=22&pause=900&center=true&vCenter=true&width=680&lines=Python+%2F+AI+Application+Development;Building+RAG+%26+Agent+Systems;Testing%2C+Evaluation+%26+Reliability" alt="Typing introduction">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white" alt="FastAPI">
  <img src="https://img.shields.io/badge/Pydantic-E92063?style=for-the-badge&logo=pydantic&logoColor=white" alt="Pydantic">
  <img src="https://img.shields.io/badge/SQLAlchemy-D71F00?style=for-the-badge&logo=sqlalchemy&logoColor=white" alt="SQLAlchemy">
  <img src="https://img.shields.io/badge/Chroma-FF6B6B?style=for-the-badge" alt="Chroma">
  <img src="https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white" alt="Java">
  <img src="https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white" alt="Spring Boot">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/RAG-6A5ACD?style=for-the-badge" alt="RAG">
  <img src="https://img.shields.io/badge/Agent_Runtime-1F6FEB?style=for-the-badge" alt="Agent Runtime">
  <img src="https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white" alt="LangChain">
  <img src="https://img.shields.io/badge/LangGraph-1C3C3C?style=for-the-badge" alt="LangGraph">
  <img src="https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white" alt="Redis">
  <img src="https://img.shields.io/badge/Celery-37814A?style=for-the-badge&logo=celery&logoColor=white" alt="Celery">
  <img src="https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white" alt="MySQL">
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker">
  <img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white" alt="GitHub Actions">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/pytest-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white" alt="pytest">
  <img src="https://img.shields.io/badge/Allure-FF6C37?style=for-the-badge" alt="Allure">
  <img src="https://img.shields.io/badge/JWT-000000?style=for-the-badge&logo=jsonwebtokens&logoColor=white" alt="JWT">
  <img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white" alt="Git">
</p>

## About Me

- **Focus:** AI application development & agent engineering — building RAG and agent systems with clear service boundaries, measured retrieval quality, and solid automated tests.
- **Building:** [`kb-qa-monorepo`](https://github.com/QIUYI79/kb-qa-monorepo) — a multi-tenant RAG service, a shared agent runtime, and an interview agent in one repository.
- **Engineering interests:** agent runtime design, retrieval evaluation, citation verification, LLM cost/latency trade-offs, contract testing.
- **Open to:** AI application development / Agent development internships (class of 2028, available 6 months, 5+ days/week).

---

## Measured Results

Numbers below are from my own evaluation runs on `kb-qa-monorepo`, not estimates.

| Experiment | Result |
| --- | --- |
| RAG retrieval, 30-case ablation across 11 configs (real bge embeddings, top_k=5) | chunking fixed → markdown + parent-child: hit@3 **46.7% → 66.7%**; + rerank hit@3 **66.7%**, MRR **0.7083** (best), latency 112 → 899ms; full query rewrite **0 gain**, HyDE 5.4s — measured, then left off by default |
| What did not work (measured) | Query rewrite full: 0 gain; HyDE: hit@5 up but 5.4s latency (~48x); hybrid BM25: recall up, hit@1 down — all default-off, enabled per scenario |
| Tool selection, 30 fixed tasks × DeepSeek-V3 & Qwen2.5-7B | Current 5 tools: **100%** selection & argument validity on both models; minimal descriptions drop the 7B model to **86.7%**; coarse 2-tool design collapses argument validity to **83.3%** (V3) / **0%** (7B) — kept 5 tools, raw data in `docs/eval/` |
| Prompt A/B, 45 tasks | strict prompt: completion 77.8% vs baseline 80.0%, P95 latency 20.2s vs 12.5s — kept baseline, measured then rejected |
| Context compression | 50-turn history: 15,806 → 1,438 tokens (**−91%**) via sliding window + summary |
| Agent cost | Agent mode (4 decide steps) = 5,130 tokens ≈ **11×** fast path (468) — measured via per-call JSONL cost log |
| Streaming | `stream_chat` first-token **467ms** (125 chunks / 4,734ms); kb-qa API true SSE endpoint `POST /api/v1/rag/stream` first-token **1,653ms** (single measured request, not an SLA) |
| Automated tests | root **191 passed**, kb-qa **172 passed** across unit / service / cross-service contract layers, CI on every push |

---

## Highlights

- **Multi-service agent platform:** split `kb-qa` into a FastAPI RAG service, a reusable `agent_runtime` package (Tool Registry, decide–act loop, fast-path router, verifier), and an `interview_agent` service — each independently testable and connected through explicit HTTP contracts.
- **Retrieval quality, measured:** 30-case, 11-config ablation — chunking gave the largest gain (hit@3 46.7% → 66.7%), rerank the best MRR (0.7083); query rewrite and HyDE were measured, then left off by default for latency.
- **LLM engineering basics:** retry with exponential backoff + jitter (429/5xx only), structured output via Pydantic validation with repair retry, streaming chat, per-call token/cost logging, session token budget.
- **Security and correctness:** JWT-based multi-tenant isolation (tenant derived from token, never from request body), direct/indirect prompt-injection guards wired into the main path, tenant-escalation regression tests, secret redaction in logs, citation verification with a refusal path.
- **Reliability engineering:** three-tier error taxonomy (retryable / non-retryable / manual), timeout + backoff retries, refund idempotency keys, primary-to-fallback model degradation; deterministic clarification rules intercept underspecified requests before any LLM call.
- **Session memory & storage:** per-session memory wired into the main path with an optional Redis backend (TTL renewal, in-process LRU fallback on Redis failure); MCP tool switch (stdio, default off) falls back to HTTP on any failure; delete-then-search invisibility covered by regression tests.
- **Testing as a differentiator:** Pytest + Allure framework, YAML data-driven cases, dual-ended HTTP + MySQL assertions, GitHub Actions CI auto-publishing the Allure report.

---

## Tech Stack

| Layer | Stack |
| --- | --- |
| Languages | Python, Java, SQL |
| Backend | FastAPI, Spring Boot, Pydantic, SQLAlchemy, MyBatis, JWT, Celery, Redis, MySQL |
| AI / Agent | RAG, Chroma, embedding, query rewrite, rerank, hybrid retrieval, Tool Registry, Function Calling, decide–act loop (ReAct), planning, memory & context management, citation verification, hallucination control, prompt engineering, structured output, streaming (SSE), LLM evaluation (hit@k / refusal / citation), cost & latency optimization |
| Agent Frameworks | LangChain, LangGraph, MCP protocol (self-built runtime in production code; framework concepts compared in design) |
| Testing | pytest, Requests, Allure, contract testing, data-driven cases, API automation |
| Delivery | Docker, Docker Compose, GitHub Actions, Git, Linux |

---

## Featured Projects

### [kb-qa-monorepo](https://github.com/QIUYI79/kb-qa-monorepo)

**Multi-tenant RAG platform + reusable agent runtime + interview agent. 11-config retrieval ablation: chunking + rerank take hit@3 46.7% → 66.7%.**

- `services/kb-qa` — FastAPI RAG service with JWT tenant isolation, async document ingestion (Celery + Redis), retrieval evaluated across chunking / hybrid / rerank configs, citation verification.
- `packages/agent_runtime` — self-built runtime: Tool Registry, decide–act loop, structured Decision validation, session memory, MCP switch with HTTP fallback, clarification interception, error taxonomy + idempotency + model fallback, prompt-injection guards, SSE step events, per-call cost logging.
- `agents/interview_agent` — mock-interview agent with question bank, rubric scoring, and a browser chat page.
- `deploy/docker-compose.yml` — one-command orchestration of the API, worker, and Redis.

### [api_auto_test](https://github.com/QIUYI79/api_auto_test)

[![Python Test CI](https://github.com/QIUYI79/api_auto_test/actions/workflows/python-test.yml/badge.svg)](https://github.com/QIUYI79/api_auto_test/actions/workflows/python-test.yml)
[![Allure Report](https://img.shields.io/badge/Allure%20Report-live-brightgreen)](https://qiuyi79.github.io/api_auto_test/)

**Layered API automation framework — Pytest + Requests + Allure + MySQL.**

- Session-scoped login fixture with automatic token injection.
- YAML data-driven test cases: add data, get a new case — no framework changes.
- Dual-ended assertions across HTTP responses and MySQL state.
- Request/response attachments in Allure; CI publishes the latest report to GitHub Pages.

