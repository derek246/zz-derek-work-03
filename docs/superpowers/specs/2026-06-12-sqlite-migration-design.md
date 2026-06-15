# SQLite Migration Design

**Date:** 2026-06-12
**Context:** Replace PostgreSQL with SQLite for both local development and production. Remove Docker dependency entirely from local development. Add GitHub Actions CI/CD pipeline (concept).

## Goal

Switch the backend database from PostgreSQL to SQLite. Remove all Docker tooling from the local development path. Production still uses Docker with SQLite persisted via volume mount. Add a CI/CD pipeline that lints, tests, builds, and pushes Docker images.

## Decisions

| Decision | Choice | Rationale |
|----------|--------|-----------|
| Migration tool | Remove Alembic, use `create_all()` | Starter project — zero learning cost. SQLite ALTER limitations make Alembic a poor fit. |
| start-db script | Remove entirely | SQLite requires no database server. |
| Production Docker | SQLite file volume-mounted at `backend/db/` | Data survives container restarts. |
| Production config location | `devops/` directory (rebuild) | Clean separation from dev. Old `docker-compose.yml` and `devops/` removed. |
| CI/CD scope | Lint + test + build + push image (concept only) | User will activate later. |
| DB init | `Path("db").mkdir(exist_ok=True)` before `create_all()` | SQLAlchemy won't auto-create the directory. |

## Database Layer

### New file: `backend/database.py`

```python
from pathlib import Path
from sqlalchemy import create_engine
from sqlalchemy.orm import sessionmaker, DeclarativeBase

DATABASE_URL = "sqlite:///./db/pyworkflow.db"

engine = create_engine(DATABASE_URL, connect_args={"check_same_thread": False})
SessionLocal = sessionmaker(bind=engine)

class Base(DeclarativeBase):
    pass

def init_db():
    Path("db").mkdir(exist_ok=True)
    Base.metadata.create_all(bind=engine)

def get_db():
    db = SessionLocal()
    try:
        yield db
    finally:
        db.close()
```

### New directory: `backend/db/`

Contains `.gitkeep`. SQLite file (`pyworkflow.db`) is created automatically at startup and gitignored.

### Updated `backend/main.py`

Add startup event to initialize DB:

```python
from database import init_db

@app.on_event("startup")
def on_startup():
    init_db()
```

### Updated `backend/.env`

Simplified:

```
DATABASE_URL=sqlite:///./db/pyworkflow.db
```

### Updated `backend/pyproject.toml`

Remove `psycopg2-binary` and `alembic` from dependencies.

### Updated `backend/requirements.txt`

Remove `psycopg2-binary` and `alembic`.

## Scripts Layer

|Script|Action|
|------|------|
| `start-db.sh` / `.bat` | **Deleted** |
| `start-all.sh` / `.bat` | Remove `start-db` call. Simplified to backend → frontend. |
| `start-backend.sh` / `.bat` | No change (uv sync + uvicorn). |
| `start-frontend.sh` / `.bat` | No change (npm install + vite). |
| `stop-all.sh` / `.bat` | No functional change (already only kills frontend/backend by port). |
| `status.sh` / `.bat` | Replace Database section with SQLite file check. |

### Updated `status.sh` Database section

```bash
echo "--- Database ---"
echo "Status: SQLite (backend/db/pyworkflow.db)"
```

### Updated `.env` and `.env.example`

Remove: `DB_HOST`, `DB_PORT`, `DB_USER`, `DB_PASSWORD`, `DB_NAME`, `VITE_BACKEND_URL`.

Keep: `FRONTEND_PORT`, `BACKEND_PORT`.

`VITE_BACKEND_URL` is derived automatically in `start-frontend` — no longer needed in `.env`.

## Skills Changes

### init-project

- Remove `start-db.*` script creation
- `backend/.env` content simplified
- `backend/requirements.txt` and `pyproject.toml` updated (no psycopg2/alembic)
- Remove Docker prerequisite check
- Add `backend/database.py` creation step
- Remove Docker/PostgreSQL references from "Tell the user" section

### restart-site

- Remove "Restart only database" section (`docker compose restart postgres`)
- Remove `start-db` references

### ms-email

- No changes needed (already uses local runtime pattern, no DB dependency)

### ms-microsoft

- Remove Alembic migration step (Step 1)
- Replace "Run migration" with "Tables are auto-created on startup via `create_all()`"
- Remove alembic commands from Quick Reference

## Production Docker

### Directory: `devops/`

```
devops/
├── docker-compose.yml
├── backend/
│   └── Dockerfile
└── frontend/
    └── Dockerfile
```

### `devops/docker-compose.yml`

```yaml
services:
  backend:
    build:
      context: ..
      dockerfile: ./devops/backend/Dockerfile
    restart: unless-stopped
    ports:
      - "${BACKEND_PORT:-8080}:8080"
    volumes:
      - ../backend/db:/app/db
    command: uvicorn main:app --host 0.0.0.0 --port 8080

  frontend:
    build:
      context: ..
      dockerfile: ./devops/frontend/Dockerfile
    restart: unless-stopped
    ports:
      - "${FRONTEND_PORT:-5173}:5173"
    environment:
      - VITE_BACKEND_URL=http://backend:8080
    depends_on:
      - backend
```

### `devops/backend/Dockerfile`

```dockerfile
FROM python:3.14.5-slim
WORKDIR /app
COPY backend/requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY backend/ .
RUN mkdir -p /app/db
EXPOSE 8080
CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8080"]
```

### `devops/frontend/Dockerfile`

```dockerfile
FROM node:20-alpine
WORKDIR /app
COPY frontend/package.json frontend/package-lock.json* ./
RUN npm install
COPY frontend/ .
EXPOSE 5173
CMD npm run dev -- --host
```

## Cleanup

|Item|Action|
|----|------|
| `docker-compose.yml` (root) | **Delete** |
| `devops/` (old directory) | **Delete** — rebuilt with production-only content |
| `backend/__pycache__/` | Already gitignored |

## CI/CD (Concept)

### `.github/workflows/ci.yml`

```yaml
name: CI

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: "3.13"
      - run: pip install uv && cd backend && uv sync && uv run ruff check .
      - uses: actions/setup-node@v4
        with:
          node-version: "20"
      - run: cd frontend && npm ci && npm run lint

  build-and-push:
    needs: test
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: docker/login-action@v3
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}
      - name: Build and push
        run: |
          docker compose -f devops/docker-compose.yml build
          docker compose -f devops/docker-compose.yml push
```

Two jobs: `test` (lint backend + frontend) runs on all branches and PRs. `build-and-push` only on `main`, builds Docker images and pushes to GitHub Container Registry.

## AGENTS.md Updates

- Remove immutable files table entries for `docker-compose.yml`, `devops/backend/Dockerfile`, `devops/frontend/Dockerfile`
- Add `devops/` as production-only directory
- Update architecture diagram: remove PostgreSQL, show SQLite
- Remove Docker prerequisite from developer machine requirements
- Update "Common workflows" — remove Docker-related commands

## Verification

1. `cd backend && uv sync` installs deps (no psycopg2, no alembic)
2. `bash scripts/start-all.sh` starts backend + frontend (no DB step)
3. `bash scripts/status.sh` shows SQLite status
4. Call `POST /email/send` — email skill works
5. Call `POST /auth/microsoft` — auth skill works (tables auto-created)
6. `docker compose -f devops/docker-compose.yml up` — production mode works, SQLite file in volume mount
7. CI/CD pipeline passes on push (lint only for now)
