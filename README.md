<div align="center">
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0F2027,50:203A43,100:2C5364&height=220&section=header&text=Zhang%20Haoyang&fontSize=56&fontColor=ffffff&animation=fadeIn&fontAlignY=36&desc=AI%20Agent%20Engineering%20%C2%B7%20RAG%20Systems%20%C2%B7%20Python%20%26%20Java&descAlignY=58&descSize=18" width="100%"/>

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=22&pause=900&color=2EA6FF&center=true&vCenter=true&width=760&lines=Building+Agent+Runtime+%26+RAG+Systems;Measured%2C+Not+Guessed%3A+Ablation-Driven+Design;191+Tests+%C2%B7+CI+%C2%B7+Docker+%C2%B7+MCP+%C2%B7+SSE;Open+to+AI+%2F+Agent+Development+Internships" alt="Typing introduction"/>

<br/>

<img src="https://skillicons.dev/icons?i=python,fastapi,java,spring,mysql,redis,docker,git,githubactions,linux&theme=dark&perline=10" alt="Tech stack icons"/>

<br/><br/>

<img src="https://img.shields.io/badge/RAG-6A5ACD?style=for-the-badge" alt="RAG"/>
<img src="https://img.shields.io/badge/Agent_Runtime-1F6FEB?style=for-the-badge" alt="Agent Runtime"/>
<img src="https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white" alt="LangChain"/>
<img src="https://img.shields.io/badge/LangGraph-1C3C3C?style=for-the-badge" alt="LangGraph"/>
<img src="https://img.shields.io/badge/MCP-000000?style=for-the-badge" alt="MCP"/>
<img src="https://img.shields.io/badge/SSE_Streaming-FF6B35?style=for-the-badge" alt="SSE"/>
<img src="https://img.shields.io/badge/Chroma-FF6B6B?style=for-the-badge" alt="Chroma"/>
<img src="https://img.shields.io/badge/pytest-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white" alt="pytest"/>

</div>

---

## 👋 About Me

<table>
<tr>
<td width="62%" valign="top">

**I build agent systems end-to-end** — a self-built Agent Runtime (decide–act loop, tool registry, verifier, session memory, MCP switch), a multi-tenant RAG service, and a privately deployable AI assistant for interview scenarios, in one monorepo.

**Every design choice is measured.** Retrieval strategy, tool granularity, prompt variants — each decided by ablation data, not intuition.

**Open to:** AI Application / Agent Development internships — class of 2028, 6 months, 5+ days/week, Hangzhou / Shanghai preferred.

</td>
<td width="38%" valign="top">

```yaml
focus: Agent Runtime · RAG · Evaluation
building: agent-runtime-rag-platform
tests: 191 root + 172 service
deploy: Docker Compose · CI
stack: Python · Java · FastAPI · Spring
```

</td>
</tr>
</table>

<div align="center">

| 🎯 Retrieval Ablation | 🛠 Tool Selection | ✅ Engineering |
|:---:|:---:|:---:|
| hit@3 **46.7% → 66.7%** | **100%** on two models | **191 + 172** tests passing |
| 11 configs, MRR **0.7083** | 30 tasks, DeepSeek-V3 + Qwen2.5-7B | CI · Docker · Contract tests |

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
- **Testing as a differentiator:** Pytest + Allure framework, YAML data-driven cases, dual-ended HTTP + MySQL assertions, GitHub Actions CI publishing the Allure report.

---

## Tech Stack

| Layer | Stack |
| --- | --- |
| Languages | Python, Java, SQL |
| Backend | FastAPI, Spring Boot, Pydantic, SQLAlchemy, MyBatis, JWT, Celery, Redis, MySQL |
| AI / Agent | RAG, Chroma, embeddings, rerank, hybrid retrieval, Tool Registry, Function Calling, decide–act loop (ReAct), planning, memory & context management, citation verification, hallucination control, prompt engineering, structured output, SSE streaming, LLM evaluation (hit@k / MRR / ablation / A/B), cost & latency optimization |
| Agent Frameworks | LangChain, LangGraph, MCP protocol — self-built runtime in the core path, framework orchestration in the next dual-stack build |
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

### [api-automation-framework](https://github.com/QIUYI79/api-automation-framework)

[![Python Test CI](https://github.com/QIUYI79/api-automation-framework/actions/workflows/python-test.yml/badge.svg)](https://github.com/QIUYI79/api-automation-framework/actions/workflows/python-test.yml)
[![Allure Report](https://img.shields.io/badge/Allure%20Report-live-brightgreen)](https://qiuyi79.github.io/api_auto_test/)

**API automation framework with a live Allure report in CI — the testing discipline behind the agent platform.**

- Session-scoped login fixture with automatic token injection.
- YAML data-driven test cases: add data, get a new case — no framework changes.
- Dual-ended assertions across HTTP responses and MySQL state.
- Request/response attachments in Allure; CI publishes the latest report to GitHub Pages.


---

<div align="center">

<img src="https://github-readme-stats.vercel.app/api?username=QIUYI79&show_icons=true&theme=tokyonight&hide_border=true&hide=rank&bg_color=0D1117" height="165" alt="GitHub stats"/>
<img src="https://github-readme-stats.vercel.app/api/top-langs/?username=QIUYI79&layout=compact&theme=tokyonight&hide_border=true&bg_color=0D1117" height="165" alt="Top languages"/>

<br/>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:2C5364,50:203A43,100:0F2027&height=90&section=footer" width="100%"/>

</div>
