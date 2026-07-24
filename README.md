# Hi, I'm Timofey 👋

**Backend & DevOps Engineer** — C# / .NET, ASP.NET Core, Docker, Kubernetes, CI/CD
📍 Batumi, Georgia · Open to remote / B2B contract work

I build and operate backend systems end-to-end — from the services themselves to the
Kubernetes clusters, CI/CD pipelines, and monitoring stacks that ship and run them.
4 years owning production infrastructure end-to-end, including a 90%+ deployment-time
reduction and a zero-downtime migration. Lately I've been building local-first AI agents
on the side, and I'm moving toward platform/infrastructure engineering with Go.

- 🔭 Currently building: local-first AI agents (email triage, video summarization)
- 🌱 Currently learning: Go, for platform/infra engineering
- 💬 Ask me about: .NET/C#, Docker, Kubernetes, CI/CD, self-hosted infra
- 📫 Reach me: [LinkedIn](https://www.linkedin.com/in/timofey-borozdin) · Batumi, Georgia (open to remote/B2B)

---

## 🛠️ Stack

![C#](https://img.shields.io/badge/C%23-239120?style=flat&logo=csharp&logoColor=white)
![.NET](https://img.shields.io/badge/.NET-512BD4?style=flat&logo=dotnet&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat&logo=kubernetes&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat&logo=prometheus&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat&logo=next.js&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)

---

## 📌 Featured projects

### [📧 email-agent](https://github.com/tim1100011/email-agent)
AI-powered email agent for Gmail and Outlook: polls both inboxes, drafts replies with an
LLM (Claude / GPT-4o / Ollama), and auto-labels/organizes messages — all through a
human-in-the-loop Streamlit dashboard. **No email is ever sent without explicit approval.**

- OAuth 2.0 for both providers, refresh tokens Fernet-encrypted at rest
- Incremental polling via provider-native cursors (Gmail `historyId`, Outlook `deltaLink`) + idempotent full-inbox backfill
- FastAPI + APScheduler backend, Streamlit review UI, SQLite/Postgres, 40-test pytest suite

`Python` `FastAPI` `Streamlit` `OAuth2` `Docker`

### [🎬 video-summarizer](https://github.com/tim1100011/video-summarizer)
Turns a YouTube link or an uploaded/recorded audio file into a structured Markdown
summary — fully local by default (LM Studio), pointable at any OpenAI-compatible endpoint.
Ships as both a single-file CLI and a full web app.

- Hexagonal/ports-and-adapters backend: domain logic depends only on `Protocol` interfaces, zero framework coupling, fully testable with in-memory fakes
- FastAPI + RQ worker (shared use-case code across both processes) + Next.js/TypeScript frontend, in-browser screen recording via `MediaRecorder`
- Postgres, Redis, Docker Compose, CI on every push (backend + frontend, lint/type-check/test)

`Python` `TypeScript` `FastAPI` `Next.js` `Docker` `Postgres`

<!--
---

## 📈 GitHub stats

![Timofey's GitHub stats](https://github-stats-extended.vercel.app/api?username=tim1100011&show_icons=true&theme=default&hide_border=true)
-->
