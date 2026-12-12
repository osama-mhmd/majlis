# Majlis / مجلس

A private, Arabic-first learning management system for a single mosque study circle — courses (lesson series), lesson recordings, transcripts, enrollment, exams, grading, and a per-course RAG chatbot that answers only from what the sheikh actually said.

Majlis is **not** a public platform: teachers are invite-only, students self-sign up but join courses only through temporary codes and teacher approval.

## Features

- **Identity & enrollment** — email-verified signup, JWT access/refresh, password reset, teacher invites, per-course join codes (expiry/uses/revoke), pending → approved/rejected/blocked transitions, platform bans.
- **Courses & lessons** — a course is one lesson series (optionally built around a single book); a lesson is one recording session with audio, pages range, and voice/book transcripts stored as Postgres text.
- **Media** — browser-to-R2 presigned uploads with byte-range streaming, plus PDF/image handouts (100MB cap). Automatic voice transcription via a Celery worker (Groq Whisper), captions, and book-passage explanation links.
- **Exams & grades** — MCQ / True-False / essay questions, attempts with duration/windows/limits and autosaved drafts, auto-grading plus manual essay grading, configurable result visibility, gradebook with CSV export.
- **AI chat** — transcript chunking/indexing into Qdrant per course, Arabic-first answers with lesson + pages citations, daily quota, caching, and a graceful “AI busy” refusal. LLM keys live Fernet-encrypted in Postgres with round-robin rotation.
- **Arabic-first UI** — RTL responsive React SPA, localized error details, no native app.

## Tech stack

| Layer | Choices |
| --- | --- |
| Backend | Python 3.14, FastAPI 0.141, async SQLAlchemy, Alembic, Celery |
| Data | Postgres 18, Redis 8, Qdrant 1.19 |
| Frontend | React 19, TypeScript, Vite, TanStack Query, Tailwind CSS 4 |
| Media | Cloudflare R2 (S3-compatible, presigned URLs) |
| AI | Groq / OpenRouter (generation), Gemini (embeddings), vault-rotated free tiers |
| Tooling | `uv` + Ruff (`ty`) for backend, Bun + Vitest + Playwright for frontend |
| Deploy | Docker Compose; production: Heroku (API + worker), Cloudflare Pages (SPA) |

## Repository layout

```
backend/            FastAPI app, Alembic migrations, Celery worker, tests
frontend/           React SPA, i18n (Arabic-first), unit + Playwright tests
infra/              docker-compose.yml and nginx reverse proxy config
design-system/      UI design assets
docs/
  architecture.md   Architecture, structure, ERD
  adr/              Architecture decision records
  ops/runbook.md    Production operator runbook
  agents/           Agent workflow docs
  spec.md           Product specification
CONTEXT.md          Domain glossary — read this before changing behavior
.scratch/           Local issue tracker (markdown)
excalidraw/         Architecture / ERD / structure diagrams
heroku.yml          Production API + worker container definition
```

## Quick start (Docker Compose)

Prerequisites: Docker, plus an R2 bucket if you want uploads to work.

```bash
cp backend/.env.example infra/.env   # then fill in the values you need
docker compose -f infra/docker-compose.yml up --build
```

- App: http://localhost:8080
- API: http://localhost:8000 (docs at `/docs` only when `APP_ENV=dev`)
- Mailpit (captured email): http://localhost:8025
- Qdrant: http://localhost:6333

The compose stack runs Postgres, Redis, Qdrant, Mailpit, the API, the Celery worker, the frontend, and an nginx reverse proxy. Migrations run automatically on API start.

## Local development

### Backend

```bash
cd backend
uv sync
cp .env.example .env                # configure DATABASE_URL, secrets, etc.
uv run alembic upgrade head
uv run uvicorn app.main:app --reload
```

Requires a running Postgres (and Redis for rate limiting/caching). Tests run against a real Postgres database named `majlis_test`, never SQLite:

```bash
createdb majlis_test
cd backend
uv run pytest                      # full suite
uv run pytest tests/test_auth.py   # single file during development
uv run ruff check .
uv run ty check
```

### Frontend

```bash
cd frontend
bun install
bun run dev          # http://localhost:5173
bun run test         # Vitest
bun run lint         # Oxlint
bun run typecheck    # tsc
bun run e2e          # Playwright
```

Set `VITE_API_URL` (defaults to same-origin `/api/v1`; use `http://localhost:8000/api/v1` for the Vite dev server).

## Configuration

All backend settings are environment variables; see `backend/.env.example`. Notable ones:

- `DATABASE_URL`, `REDIS_URL`, `SECRET_KEY` — core infrastructure and JWT signing.
- `MASTER_ENCRYPTION_KEY` — Fernet master key for the LLM key vault (the only provider secret in env; provider keys live in the DB).
- `S3_*` — R2 endpoint, credentials, bucket, and signed-URL lifetimes.
- `SMTP_*` — Mailpit locally, Resend in production.
- `ADMIN_EMAIL` / `ADMIN_PASSWORD` — seeds the first verified admin on startup.
- `RATE_LIMIT_*`, `APP_ENV`, `CORS_ORIGINS` — rate limits, docs exposure, and allowed origins.

Generate a master key with:

```bash
python -c "from cryptography.fernet import Fernet; print(Fernet.generate_key().decode())"
```

## Testing conventions

- Behavior tests at seams (auth, enrollment, content, storage, assessment, knowledge) with fakes at the R2/LLM boundary — no network in unit tests.
- Tests run on Postgres (`majlis_test`) and are isolated per test.
- Migrations: models → `autogenerate` → review/fix (especially PG enums) → `upgrade head` → test; prove reversibility.

## Documentation

- `CONTEXT.md` — domain glossary (canonical terms).
- `docs/architecture.md` — architecture, structure, ERD.
- `docs/adr/` — decisions and their rationale.
- `docs/ops/runbook.md` — deploy, rollback, backup, restore, rotation.
- `.scratch/majlis-v1/spec.md` — stack pins and behavior contracts.
- `AGENTS.md` — contribution rules for agents and humans.

## Deployment

- **API + worker** ship to Heroku from `heroku.yml` (`backend/Dockerfile`, `alembic upgrade head` release phase).
- **Frontend** publishes to Cloudflare Pages via `.github/workflows/pages-deploy.yml` on every push to `main`.
- Data: Heroku Postgres (PGBackups), Heroku Key-Value Store (Redis), Cloudflare R2 for media.

See `docs/ops/runbook.md` for the full procedure.

## Team

- Mahmoud El Saeed Mohammed --> **Leader** *Backend and AI*
- Ahmed Hany Elkady
- Osama Mohammed Mostafa
- Mahmoud Mohammed Shabbour
- Mahmoud Ahmed Assy --> **Product Manager** 
