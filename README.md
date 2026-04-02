# FairHire.ai

AI-powered recruiting platform for asynchronous interviews, candidate evaluation, and applicant practice workflows.

This repository is a full-stack monorepo with:

- Next.js frontend for public pages, applicant flows, and HR dashboards
- FastAPI backend with JWT auth, job/candidate/interview APIs, AI integrations, and background workers
- Architecture and design artifacts in Mermaid/Excalidraw formats

## Repository Layout

```text
.
|- frontend/   # Next.js 16 + React 19 application
|- backend/    # FastAPI + SQLAlchemy + Celery services
|- design/     # Architecture diagrams and flow docs
|- AGENTS.md   # Coding-agent operating rules for this repo
|- README.md   # You are here
```

## Tech Stack

### Frontend

- Next.js 16 (App Router)
- React 19 + TypeScript
- Tailwind CSS
- TanStack Query
- Zustand

### Backend

- FastAPI
- SQLAlchemy (async)
- PostgreSQL (primary datastore)
- Redis + Celery (async/background jobs)
- Pydantic Settings for configuration
- Optional AI providers: Gemini, OpenAI, Anthropic

## Current Capabilities

The codebase currently includes:

- JWT authentication and role-based access (HR, CANDIDATE, ADMIN)
- Job posting and public job application flows
- Candidate invitation and interview submission pipeline
- Applicant profile management and applicant dashboard
- Practice interview sessions with AI-assisted feedback endpoints
- Resume parsing/report endpoints (provider-dependent)
- Job-match scoring endpoints

## Important Implementation Notes

1. The frontend primarily calls the backend directly via a shared API client (`frontend/lib/api/backend-client.ts`).
2. Next.js API route handlers under `frontend/app/api` exist and are mostly mock-store based (`frontend/lib/mock/store.ts`) except selected routes (for example `frontend/app/api/candidates/[id]/route.ts`) that proxy backend calls.
3. Database migrations are not set up with Alembic in this repository. Ensure your target database schema exists before relying on persistent runtime operations.

## Prerequisites

- Node.js (LTS) and npm
- Python 3.12 or 3.13
- uv (Python package/dependency manager)
- PostgreSQL and Redis for local non-Docker backend runs
- Docker (optional, for containerized backend stack)

## Quick Start (Local Development)

### 1) Start Backend

From repository root:

```bash
cd backend
```

Create environment file:

- PowerShell:

```powershell
Copy-Item .env.example .env
```

- Bash:

```bash
cp .env.example .env
```

Edit `backend/.env` and set at minimum:

- `DATABASE_URL`
- `REDIS_URL`
- `SECRET_KEY`

Install dependencies and run API:

```bash
uv sync
uv run uvicorn app.main:app --host 0.0.0.0 --port 8000 --reload
```

Backend endpoints:

- API root: http://localhost:8000/
- Health: http://localhost:8000/health
- Swagger: http://localhost:8000/api/docs
- ReDoc: http://localhost:8000/api/redoc
- OpenAPI JSON: http://localhost:8000/api/openapi.json
- OpenAPI YAML: http://localhost:8000/api/openapi.yaml

### 2) Start Frontend

In a second terminal:

```bash
cd frontend
npm install
npm run dev
```

The frontend runs on http://localhost:3000 by default.

## Quick Start (Docker Backend)

The backend folder includes a Docker Compose stack with:

- `postgres`
- `redis`
- `backend` (FastAPI)
- `celery-worker`
- `celery-beat`

Run:

```bash
cd backend
cp .env.example .env
docker compose up --build
```

On Windows PowerShell, use:

```powershell
Copy-Item .env.example .env
docker compose up --build
```

Then run frontend locally (`frontend/npm run dev`) and point it to the backend API URL.

## Configuration

### Backend Environment Variables

Reference: `backend/.env.example`

Required for startup:

- `DATABASE_URL`
- `REDIS_URL`
- `SECRET_KEY`

Commonly used optional settings:

- `DEBUG`, `ENVIRONMENT`, `API_V1_PREFIX`
- `CORS_ORIGINS`, `FRONTEND_URL`
- `GOOGLE_GEMINI_API_KEY` / `GOOGLE_GEMINI_API_KEYS`
- `OPENAI_API_KEY`, `ANTHROPIC_API_KEY`
- `SENDGRID_API_KEY` and sender fields
- `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `S3_BUCKET`
- `CELERY_BROKER_URL`, `CELERY_RESULT_BACKEND`

### Frontend Environment Variables

Reference files:

- `frontend/.env.local`
- `frontend/.env.production`

Used in source:

- `NEXT_PUBLIC_API_URL` (backend base URL, defaults to `http://localhost:8000/api/v1` in client code)
- `NEXT_PUBLIC_APP_URL`
- `NEXT_PUBLIC_DEMO_MODE` (checked in some applicant UI views)

## API Surface Overview

The backend mounts versioned routers under `/api/v1`:

- `/auth`
- `/jobs`
- `/candidates`
- `/interviews`
- `/dashboard`
- `/ai`
- `/practice`
- `/resume`
- `/job-matches`
- `/profile`

Non-versioned utility routes:

- `/health`
- `/`
- `/api/openapi.yaml`

For full details, use live docs at `/api/docs`.

## Frontend Route Areas

The Next.js app currently includes:

- Public pages: home, about, contact, pricing, privacy, terms, features
- Auth: login
- Applicant flows: dashboard, profile, jobs, onboarding, interview, practice, notifications, settings
- HR flows: dashboard, jobs (create/detail/invite/candidates), candidate detail, team, profile, settings, help
- Candidate token routes under `app/(candidate)/i/[token]/*`

## Development Commands

### Backend

From `backend`:

- Start API: `uv run uvicorn app.main:app --reload`
- Run tests: `uv run pytest`
- Lint (if dev tools installed): `uv run ruff check app tests`
- Format (if dev tools installed): `uv run black app tests`
- Type-check (if dev tools installed): `uv run mypy app`

### Frontend

From `frontend`:

- Dev server: `npm run dev`
- Production build: `npm run build`
- Start built app: `npm run start`
- Lint: `npm run lint`

Note: `npm run restart` runs `frontend/restart.sh`, which is a Bash script (uses `pkill`/`lsof`).

## Testing Status

- Backend has API and unit tests in `backend/tests/api` and `backend/tests/unit`.
- Frontend has no project-owned automated test files configured at this time.

## Design Documentation

Architecture and diagrams are in `design/`:

- `design/class_diagrams/*.mmd`
- `design/genai_design_flow.excalidraw`
- `design/gantt.mmd`

## Additional Notes

- A static OpenAPI file is committed at `backend/openapi.yaml`.
- Runtime OpenAPI is also available directly from the running backend (`/api/openapi.json` and `/api/openapi.yaml`).
- Root and frontend restart scripts are Bash-oriented (`restart-platform.sh`, `frontend/restart.sh`).

