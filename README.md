*Read this in other languages: [English](README.md), [Русский](README.ru.md).*

# 👋 Hi there! I'm Mikhail Abasov

**Full-Stack Developer & Architect · Python, Go, AI Agent Tooling**

I design and build scalable web applications, event-driven architectures, automated systems, and mechanical guardrails for AI coding agents.

---

### 🚀 Featured: [`codex-orchestrator`](https://github.com/CodexDLC/codex-orchestrator)

A single zero-dependency Go binary that enforces role boundaries, minimal diffs, and quota-safe execution across OpenAI Codex Desktop, CLI, and IDE via native lifecycle hooks:

* **Role separation & warm-agent reuse**: `researcher`, `executor`, `specialist`, `expert`, and `reviewer` — lead stays read-only on source code while editing/moving `*.md` freely (except `AGENTS.md`/`SKILL.md`).
* **Real-snapshot Stop-gate**: compares SHA-256 file snapshots instead of tool counters, ignoring no-ops and Markdown-only edits.
* **Ponytail minimal-diff & dependency gate**: blocks unapproved new package installs (`pip`, `npm`, `go get`, etc.) until justified and approved via `/allow-deps`, and injects `[Diff Summary]` telemetry for `reviewer`.
* **Runaway loop guardrails**: caps per-prompt subagent spawns and optional guarded swarm waves so agents don't burn weekly quotas in loops.

---

### 🔭 The Codex Ecosystem ([Codex Hub](https://codexdlc.github.io/codex-docs/))

A modular open-source Python stack designed for clean, production-ready applications:

* **[`codex-core`](https://github.com/CodexDLC/codex-core) & [`codex-platform`](https://github.com/CodexDLC/codex-platform)**: The foundation — DTOs, settings, background workers, event streams, and Redis plumbing.
* **[`codex-django`](https://github.com/CodexDLC/codex-django) & [`codex-services`](https://github.com/CodexDLC/codex-services)**: Runtime integrations and high-level business logic separation for scalable Django backends.
* **[`codex-ai`](https://github.com/CodexDLC/codex-ai)**: Provider-agnostic LLM abstractions and clean AI integration surfaces.
* **[`codex-bot`](https://github.com/CodexDLC/codex-bot)**: An advanced, Aiogram-based bot framework for Telegram product automations.
* **[`codex-django-cli`](https://github.com/CodexDLC/codex-django-cli)**: Scaffolding and developer workflow automation.

---

### 🎮 Side Project

In my spare time, I'm building and running a **live browser MMORPG** (private repository, running in production) powered by the Codex Python ecosystem.

---

### 💻 Tech Stack

<div align="center">
  <img src="https://skillicons.dev/icons?i=go,python,django,fastapi,postgres,redis,docker,githubactions,js,html,css,git&theme=dark" alt="My Tech Stack" />
</div>

* **Languages & Backend:** Go, Python (Django, FastAPI), SQL (PostgreSQL), Redis.
* **AI & Agent Tooling:** Codex lifecycle hooks, LLM abstractions, multi-agent orchestration.
* **Architecture & Bots:** Clean Architecture, Event-driven systems, Aiogram 3.x.
* **DevOps & Frontend:** Docker, Docker Compose, GitHub Actions (CI/CD), Nginx, HTMX.

---

### 📊 GitHub Stats

<div align="center">
  <img src="https://streak-stats.demolab.com?user=CodexDLC&theme=tokyonight&hide_border=true" alt="Streak Stats" />
</div>

---

### 🤝 Let's Connect

<p align="left">
  <a href="https://t.me/NeaAvalon" target="_blank">
    <img src="https://img.shields.io/badge/Telegram-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram"/>
  </a>
  <a href="mailto:primecodex@gmail.com" target="_blank">
    <img src="https://img.shields.io/badge/Gmail-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Gmail"/>
  </a>
</p>
