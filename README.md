# Hi, I'm kbob 👋

[![Typing SVG](https://readme-typing-svg.demolab.com?font=Fira+Code\&size=24\&pause=1000\&duration=2800\&width=650\&lines=Backend+%26+AI+Agent+Engineer;Building+agents+that+remember.;Memory+%C2%B7+Multi-Agent+%C2%B7+Backend+Reliability\&repeat=true)](https://git.io/typing-svg)

> **Build systems that survive the demo.**

目前主要关注 **AI Agent、长期记忆、多智能体协作与后端可靠性工程**。

---

## 🧠 What I'm Building

### Pi × TencentDB Agent Memory

A native Pi adapter for **durable cross-session memory and reusable skill learning**.

* L0–L3 bounded memory recall
* Durable capture & offline recovery
* Cross-process lease and retry
* Skill learning → Pi native Skills
* Branch isolation & fail-open design
* Unit tests + real Pi / MemoryCore E2E verification

**Original PR:** [TencentCloud/TencentDB-Agent-Memory#1070](https://github.com/TencentCloud/TencentDB-Agent-Memory/pull/1070) — closed, as the project adopted the proxy-first Pi integration in [#1126](https://github.com/TencentCloud/TencentDB-Agent-Memory/pull/1126).

At the maintainers' invitation, I'm continuing the non-overlapping work as four independent follow-up contributions targeting `feat/server_team`:

* [#1391 — Durable outbox](https://github.com/TencentCloud/TencentDB-Agent-Memory/issues/1391): atomic leases, at-least-once delivery, and dead-letter isolation, aligned with the idempotency contract in #1142.
* [#1392 — `/tree` branch isolation](https://github.com/TencentCloud/TencentDB-Agent-Memory/issues/1392): dedicated memory identities via the `tdai-memory/branch@1` marker to prevent cross-branch contamination.
* [#1393 — `/tdai-memory-forget`](https://github.com/TencentCloud/TencentDB-Agent-Memory/issues/1393): interactive memory deletion with a redacted preview and explicit confirmation.
* [#1394 — Skill capture & sync](https://github.com/TencentCloud/TencentDB-Agent-Memory/issues/1394): five-role capture pipeline and `/tdai-memory-sync-skills`, preserving user-authored skills.

---

### 🤖 AgentDrivenCompetBench

A multi-agent competitive intelligence system built around a real **QA feedback loop** instead of a linear Agent pipeline.

`LangGraph` · `FastAPI` · `Vue 3` · `Pydantic` · `SSE` · `Langfuse`

```text
Discovery → Collector → Analyst → Writer → QA
                                      ↓
                          Pass / Revise / HITL
```

Focus:

* Multi-Agent orchestration
* QA-driven iterative revision
* Evidence traceability
* Human-in-the-loop
* LLM observability

---

### 🌌 LuminaCampus-AI

An AI application exploring the combination of **backend systems, Agent runtimes and knowledge retrieval**.

`Java` · `Spring Boot` · `Python` · `FastAPI` · `GraphRAG` · `Neo4j`

---

## 🔭 What I Care About

```text
Agent Memory        ████████████████████
Multi-Agent         ██████████████████░░
Backend Engineering ██████████████████░░
RAG / GraphRAG      ████████████████░░░░
Observability       ███████████████░░░░░
```

* 🧠 Agent Memory & Context Engineering
* 🤖 Multi-Agent Systems
* ⚙️ Backend Reliability
* 🔎 RAG / GraphRAG
* 📊 LLM Observability
* 🛠️ Open Source Engineering

---

## 🛠 Tech Stack

**Backend**

`Java` `Spring Boot` `Python` `FastAPI` `MySQL` `PostgreSQL`

**AI / Agent**

`LangGraph` `GraphRAG` `Langfuse` `Pydantic`

**Engineering**

`TypeScript` `Git` `GitHub Actions` `SSE`

---

## ✍️ Writing

偶尔记录真实开发过程中遇到的问题，而不只是整理 API：

* Agent Memory / Context Engineering
* Multi-Agent 架构与可靠性
* RAG / GraphRAG
* 分布式系统
* 后端工程实践

---

### Keep building. Keep shipping.
