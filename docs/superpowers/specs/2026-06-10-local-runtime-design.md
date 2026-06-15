# Local Runtime Design (Non-Docker Frontend/Backend)

**Date:** 2026-06-10
**Context:** AVD multi-user environment where Docker-based frontend/backend causes conflicts. Move to local execution while keeping DB in Docker (with future cloud DB option).

## Goal

Frontend (Vite) and backend (FastAPI) run natively on the host. PostgreSQL stays in Docker. Docker backend/frontend remain available as an optional fallback.

## Approach: Script-First (Plan B)

All startup/shutdown/status logic lives in `scripts/` as `.bat` (Windows) and `.sh` (macOS/Linux) files. Skills reference scripts by name, not raw commands.

### Directory

```
scripts/
├── start-db.bat / .sh       # docker compose up postgres
├── start-backend.bat / .sh  # uv sync + uv run uvicorn
├── start-frontend.bat / .sh # npm install + npm run dev
├── start-all.bat / .sh      # sequential: db → backend → frontend
├── stop-all.bat / .sh       # kill frontend/backend, docker compose down
└── status.bat / .sh         # health checks for all 3 services
```

### Script Responsibilities

**start-db:** Check Docker is running, read `DB_PORT` from `.env`, `docker compose up -d postgres`, wait for `pg_isready`.

**start-backend:** `uv sync` (install deps), read `BACKEND_PORT` from `.env`, run `uv run uvicorn main:app --host 0.0.0.0 --port $BACKEND_PORT --reload`.

**start-frontend:** Check Node.js, `npm install`, read `FRONTEND_PORT` and `BACKEND_PORT` from `.env`, set `VITE_BACKEND_URL=http://localhost:$BACKEND_PORT`, run `npm run dev -- --port $FRONTEND_PORT --host`.

**start-all:** Call start-db → wait → start-backend → wait → start-frontend.

**stop-all:** Kill local frontend/backend processes, `docker compose down`.

**status:** Docker ps for postgres, curl `/health` for backend and frontend.

## Backend: `uv` Package Management

- New `backend/pyproject.toml` declares dependencies under `[project.dependencies]`
- Existing `backend/requirements.txt` kept for Docker compatibility
- Local: `uv sync` + `uv run uvicorn ...`
- Docker backend (optional): can use pip or uv, unchanged

## Configuration Changes

### Root `.env`

```
FRONTEND_PORT=5173
BACKEND_PORT=8080
DB_PORT=5432
```

Each user sets their own ports. `VITE_BACKEND_URL` is derived automatically in `start-frontend` as `http://localhost:$BACKEND_PORT`.

### `backend/.env`

```
DB_HOST=localhost    # was: postgres
DB_PORT=5432
DB_USER=vibe_lesson
DB_PASSWORD=haveAGoodDay
DB_NAME=vibe_lesson
```

### `frontend/vite.config.ts`

Uses Vite's `loadEnv()` to read `VITE_BACKEND_URL` from the environment, set by `start-frontend`:

```ts
import { defineConfig, loadEnv } from 'vite'
import react from '@vitejs/plugin-react'

export default defineConfig(({ mode }) => {
  const env = loadEnv(mode, process.cwd(), '')
  const backendUrl = env.VITE_BACKEND_URL || 'http://localhost:8080'
  return {
    plugins: [react()],
    server: {
      proxy: {
        '/api': {
          target: backendUrl,
          changeOrigin: true,
          rewrite: (path) => path.replace(/^\/api/, '')
        },
        '/auth': {
          target: backendUrl,
          changeOrigin: true
        }
      }
    }
  }
})
```

## Skill Changes

### 1. init-project (largest change)

- **Add prerequisite checks** step: Docker running, Node.js >= 18, `uv` installed. Fail with install instructions if missing.
- **Create `scripts/` directory** with all 6 script pairs (.bat + .sh)
- `backend/.env`: write `DB_HOST=localhost` instead of `DB_HOST=postgres`
- Create `backend/pyproject.toml` alongside `requirements.txt`
- `vite.config.ts`: use `loadEnv()` for dynamic backend URL
- Replace `docker compose up -d -V` with guidance to run `scripts/start-all`

### 2. restart-site

- Replace `docker compose ps` → `scripts/status`
- Replace `docker compose down && up -d -V` → `scripts/stop-all && scripts/start-all`
- Replace `docker compose logs --tail=50 <service>` → curl health checks
- Replace `docker compose restart <service>` → install-specific `start-*` script
- Replace `docker compose port <service> <port>` → read from `.env`

### 3. ms-email

- Replace `docker compose down && up -d --build` → `scripts/stop-all && scripts/start-all`
- Replace `docker compose exec backend python -c "..."` → `cd backend && uv run python -c "..."`
- Replace `docker compose logs --tail=20 backend` → local terminal / curl health

### 4. ms-microsoft

- Replace `docker compose exec backend alembic ...` → `cd backend && uv run alembic ...`
- Replace `docker compose down && up -d --build` → `scripts/stop-all && scripts/start-all`
- Frontend `npm install` commands unchanged

## AGENTS.md Update

- Immutable files contract: add `scripts/` as AI-modifiable
- `docker-compose.yml` remains immutable (still valid for optional Docker mode)
- Add script usage to "Common workflow commands" section

## What Stays Unchanged

- `docker-compose.yml` — unchanged (DB still Docker, optional full-Docker mode)
- `devops/backend/Dockerfile` — unchanged
- `devops/frontend/Dockerfile` — unchanged
- `backend/requirements.txt` — kept for Docker backend compatibility

## Verification

1. Run `scripts/start-all` — all 3 services healthy
2. Run `scripts/status` — postgres up, backend /health OK, frontend responds
3. Run `scripts/stop-all` — all processes stopped, containers down
4. Exercise each modified skill and confirm commands succeed
5. Test with custom ports in `.env` — no port conflicts
6. User can `docker compose up -d` for optional full-Docker mode (backward compatible)
