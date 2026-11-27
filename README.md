# Gleb Loktionov

**Python Backend & AI Engineer** · Moscow / Remote

I build asynchronous Python services with FastAPI, PostgreSQL, Redis, and aiogram, and integrate them with payment providers and enterprise systems.

I pair LLM tool calling, structured output, and real-time voice with deterministic business logic, explicit fallbacks, and automated tests.

[Telegram](https://t.me/glebsergeevichloktionov) · [Email](mailto:anakinfromthepast@gmail.com) · [X](https://x.com/glebloktionov)

## Selected Open-Source Projects

| Project | What It Solves & Architecture | Stack & Verification |
|---|---|---|
| **[presales-planner](https://github.com/Gleb-Sergeevich-Loktionov/presales-planner)**<br>[![CI](https://github.com/Gleb-Sergeevich-Loktionov/presales-planner/actions/workflows/ci.yml/badge.svg?branch=main&event=push)](https://github.com/Gleb-Sergeevich-Loktionov/presales-planner/actions/workflows/ci.yml) | Schedules work against dependencies, skills, and capacity. Telegram text and voice feed an 11-tool Claude loop or an intent parser, with a deterministic NetworkX DAG solver. | aiogram · FastAPI · PostgreSQL · Redis · Claude<br>Ruff · `mypy --strict` on the domain · 580 pytest unit tests in CI |
| **[notion-telegram-notifier](https://github.com/Gleb-Sergeevich-Loktionov/notion-telegram-notifier)**<br>[![CI](https://github.com/Gleb-Sergeevich-Loktionov/notion-telegram-notifier/actions/workflows/ci.yml/badge.svg?branch=main&event=push)](https://github.com/Gleb-Sergeevich-Loktionov/notion-telegram-notifier/actions/workflows/ci.yml) | Delivers Notion assignment and status changes to Telegram. Overlapping polls feed snapshot diffing and routing, with successful sends tracked in a six-table SQLite WAL store. | Notion REST API · aiogram · SQLite · Docker<br>197 pytest tests in CI |
| **[voice-agent](https://github.com/Gleb-Sergeevich-Loktionov/voice-agent)**<br>[![CI](https://github.com/Gleb-Sergeevich-Loktionov/voice-agent/actions/workflows/ci.yml/badge.svg?branch=main&event=push)](https://github.com/Gleb-Sergeevich-Loktionov/voice-agent/actions/workflows/ci.yml) | Qualifies leads over outbound SIP calls. An asyncio worker runs a per-call state machine, stores idempotent requests, and delivers HMAC-SHA256 webhooks with up to two retries by default. | FastAPI · OpenAI Realtime · SIP · PostgreSQL<br>46 pytest tests in CI |
| **[ai-redaktor](https://github.com/Gleb-Sergeevich-Loktionov/ai-redaktor)**<br>[![CI](https://github.com/Gleb-Sergeevich-Loktionov/ai-redaktor/actions/workflows/ci.yml/badge.svg?branch=main&event=push)](https://github.com/Gleb-Sergeevich-Loktionov/ai-redaktor/actions/workflows/ci.yml) | Proofreads Russian text and six file formats in Telegram. One Claude request per edit produces validated output for corrected Markdown and an itemized edit report. | python-telegram-bot · Claude · Pydantic · pandoc<br>33 pytest tests in CI |

## Production & Private Systems

- **Subscription & Promo-Code Telegram Service (Production)** — Python, aiogram, async SQLAlchemy, PostgreSQL (17 mapped tables, 13 Alembic migrations), Redis FSM, and APScheduler. RS256 bank webhook verification, HMAC redemption confirmation, idempotent renewal billing, and 486 pytest tests collected.
- **Autonomous Multi-Tool AI Agent Platform** — Python, SQLAlchemy, SQLite WAL (41 mapped tables), Playwright, and the Claude API. 28 registered tools, policy and human approval gates, isolated execution, audit trails, and 3,300 pytest tests collected.
- **Automated Marketplace Order & Ledger Engine** — Python, FastAPI, PostgreSQL (34 mapped tables, 40 Alembic migrations), Redis/ARQ, and Next.js. Double-entry ledger, HMAC-verified webhooks with deduplication, dead-letter reprocessing, and Prometheus/Grafana.
- **Two-Way Connector & Data Engine** — TypeScript, Hono, React, PostgreSQL, and Drizzle. Transactional outbox with `FOR UPDATE SKIP LOCKED`, HMAC-SHA256 webhooks, and bidirectional Kaiten sync.

## Core Stack

| Area | Technologies |
|---|---|
| Backend & Storage | Python 3.12 · FastAPI · aiogram 3 · PostgreSQL · SQLAlchemy 2 · Alembic · Redis · SQLite (WAL) · TypeScript |
| AI / LLM Engineering | Claude API · OpenAI API (Realtime, Structured Output) · Tool Calling · Prompt Caching · faster-whisper · MCP |
| Infra & Engineering | Docker · Docker Compose · GitHub Actions · pytest · ruff · mypy · Prometheus · Linux · Claude Code / Codex |

Curated bookmarks & research lists: [GitHub Stars](https://github.com/stars/Gleb-Sergeevich-Loktionov)
