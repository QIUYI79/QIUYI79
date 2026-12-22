<h1 align="center">Python · AI Application Development · Test Engineering</h1>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=22&pause=900&center=true&vCenter=true&width=680&lines=Python+%2F+AI+Application+Development;Building+RAG+%26+Agent+Systems;Testing%2C+Evaluation+%26+Reliability" alt="Typing introduction">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white" alt="FastAPI">
  <img src="https://img.shields.io/badge/Pydantic-E92063?style=for-the-badge&logo=pydantic&logoColor=white" alt="Pydantic">
  <img src="https://img.shields.io/badge/SQLAlchemy-D71F00?style=for-the-badge&logo=sqlalchemy&logoColor=white" alt="SQLAlchemy">
  <img src="https://img.shields.io/badge/Chroma-FF6B6B?style=for-the-badge" alt="Chroma">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/RAG-6A5ACD?style=for-the-badge" alt="RAG">
  <img src="https://img.shields.io/badge/Agent-Runtime-1F6FEB?style=for-the-badge" alt="Agent Runtime">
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

- **Focus:** Python backend and AI application development — building RAG and agent systems with clear service boundaries and solid automated tests.
- **Building:** [`kb-qa-monorepo`](https://github.com/QIUYI79/kb-qa-monorepo) — a multi-tenant RAG service, a shared agent runtime, and an interview agent in one repository.
- **Engineering interests:** agent runtime design, retrieval quality, citation verification, contract testing, and CI-backed test automation.
- **Open to:** internship opportunities in AI application development, Python backend, and test automation.

---

## Highlights

- **Multi-service agent platform:** split `kb-qa` into a FastAPI RAG service, a reusable `agent_runtime` package (Tool Registry, decide–act loop, fast-path router, verifier), and an `interview_agent` service — each independently testable and connected through explicit HTTP contracts.
- **Security and correctness:** JWT-based multi-tenant isolation, citation verification with a refusal path, and **100+ automated tests** across unit, service, and cross-service contract layers.
- **Test automation in CI:** Pytest + Allure framework with GitHub Actions running on every push and auto-publishing the Allure report to GitHub Pages.

---

## Tech Stack

| Layer | Stack |
| --- | --- |
| Languages | Python, SQL |
| Backend | FastAPI, Pydantic, SQLAlchemy, JWT, Celery, Redis |
| AI / Agent | Chroma, RAG, Tool Registry, Agent Runtime, citation verification |
| Testing | pytest, Requests, Allure, contract testing, MySQL consistency checks |
| Delivery | Docker Compose, GitHub Actions, Git |

---

## Featured Projects

### [kb-qa-monorepo](https://github.com/QIUYI79/kb-qa-monorepo)

**Multi-tenant RAG platform + reusable agent runtime + interview agent.**

- `services/kb-qa` — FastAPI RAG service with JWT tenant isolation, document ingestion, retrieval, and citation verification.
- `packages/agent_runtime` — Tool Registry, decide–act loop, fast-path router, verifier, and HTTP client.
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