<!-- ============================ HEADER ============================ -->
<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:8B5CF6,50:6366F1,100:22D3EE&height=190&section=header&text=Gleb%20Loktionov&fontSize=46&fontColor=ffffff&fontAlignY=38&animation=fadeIn&desc=Python%20Backend%20%26%20AI%20Engineer&descSize=20&descAlignY=60" alt="Gleb Loktionov — Python Backend & AI Engineer" />

# Gleb Loktionov — Python Backend & AI Engineer

Async Python services, deterministic state machines, relational data modeling, and reliable LLM integrations (tool calling, structured output, Realtime API).

**Contact:**
<a href="mailto:anakinfromthepast@gmail.com"><img src="https://img.shields.io/badge/Email-0D1117?style=flat-square&logo=gmail&logoColor=EC4899" alt="Email" /></a>
<a href="https://t.me/glebsergeevichloktionov"><img src="https://img.shields.io/badge/Telegram-0D1117?style=flat-square&logo=telegram&logoColor=22D3EE" alt="Telegram" /></a>

---

## Tech Stack

- **Backend & Data:** `Python 3.12` · `FastAPI` · `aiogram 3` · `PostgreSQL` · `SQLAlchemy 2` · `Alembic` · `Redis` · `SQLite (WAL)`
- **AI / LLM Engineering:** `Claude API` · `OpenAI API (Realtime, Structured Output)` · `Tool Calling` · `Prompt Caching` · `faster-whisper` · `MCP`
- **Infra & Quality:** `Docker` · `Docker Compose` · `GitHub Actions` · `pytest` · `ruff` · `mypy` · `Linux`
- **AI-Assisted Workflow:** `Claude Code` · `Codex` *(spec-driven development, automated tests & code review)*

---

## Featured Projects

- **[presales-planner](https://github.com/Gleb-Sergeevich-Loktionov/presales-planner)** &nbsp;[![CI](https://github.com/Gleb-Sergeevich-Loktionov/presales-planner/actions/workflows/ci.yml/badge.svg)](https://github.com/Gleb-Sergeevich-Loktionov/presales-planner/actions/workflows/ci.yml) <br/> Telegram bot + FastAPI admin for team capacity scheduling: NetworkX DAG critical-path solver, Claude Sonnet 11-tool agent + Haiku intent parser with deterministic regex fallback, local faster-whisper STT, PostgreSQL/Alembic (17 tables), Redis FSM, 580 unit tests (663 total) + `ruff` & `mypy --strict` CI. <br/><sub>`Python 3.12` · `FastAPI` · `aiogram 3` · `PostgreSQL` · `SQLAlchemy 2` · `Alembic` · `Redis` · `NetworkX` · `Claude` · `faster-whisper`</sub>
- **[notion-telegram-notifier](https://github.com/Gleb-Sergeevich-Loktionov/notion-telegram-notifier)** &nbsp;[![CI](https://github.com/Gleb-Sergeevich-Loktionov/notion-telegram-notifier/actions/workflows/ci.yml/badge.svg)](https://github.com/Gleb-Sergeevich-Loktionov/notion-telegram-notifier/actions/workflows/ci.yml) <br/> Async Notion → Telegram notification service for teams on Notion guest seats: overlap-window incremental polling, SQLite WAL transactional deduplication, `Retry-After` rate-limit backoff, SHA-256 invite onboarding, non-root Docker healthcheck, 197 tests. <br/><sub>`Python 3.12` · `aiogram 3` · `Notion API` · `SQLite (WAL)` · `aiosqlite` · `Docker`</sub>
- **[voice-agent](https://github.com/Gleb-Sergeevich-Loktionov/voice-agent)** &nbsp;[![CI](https://github.com/Gleb-Sergeevich-Loktionov/voice-agent/actions/workflows/ci.yml/badge.svg)](https://github.com/Gleb-Sergeevich-Loktionov/voice-agent/actions/workflows/ci.yml) <br/> Outbound voice lead-qualification service: FastAPI, OpenAI Realtime API & SIP adapter, per-call locked state machine, DB-level idempotency (`UNIQUE` + `ON CONFLICT DO NOTHING`), HMAC-SHA256 signed webhooks with retries, PII phone log masking, mock QA console + 46 core/API tests. <br/><sub>`Python 3.12` · `FastAPI` · `PostgreSQL` · `asyncpg` · `OpenAI Realtime` · `SIP` · `WebSockets` · `Docker`</sub>
- **[ai-redaktor](https://github.com/Gleb-Sergeevich-Loktionov/ai-redaktor)** &nbsp;[![CI](https://github.com/Gleb-Sergeevich-Loktionov/ai-redaktor/actions/workflows/ci.yml/badge.svg)](https://github.com/Gleb-Sergeevich-Loktionov/ai-redaktor/actions/workflows/ci.yml) <br/> Stateless Russian proofreading & style-editing Telegram bot: Anthropic Claude structured output with raw JSON Schema fallback, ephemeral prompt caching, pandoc document extraction (`.docx`/`.odt`/`.rtf`), `ALLOWED_USER_IDS` access guard, non-root Docker + 33-test CI. <br/><sub>`Python 3.12` · `python-telegram-bot` · `Anthropic Claude` · `Pydantic` · `pandoc` · `Docker`</sub>

---

## What I research & collect

I spend real time mapping the dev & AI-tooling landscape and sorting what's worth keeping into curated lists I actually use:

<a href="https://github.com/stars/Gleb-Sergeevich-Loktionov/lists/ai-agents"><img src="https://img.shields.io/badge/AI_Agents-68-8B5CF6?style=flat-square" alt="AI Agents list" /></a>
<a href="https://github.com/stars/Gleb-Sergeevich-Loktionov/lists/developer-tools"><img src="https://img.shields.io/badge/Developer_Tools-31-6366F1?style=flat-square" alt="Developer Tools list" /></a>
<a href="https://github.com/stars/Gleb-Sergeevich-Loktionov/lists/networking-vpn"><img src="https://img.shields.io/badge/Networking_VPN-24-22D3EE?style=flat-square" alt="Networking VPN list" /></a>
<a href="https://github.com/stars/Gleb-Sergeevich-Loktionov/lists/security-reverse-engineering"><img src="https://img.shields.io/badge/Reverse_Engineering-21-8B5CF6?style=flat-square" alt="Reverse Engineering list" /></a>
<a href="https://github.com/stars/Gleb-Sergeevich-Loktionov/lists/game-technology"><img src="https://img.shields.io/badge/Game_Tech-16-6366F1?style=flat-square" alt="Game Tech list" /></a>
<a href="https://github.com/stars/Gleb-Sergeevich-Loktionov/lists/data-engineering"><img src="https://img.shields.io/badge/Data_Engineering-16-22D3EE?style=flat-square" alt="Data Engineering list" /></a>

<a href="https://github.com/stars/Gleb-Sergeevich-Loktionov?tab=stars"><img src="https://img.shields.io/badge/Browse%20all%20my%20stars-0D1117?style=for-the-badge&logo=github&logoColor=22D3EE" alt="all stars" /></a>

<!-- ============================ FOOTER ============================ -->
<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:22D3EE,50:6366F1,100:8B5CF6&height=110&section=footer" alt="" />
