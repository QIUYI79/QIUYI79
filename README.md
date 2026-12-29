<h1 align="center">AI Agent Engineering · RAG Systems · Python & Java</h1>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=22&pause=900&color=2EA6FF&center=true&vCenter=true&width=760&lines=Building+Agent+Runtime+%26+RAG+Systems;Java+%2B+Python+Dual-Stack+Multi-Agent+Platform;Measured%2C+Not+Guessed%3A+Ablation-Driven+Design;191+Tests+%C2%B7+CI+%C2%B7+Docker+%C2%B7+MCP+%C2%B7+SSE;Open+to+AI+%2F+Agent+Development+Internships" alt="Typing introduction"/>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python"/>
  <img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white" alt="FastAPI"/>
  <img src="https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white" alt="Java"/>
  <img src="https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white" alt="Spring Boot"/>
  <img src="https://img.shields.io/badge/RAG-6A5ACD?style=for-the-badge" alt="RAG"/>
  <img src="https://img.shields.io/badge/Agent_Runtime-1F6FEB?style=for-the-badge" alt="Agent Runtime"/>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white" alt="LangChain"/>
  <img src="https://img.shields.io/badge/LangGraph-1C3C3C?style=for-the-badge" alt="LangGraph"/>
  <img src="https://img.shields.io/badge/MCP-000000?style=for-the-badge" alt="MCP"/>
  <img src="https://img.shields.io/badge/SSE_Streaming-FF6B35?style=for-the-badge" alt="SSE"/>
  <img src="https://img.shields.io/badge/Chroma-FF6B6B?style=for-the-badge" alt="Chroma"/>
  <img src="https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white" alt="Redis"/>
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker"/>
  <img src="https://img.shields.io/badge/pytest-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white" alt="pytest"/>
</p>

---

## 👋 About Me

<div align="center">
  <img src="assets/terminal.svg?v=4" width="860" alt="Terminal session: zhang-haoyang, AI Agent Engineering and RAG Systems. I build agent systems end-to-end — a self-built Agent Runtime (decide-act loop, tool registry, verifier, session memory, MCP switch), a multi-tenant RAG service, and a privately deployable AI assistant, in one monorepo. Every design choice is measured: retrieval ablation hit@3 46.7% to 66.7% across 11 configs (MRR 0.7083), tool selection 100% on DeepSeek-V3 and Qwen2.5-7B, 191 + 172 tests passing with CI and Docker. Open to AI Application / Agent Development internships, class of 2028."/>
</div>

---

## Measured Results

Numbers below are from my own evaluation runs, reproducible from data in the repository — not estimates.

| Experiment | Result |
| --- | --- |
| RAG retrieval, 30-case ablation across 11 configs | Chunking fixed → markdown + parent-child: hit@3 **46.7% → 66.7%**; + rerank MRR **0.7083** (best); query rewrite / HyDE / hybrid measured and tuned per scenario |
| Tool selection, 30 tasks × DeepSeek-V3 & Qwen2.5-7B | Current 5 tools: **100%** selection & argument validity on both models; coarse 2-tool design collapses argument validity to **0%** on the 7B model — granularity decided by data |
| Automated tests | Root **191 passed**, kb-qa **172 passed** across unit / service / cross-service contract layers, CI on every push |
| Prompt A/B, 45 frozen tasks | Baseline completion **80.0%** at **0.0043 CNY/task**; strict variant measured, compared on completion / cost / P95 latency, baseline kept |
| Context compression | 50-turn history: 15,806 → 1,438 tokens (**−91%**) via sliding window + summary |
| Streaming | True SSE endpoint `POST /api/v1/rag/stream`, first-token **1,653ms** measured; `stream_chat` first-token **467ms** |
| Agent cost accounting | Per-call JSONL cost log; agent mode (4 decide steps) = 5,130 tokens vs fast path 468 — routing decided by measured cost |

---

## Highlights

- **Agent Runtime from scratch:** Tool Registry, decide–act loop, structured Decision validation, fast-path router, citation verifier — behavior fully testable, no black-box framework dependency in the core path.
- **Privately deployable AI assistant:** interview-scenario assistant on top of the runtime — knowledge QA with verifiable citations plus mock interviews with rubric scoring; data stays local (SQLite + Chroma + Redis), Docker Compose brings up all four containers.
- **Retrieval quality, measured:** structure-aware and parent-child chunking, rerank, hybrid BM25, query rewrite, HyDE, metadata filters — 11 configs ablated on the same 30 cases, each switch decided by hit@3 / MRR / latency.
- **Security engineered in:** JWT multi-tenant isolation (tenant derived from token, never from request body), direct/indirect prompt-injection guards in the main path, tenant-escalation regression tests, secret redaction in logs and traces.
- **Reliability engineering:** three-tier error taxonomy, timeout + backoff retries, idempotency keys, primary-to-fallback model degradation, deterministic clarification interception before any LLM call.
- **Session memory & MCP:** per-session memory with Redis backend (TTL renewal, in-process fallback), MCP tool switch with HTTP fallback, delete-then-search invisibility covered by regression tests.
- **Dual-stack enterprise build:** Spring Boot 4 business layer with real RBAC (role/permission tables, annotation-driven checks, 401/403 interceptor) and tenant isolation verified by cross-tenant attack cases; Python LangGraph Router/RAG/Tool/Review gateway with LangChain document loading/splitting, semantic citation verification (number check + embedding cosine, fabricated numbers intercepted), web frontend, Docker Compose one-click — integrated over HMAC-signed calls with cross-stack trace — framework orchestration where it pays, hand-built where it matters.
- **Testing as a differentiator:** Pytest + Allure framework, YAML data-driven cases, dual-ended HTTP + MySQL assertions, GitHub Actions CI publishing the Allure report.

---

## Tech Stack

| Layer | Stack |
| --- | --- |
| Languages | Python, Java, SQL |
| Backend | FastAPI, Spring Boot 4, MyBatis-Plus, Pydantic, SQLAlchemy, JWT, RBAC, Celery, Redis, MySQL |
| AI / Agent | RAG, Chroma, embeddings, rerank, hybrid retrieval, Tool Registry, Function Calling, decide–act loop (ReAct), planning, memory & context management, citation verification, hallucination control, prompt engineering, structured output, SSE streaming, LLM evaluation (hit@k / MRR / ablation / A/B), cost & latency optimization |
| Agent Frameworks | LangChain, LangGraph, MCP protocol — self-built runtime in the first platform, LangGraph orchestration in the dual-stack platform |
| Testing | pytest, Requests, Allure, contract testing, data-driven cases, API automation |
| Delivery | Docker, Docker Compose, GitHub Actions, Git, Linux |

---

## Featured Projects

### [agent-runtime-rag-platform](https://github.com/QIUYI79/agent-runtime-rag-platform)

**Self-built Agent Runtime + privately deployable AI assistant (interview scenario) on a multi-tenant RAG service — 12-chapter engineering build, every module measured.**

- `packages/agent_runtime` — the engine: Tool Registry, decide–act loop, structured Decision validation, session memory, MCP switch with HTTP fallback, clarification interception, error taxonomy + idempotency + model fallback, prompt-injection guards, SSE step events, per-call cost logging.
- `services/kb-qa` — multi-tenant RAG service: JWT tenant isolation, Celery async ingestion, structure-aware + parent-child chunking, rerank / hybrid / HyDE switches, citation verification, true SSE streaming endpoint.
- `agents/interview_agent` — the assistant on top: knowledge QA + mock interviews with question bank and rubric scoring, browser chat page, privately deployable via Docker Compose.
- `evals/` + `docs/eval/` — frozen 45-task eval set, ablation raw data, A/B reports, trace waterfall and replay.

### [dualstack-multiagent-platform](https://github.com/QIUYI79/dualstack-multiagent-platform)

**Java + Python dual-stack multi-agent business assistant — Spring Boot enterprise layer (tenant / RBAC / session) with a LangGraph agent gateway. Both stacks live and integrated: HMAC-signed internal calls, cross-stack trace, acceptance-tested end to end.**

- `java-service` — Spring Boot 4.2.1 + MyBatis-Plus + MySQL 8: multi-tenant registration/login, JWT auth, BCrypt passwords.
- **Real RBAC:** `sys_role` / `sys_permission` / `sys_role_permission` tables, permission codes (`chat:use`, `kb:upload`, `kb:delete`, `user:manage`), `@RequirePermission` annotation + interceptor returning 401/403 — MEMBER uploading returns 403, verified.
- **Tenant isolation:** tenant derived only from JWT, request-body tenantId ignored; every query carries `tenant_id + user_id`, cross-tenant access returns 404 — verified with forged-id attack cases.
- Conversation/message persistence, unified `ApiResponse<T>`, global exception handling, parameter validation.
- `python-agent` — FastAPI + LangGraph Router / RAG / Tool / Review agents: model routing, LangChain loaders + structure-aware splitting, per-tenant Chroma collections, bge retrieval + rerank, MD5 ingest dedupe, AST-whitelisted tool execution.
- **Semantic citation verification:** three layers — citation exists, numbers in the sentence must appear in the cited source, embedding cosine above threshold; fabricated-number answers intercepted in self-test (true answer 0.9161 passes, 5→30 days fabrication blocked by number check), retry once then explicit refusal.
- **Web frontend + Docker:** static page served by Spring Boot (login / upload / chat / citation sources / verdict / trace), Docker Compose brings up MySQL + Java + Python in one command.
- **Dual-stack integration:** tenant injected from JWT only, HMAC-signed Java→Python calls (unsigned direct calls return 401), trace id propagated across stacks, conversations persisted in MySQL.

### [api-automation-framework](https://github.com/QIUYI79/api-automation-framework)

[![Python Test CI](https://github.com/QIUYI79/api-automation-framework/actions/workflows/python-test.yml/badge.svg)](https://github.com/QIUYI79/api-automation-framework/actions/workflows/python-test.yml)
[![Allure Report](https://img.shields.io/badge/Allure%20Report-live-brightgreen)](https://qiuyi79.github.io/api_auto_test/)

**API automation framework with a live Allure report in CI — the testing discipline behind the agent platform.**

- Session-scoped login fixture with automatic token injection.
- YAML data-driven test cases: add data, get a new case — no framework changes.
- Dual-ended assertions across HTTP responses and MySQL state.
- Request/response attachments in Allure; CI publishes the latest report to GitHub Pages.


