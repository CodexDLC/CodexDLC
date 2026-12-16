*Читать на других языках: [English](README.md), [Русский](README.ru.md).*

# 👋 Привет! Я Михаил Абасов

**Full-Stack Developer & Architect · Python, Go, AI Agent Tooling**

Я проектирую масштабируемые веб-приложения, событийно-ориентированные архитектуры, автоматизированные системы и механические предохранители для AI-агентов разработки.

---

### 🚀 Главный проект: [`codex-orchestrator`](https://github.com/CodexDLC/codex-orchestrator)

Один Go-бинарник без внешних зависимостей, который через lifecycle-хуки OpenAI Codex (Desktop, CLI, IDE) задаёт жёсткие границы ролей, минимальные диффы и защиту квоты:

* **Разделение ролей и переиспользование прогретых агентов**: `researcher`, `executor`, `specialist`, `expert` и `reviewer` — ведущий остаётся в read-only для кода, но свободно правит/переносит `*.md` (кроме `AGENTS.md`/`SKILL.md`).
* **Stop-хук по реальному снимку**: сверяет SHA-256 снимки файлов вместо счётчиков, игнорируя холостые команды и правки только в Markdown.
* **Ponytail-дисциплина и гейт зависимостей**: блокирует несогласованную установку новых пакетов (`pip`, `npm`, `go get` и т.д.) до обоснования и команды `/allow-deps`, а `reviewer` получает авто-сводку `[Diff Summary]`.
* **Защита от зацикливания роёв**: ограничивает число новых субагентов на запрос и волны опциональных защищённых роёв, чтобы агенты не сжигали недельную квоту в циклах.

---

### 🔭 Экосистема Codex ([Codex Hub](https://codexdlc.github.io/codex-docs/))

Модульный open-source Python стек для быстрой разработки надёжных production-ready приложений:

* **[`codex-core`](https://github.com/CodexDLC/codex-core) & [`codex-platform`](https://github.com/CodexDLC/codex-platform)**: Фундамент — DTO, настройки, фоновые воркеры, потоки событий и работа с Redis.
* **[`codex-django`](https://github.com/CodexDLC/codex-django) & [`codex-services`](https://github.com/CodexDLC/codex-services)**: Интеграция среды выполнения и разделение бизнес-логики для масштабируемых Django-бэкендов.
* **[`codex-ai`](https://github.com/CodexDLC/codex-ai)**: Независимые от провайдеров абстракции LLM и чистые интерфейсы интеграции ИИ.
* **[`codex-bot`](https://github.com/CodexDLC/codex-bot)**: Продвинутый фреймворк на базе Aiogram для автоматизации Telegram-продуктов.
* **[`codex-django-cli`](https://github.com/CodexDLC/codex-django-cli)**: Инструменты генерации и автоматизации разработки.

---

### 🎮 Пет-проект

В свободное от работы время развиваю **браузерную MMORPG** (приватный репозиторий, проект уже работает в продакшене) на базе Python-экосистемы Codex.

---

### 💻 Технологический стек

<div align="center">
  <img src="https://skillicons.dev/icons?i=go,python,django,fastapi,postgres,redis,docker,githubactions,js,html,css,git&theme=dark" alt="Мой стек технологий" />
</div>

* **Языки и Backend:** Go, Python (Django, FastAPI), SQL (PostgreSQL), Redis.
* **AI и инструменты для агентов:** lifecycle-хуки Codex, абстракции LLM, оркестрация субагентов.
* **Архитектура и боты:** Clean Architecture, Event-driven systems, Aiogram 3.x.
* **DevOps и Frontend:** Docker, Docker Compose, GitHub Actions (CI/CD), Nginx, HTMX.

---

### 📊 Статистика профиля

<div align="center">
  <img src="https://streak-stats.demolab.com?user=CodexDLC&theme=tokyonight&hide_border=true" alt="Статистика" />
</div>

---

### 🤝 Связаться со мной

<p align="left">
  <a href="https://t.me/NeaAvalon" target="_blank">
    <img src="https://img.shields.io/badge/Telegram-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram"/>
  </a>
  <a href="mailto:primecodex@gmail.com" target="_blank">
    <img src="https://img.shields.io/badge/Gmail-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Gmail"/>
  </a>
</p>
