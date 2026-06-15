# SQLite Migration Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Replace PostgreSQL with SQLite across the entire project — backend, scripts, skills, devops, and CI/CD.

**Architecture:** SQLite file lives in `backend/db/pyworkflow.db`, auto-created on startup via SQLAlchemy `create_all()`. No database server needed — local dev is backend + frontend only. Production uses Docker with the SQLite file volume-mounted for persistence.

**Tech Stack:** SQLAlchemy 2.0+ (sync engine), FastAPI, Python 3.11+

---

### Task 1: Create backend database layer

**Files:**
- Create: `backend/database.py`
- Create: `backend/db/.gitkeep`

- [ ] **Step 1: Create `backend/db/` directory**

```bash
mkdir -p backend/db
```

- [ ] **Step 2: Create `backend/db/.gitkeep`**

Write `backend/db/.gitkeep`:

```
```

(empty file — marks the directory for git)

- [ ] **Step 3: Create `backend/database.py`**

Write `backend/database.py`:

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

- [ ] **Step 4: Commit**

```bash
git add backend/db/.gitkeep backend/database.py
git commit -m "feat: add SQLite database layer with create_all auto-init"
```

---

### Task 2: Update backend dependencies

**Files:**
- Modify: `backend/pyproject.toml`
- Modify: `backend/requirements.txt`

- [ ] **Step 1: Update `backend/pyproject.toml` — remove psycopg2-binary and alembic**

Replace the dependencies block. Old:

```toml
dependencies = [
    "fastapi>=0.115.0",
    "uvicorn[standard]>=0.30.0",
    "sqlalchemy>=2.0.0",
    "psycopg2-binary>=2.9.0",
    "alembic>=1.13.0",
    "pydantic>=2.0.0",
    "python-dotenv>=1.0.0",
]
```

New:

```toml
dependencies = [
    "fastapi>=0.115.0",
    "uvicorn[standard]>=0.30.0",
    "sqlalchemy>=2.0.0",
    "pydantic>=2.0.0",
    "python-dotenv>=1.0.0",
]
```

- [ ] **Step 2: Update `backend/requirements.txt` — remove psycopg2-binary and alembic**

Old:

```
fastapi
uvicorn[standard]
sqlalchemy
psycopg2-binary
alembic
pydantic
python-dotenv
```

New:

```
fastapi
uvicorn[standard]
sqlalchemy
pydantic
python-dotenv
```

- [ ] **Step 3: Re-sync dependencies**

```bash
cd backend && uv sync
```

Expected: Successfully syncs without psycopg2-binary or alembic.

- [ ] **Step 4: Commit**

```bash
git add backend/pyproject.toml backend/requirements.txt backend/uv.lock
git commit -m "chore: remove psycopg2-binary and alembic, switch to SQLite-only"
```

---

### Task 3: Wire up DB initialization in main.py

**Files:**
- Modify: `backend/main.py`

- [ ] **Step 1: Add startup event to `backend/main.py`**

Current `backend/main.py`:

```python
from fastapi import FastAPI
from fastapi.middleware.cors import CORSMiddleware

app = FastAPI(title="py-workflow-system API")

app.add_middleware(
    CORSMiddleware,
    allow_origins=["*"],
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)


@app.get("/health")
async def health_check():
    return {"status": "ok"}
```

Replace with:

```python
from fastapi import FastAPI
from fastapi.middleware.cors import CORSMiddleware
from database import init_db

app = FastAPI(title="py-workflow-system API")

app.add_middleware(
    CORSMiddleware,
    allow_origins=["*"],
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)


@app.on_event("startup")
def on_startup():
    init_db()


@app.get("/health")
async def health_check():
    return {"status": "ok"}
```

- [ ] **Step 2: Verify backend starts successfully**

```bash
cd backend && uv run uvicorn main:app --host 0.0.0.0 --port 8080 &
sleep 3
curl http://localhost:8080/health
kill %1 2>/dev/null || true
```

Expected: `{"status":"ok"}` and `backend/db/pyworkflow.db` exists.

- [ ] **Step 3: Commit**

```bash
git add backend/main.py
git commit -m "feat: wire up SQLite auto-init on FastAPI startup"
```

---

### Task 4: Simplify backend/.env

**Files:**
- Modify: `backend/.env`

- [ ] **Step 1: Replace `backend/.env`**

Old:

```
DB_HOST=localhost
DB_PORT=5432
DB_USER=vibe_lesson
DB_PASSWORD=haveAGoodDay
DB_NAME=vibe_lesson
```

New:

```
DATABASE_URL=sqlite:///./db/pyworkflow.db
```

- [ ] **Step 2: Commit**

```bash
git add backend/.env
git commit -m "chore: simplify backend/.env to SQLite DATABASE_URL only"
```

---

### Task 5: Update .gitignore for SQLite

**Files:**
- Modify: `.gitignore`

- [ ] **Step 1: Add SQLite db file pattern to `.gitignore`**

Append to `.gitignore`:

```
backend/db/*.db
```

- [ ] **Step 2: Commit**

```bash
git add .gitignore
git commit -m "chore: gitignore SQLite database files"
```

---

### Task 6: Delete old Docker artifacts

**Files:**
- Delete: `docker-compose.yml` (root)
- Delete: `devops/backend/Dockerfile`
- Delete: `devops/frontend/Dockerfile`
- Delete: `devops/db-data/` (if exists)

- [ ] **Step 1: Remove old files**

```bash
rm -f docker-compose.yml
rm -rf devops/backend devops/frontend devops/db-data 2>/dev/null || true
```

Note: `devops/` directory will be repopulated with production-only content in Task 10.

- [ ] **Step 2: Commit**

```bash
git add -u docker-compose.yml devops/
git commit -m "chore: remove old Docker artifacts (replaced by production-only devops/)"
```

---

### Task 7: Delete start-db scripts and update start-all

**Files:**
- Delete: `scripts/start-db.sh`
- Delete: `scripts/start-db.bat`
- Modify: `scripts/start-all.sh`
- Modify: `scripts/start-all.bat`

- [ ] **Step 1: Delete start-db scripts**

```bash
rm scripts/start-db.sh scripts/start-db.bat
```

- [ ] **Step 2: Update `scripts/start-all.sh` — remove start-db step**

Replace the Database section (lines 12-13) and remove the `start-db` call. Old:

```bash
echo ">>> Starting Database..."
bash "$SCRIPT_DIR/start-db.sh"

echo ""
echo ">>> Starting Backend..."
```

New:

```bash
echo ">>> Starting Backend..."
```

Full updated `scripts/start-all.sh`:

```bash
#!/usr/bin/env bash
set -e

SCRIPT_DIR="$(cd "$(dirname "$0")" && pwd)"
ROOT_DIR="$(dirname "$SCRIPT_DIR")"

echo "========================================"
echo "  Starting All Services"
echo "========================================"
echo ""

echo ">>> Starting Backend..."
bash "$SCRIPT_DIR/start-backend.sh" &
BACKEND_PID=$!

# Wait for backend health check
source "$ROOT_DIR/.env" 2>/dev/null || true
BACKEND_PORT="${BACKEND_PORT:-8080}"
echo "Waiting for backend to be ready (timeout 60s)..."
MAX_RETRIES=30
RETRY=0
while [ $RETRY -lt $MAX_RETRIES ]; do
    if curl -s "http://localhost:$BACKEND_PORT/health" > /dev/null 2>&1; then
        break
    fi
    if [ -n "${BACKEND_PID:-}" ] && ! kill -0 "$BACKEND_PID" 2>/dev/null; then
        echo ""
        echo "ERROR: Backend process died unexpectedly (PID $BACKEND_PID)."
        echo "Check backend logs above for errors."
        exit 1
    fi
    RETRY=$((RETRY + 1))
    sleep 2
done
if [ $RETRY -ge $MAX_RETRIES ]; then
    echo ""
    echo "ERROR: Backend did not become healthy within ${MAX_RETRIES}s."
    echo "Check that the backend is starting correctly on port $BACKEND_PORT."
    exit 1
fi
echo "Backend is ready."

echo ""
echo ">>> Starting Frontend..."
bash "$SCRIPT_DIR/start-frontend.sh" &
FRONTEND_PID=$!

echo ""
echo "========================================"
echo "  All services started!"
echo "  Frontend: http://localhost:${FRONTEND_PORT:-5173}"
echo "  Backend:  http://localhost:$BACKEND_PORT/health"
echo "========================================"
echo ""
echo "PIDs: backend=$BACKEND_PID frontend=$FRONTEND_PID"
echo "Run scripts/stop-all.sh to stop everything."

wait
```

- [ ] **Step 3: Update `scripts/start-all.bat` — remove start-db step**

Remove lines 11-16 (the Database section). Full updated `scripts/start-all.bat`:

```bat
@echo off
setlocal

set "SCRIPT_DIR=%~dp0"

echo ========================================
echo   Starting All Services
echo ========================================
echo.

echo ^>^>^> Starting Backend...
start "py-workflow-backend" cmd /c "%SCRIPT_DIR%start-backend.bat"

echo Waiting for backend to be ready (timeout 60s)...
set "BACKEND_PORT=8080"
set "FRONTEND_PORT=5173"
if exist "%SCRIPT_DIR%..\.env" (
    for /f "usebackq tokens=1,2 delims==" %%a in ("%SCRIPT_DIR%..\.env") do (
        if "%%a"=="BACKEND_PORT" set "BACKEND_PORT=%%b"
        if "%%a"=="FRONTEND_PORT" set "FRONTEND_PORT=%%b"
    )
)
set /a RETRY=0
:wait_backend
curl -s http://localhost:%BACKEND_PORT%/health >nul 2>&1
if %ERRORLEVEL% EQU 0 goto backend_ready
set /a RETRY+=1
if %RETRY% GEQ 30 (
    echo ERROR: Backend did not become healthy within 60s.
    echo Check that the backend is starting correctly on port %BACKEND_PORT%.
    exit /b 1
)
timeout /t 2 >nul
goto wait_backend
:backend_ready
echo Backend is ready.

echo.
echo ^>^>^> Starting Frontend...
start "py-workflow-frontend" cmd /c "%SCRIPT_DIR%start-frontend.bat"

echo.
echo ========================================
echo   All services started!
echo   Frontend: http://localhost:%FRONTEND_PORT%
echo   Backend:  http://localhost:%BACKEND_PORT%/health
echo ========================================
```

- [ ] **Step 4: Commit**

```bash
git add scripts/start-db.sh scripts/start-db.bat scripts/start-all.sh scripts/start-all.bat
git commit -m "chore: remove start-db scripts, simplify start-all for SQLite"
```

---

### Task 8: Update status and start-backend scripts

**Files:**
- Modify: `scripts/status.sh`
- Modify: `scripts/status.bat`
- Modify: `scripts/start-backend.bat`

- [ ] **Step 1: Update `scripts/status.sh` — replace Database section**

Replace the Database block (lines 20-25). Old:

```bash
echo "--- Database ---"
if [ -n "${DB_HOST:-}" ]; then
    echo "Status: CLOUD DB (DB_HOST=$DB_HOST)"
else
    echo "Status: NOT CONFIGURED (set DB_HOST in .env)"
fi
```

New:

```bash
echo "--- Database ---"
echo "Status: SQLite (backend/db/pyworkflow.db)"
```

Also remove line 8 `DB_HOST=""`.

- [ ] **Step 2: Update `scripts/status.bat` — replace Database section**

Replace the Database block (lines 20-25). Old:

```bat
echo --- Database ---
if defined DB_HOST (
    echo Status: CLOUD DB ^(DB_HOST=%DB_HOST%^)
) else (
    echo Status: NOT CONFIGURED ^(set DB_HOST in .env^)
)
```

New:

```bat
echo --- Database ---
echo Status: SQLite (backend/db/pyworkflow.db)
```

Also remove line 6 `set "DB_HOST="` and line 11 `if "%%a"=="DB_HOST" set "DB_HOST=%%b"`.

- [ ] **Step 3: Update `scripts/start-backend.bat` — remove DB_PORT references**

Remove `DB_PORT` lines. Old:

```bat
set "BACKEND_PORT=8080"
set "DB_PORT=5432"
if exist "%~dp0..\.env" (
    for /f "usebackq tokens=1,2 delims==" %%a in ("%~dp0..\.env") do (
        if "%%a"=="BACKEND_PORT" set "BACKEND_PORT=%%b"
        if "%%a"=="DB_PORT" set "DB_PORT=%%b"
    )
)
echo Backend port: %BACKEND_PORT%
echo DB port: %DB_PORT%
```

New:

```bat
set "BACKEND_PORT=8080"
if exist "%~dp0..\.env" (
    for /f "usebackq tokens=1,2 delims==" %%a in ("%~dp0..\.env") do (
        if "%%a"=="BACKEND_PORT" set "BACKEND_PORT=%%b"
    )
)
echo Backend port: %BACKEND_PORT%
```

- [ ] **Step 4: Commit**

```bash
git add scripts/status.sh scripts/status.bat scripts/start-backend.bat
git commit -m "chore: update status and start-backend scripts for SQLite"
```

---

### Task 9: Simplify root .env files

**Files:**
- Modify: `.env`
- Modify: `.env.example`

- [ ] **Step 1: Update `.env` — remove DB variables**

Old:

```
FRONTEND_PORT=5173
BACKEND_PORT=8081
DB_PORT=5432
VITE_BACKEND_URL=http://localhost:8081
```

New:

```
FRONTEND_PORT=5173
BACKEND_PORT=8081
```

- [ ] **Step 2: Update `.env.example` — remove DB variables**

Old:

```
FRONTEND_PORT=5173
BACKEND_PORT=8080
VITE_BACKEND_URL=http://localhost:8080

# Database connection
DB_HOST=your-cloud-db-host.amazonaws.com
DB_PORT=5432
DB_USER=your_db_user
DB_PASSWORD=your_db_password
DB_NAME=vibe_lesson
```

New:

```
FRONTEND_PORT=5173
BACKEND_PORT=8080
```

- [ ] **Step 3: Commit**

```bash
git add .env .env.example
git commit -m "chore: remove PostgreSQL variables from .env files"
```

---

### Task 10: Create production devops/ structure

**Files:**
- Create: `devops/docker-compose.yml`
- Create: `devops/backend/Dockerfile`
- Create: `devops/frontend/Dockerfile`

- [ ] **Step 1: Create directories**

```bash
mkdir -p devops/backend devops/frontend
```

- [ ] **Step 2: Create `devops/docker-compose.yml`**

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

- [ ] **Step 3: Create `devops/backend/Dockerfile`**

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

- [ ] **Step 4: Create `devops/frontend/Dockerfile`**

```dockerfile
FROM node:20-alpine
WORKDIR /app
COPY frontend/package.json frontend/package-lock.json* ./
RUN npm install
COPY frontend/ .
EXPOSE 5173
CMD npm run dev -- --host
```

- [ ] **Step 5: Commit**

```bash
git add devops/docker-compose.yml devops/backend/Dockerfile devops/frontend/Dockerfile
git commit -m "feat: add production Docker setup with SQLite volume mount"
```

---

### Task 11: Update init-project skill

**Files:**
- Modify: `.agents/skills/init-project/SKILL.md`

- [ ] **Step 1: Update prerequisites — remove Docker check**

Replace Step 2's prerequisites section. Remove the Docker check block, keeping only Node.js and uv:

Old block to remove:

```
**Docker** (for PostgreSQL):
```bash
docker info > /dev/null 2>&1 && echo "Docker: OK" || echo "Docker: NOT RUNNING — please start Docker Desktop"
```

```

- [ ] **Step 2: Update backend .env content reference**

In Step 4, replace the `backend/.env` reference. Old:

```
DB_HOST=localhost
DB_PORT=5432
DB_USER=vibe_lesson
DB_PASSWORD=haveAGoodDay
DB_NAME=vibe_lesson
```

New:

```
DATABASE_URL=sqlite:///./db/pyworkflow.db
```

- [ ] **Step 3: Update backend requirements.txt reference**

In Step 4, replace the requirements.txt content. Old:

```
fastapi
uvicorn[standard]
sqlalchemy
psycopg2-binary
alembic
pydantic
python-dotenv
```

New:

```
fastapi
uvicorn[standard]
sqlalchemy
pydantic
python-dotenv
```

- [ ] **Step 4: Update backend pyproject.toml reference**

In Step 4, replace the dependencies list. Old:

```toml
dependencies = [
    "fastapi>=0.115.0",
    "uvicorn[standard]>=0.30.0",
    "sqlalchemy>=2.0.0",
    "psycopg2-binary>=2.9.0",
    "alembic>=1.13.0",
    "pydantic>=2.0.0",
    "python-dotenv>=1.0.0",
]
```

New:

```toml
dependencies = [
    "fastapi>=0.115.0",
    "uvicorn[standard]>=0.30.0",
    "sqlalchemy>=2.0.0",
    "pydantic>=2.0.0",
    "python-dotenv>=1.0.0",
]
```

- [ ] **Step 5: Add `backend/database.py` to Step 4's file checklist**

Add a row to the backend files table:

```
| `backend/database.py` | SQLite database engine and session configuration |
```

- [ ] **Step 6: Add `backend/database.py` content to the "Backend basic files reference" section**

At the end of the "Backend basic files reference" section (after the pyproject.toml code block), add:

````markdown
### `backend/database.py`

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
````

- [ ] **Step 7: Update `backend/main.py` reference to include DB init**

In the "Backend basic files reference" section, replace the `backend/main.py` content. Old:

```python
from fastapi import FastAPI
from fastapi.middleware.cors import CORSMiddleware

app = FastAPI(title="py-workflow-system API")

app.add_middleware(
    CORSMiddleware,
    allow_origins=["*"],
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)


@app.get("/health")
async def health_check():
    return {"status": "ok"}
```

New:

```python
from fastapi import FastAPI
from fastapi.middleware.cors import CORSMiddleware
from database import init_db

app = FastAPI(title="py-workflow-system API")

app.add_middleware(
    CORSMiddleware,
    allow_origins=["*"],
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)


@app.on_event("startup")
def on_startup():
    init_db()


@app.get("/health")
async def health_check():
    return {"status": "ok"}
```

- [ ] **Step 8: Remove start-db from scripts list in Step 5**

Remove the `start-db.bat` / `.sh` row from the scripts table.

- [ ] **Step 9: Update Step 8 ("Tell the user")**

Replace the database line. Old:

```
- **Database**: `postgres://vibe_lesson:haveAGoodDay@localhost:5432/vibe_lesson` (configurable via `DB_PORT` in `.env`)
```

New:

```
- **Database**: SQLite at `backend/db/pyworkflow.db` (auto-created on startup)
```

Also remove the "Access database" row from the commands table:

```
| Access database | `docker compose exec postgres psql -U vibe_lesson` | same |
```

- [ ] **Step 10: Commit**

```bash
git add .agents/skills/init-project/SKILL.md
git commit -m "chore: update init-project skill for SQLite, remove Docker prerequisites"
```

---

### Task 12: Update restart-site skill

**Files:**
- Modify: `.agents/skills/restart-site/SKILL.md`

- [ ] **Step 1: Remove Docker/PostgreSQL references**

In Step 1 (Check service status), replace:

```
If the output shows `DOCKER NOT RUNNING` for PostgreSQL, tell the user to start Docker Desktop first and retry. Only the backend and frontend can run without Docker (if using a cloud database).
```

With:

```
If the output shows the backend or frontend not running, proceed to restart them below.
```

- [ ] **Step 2: Remove "Database only" restart section**

In Step 3, remove the entire "Database only" block:

```
**Database only:**
```bash
docker compose restart postgres
```

```

- [ ] **Step 3: Remove PostgreSQL reference from Quick Reference**

Remove the row:

```
| Restart only database | `docker compose restart postgres` |
```

- [ ] **Step 4: Commit**

```bash
git add .agents/skills/restart-site/SKILL.md
git commit -m "chore: update restart-site skill for SQLite (no DB server)"
```

---

### Task 13: Update ms-microsoft skill

**Files:**
- Modify: `.agents/skills/ms-microsoft/SKILL.md`

- [ ] **Step 1: Remove Alembic migration step (Step 1)**

Delete the entire "1. Backend — Alembic Migration" section (lines 33-66 in the current file).

- [ ] **Step 2: Renumber remaining steps**

Steps 2-14 become steps 1-13.

- [ ] **Step 3: Replace "Run migration" references**

In the Testing section, replace:

```
1. Apply the migration: `cd backend && uv run alembic upgrade head`
2. Restart: `bash scripts/stop-all.sh && bash scripts/start-all.sh`
```

With:

```
1. Start services (tables are auto-created on startup): `bash scripts/start-all.sh`
```

And renumber steps 3-7 to 2-6.

- [ ] **Step 4: Remove alembic commands from Quick Reference**

Remove these rows:

```
| Run migration         | `cd backend && uv run alembic upgrade head`                     |
| Generate migration    | `cd backend && uv run alembic revision --autogenerate -m "..."` |
```

- [ ] **Step 5: Commit**

```bash
git add .agents/skills/ms-microsoft/SKILL.md
git commit -m "chore: update ms-microsoft skill — remove Alembic, use create_all"
```

---

### Task 14: Create GitHub Actions CI/CD workflow

**Files:**
- Create: `.github/workflows/ci.yml`

- [ ] **Step 1: Create `.github/workflows/` directory**

```bash
mkdir -p .github/workflows
```

- [ ] **Step 2: Create `.github/workflows/ci.yml`**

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
      - name: Lint backend
        run: pip install uv && cd backend && uv sync && uv run ruff check .
      - uses: actions/setup-node@v4
        with:
          node-version: "20"
      - name: Lint frontend
        run: cd frontend && npm ci && npm run lint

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
      - name: Build and push Docker images
        run: |
          docker compose -f devops/docker-compose.yml build
          docker compose -f devops/docker-compose.yml push
```

- [ ] **Step 3: Commit**

```bash
git add .github/workflows/ci.yml
git commit -m "feat: add GitHub Actions CI/CD pipeline (lint + build + push)"
```

---

### Task 15: Update AGENTS.md

**Files:**
- Modify: `AGENTS.md`

- [ ] **Step 1: Update immutable files table**

Remove the old immutable files table and replace with new one. Old:

```
| `docker-compose.yml` | All services commented out (reference only). Cloud database required. |
| `devops/backend/Dockerfile` | Backend Docker build — reference only (not used in local mode). |
| `devops/frontend/Dockerfile` | Frontend Docker build — reference only (not used in local mode). |
```

New:

```
| `devops/docker-compose.yml` | Production Docker Compose — SQLite volume mount. |
| `devops/backend/Dockerfile` | Production backend Docker image. |
| `devops/frontend/Dockerfile` | Production frontend Docker image. |
```

- [ ] **Step 2: Update architecture section**

Replace the architecture description and diagram. Old:

```
The system runs with a **cloud database** and **frontend/backend locally on the host**:
```

New:

```
The system runs with **SQLite** (zero-config) and **frontend/backend locally on the host**:
```

Replace the diagram. Old:

```
┌──────────┐  /api + /auth  ┌──────────┐          ┌──────────┐
│  Browser │ ──(Vite proxy)─►│  Backend  │ ────────►│ Cloud DB │
│  :5173   │ ◄────────────── │  :8080    │ ◄────────│          │
└──────────┘      HTTP      └──────────┘    SQL   └──────────┘
```

New:

```
┌──────────┐  /api + /auth  ┌──────────────┐
│  Browser │ ──(Vite proxy)─►│   Backend     │
│  :5173   │ ◄────────────── │   :8080       │
└──────────┘      HTTP      │  (SQLite DB)  │
                            └──────────────┘
```

- [ ] **Step 3: Update services list**

Replace the "database" service description. Old:

```
1. **database** — Cloud PostgreSQL. Connection details set in root `.env` (`DB_HOST`, `DB_PORT`, `DB_USER`, `DB_PASSWORD`, `DB_NAME`).
```

New:

```
1. **database** — SQLite. File stored at `backend/db/pyworkflow.db`, auto-created on startup. No server needed.
```

- [ ] **Step 4: Update developer machine requirements**

Remove Docker requirement. Old:

```
- **Python 3.11+** with **uv** (`pip install uv`)
- **Node.js 20+**
- A cloud PostgreSQL database
- A code editor
```

New:

```
- **Python 3.11+** with **uv** (`pip install uv`)
- **Node.js 20+**
- A code editor
```

- [ ] **Step 5: Update directory layout**

Replace the devops line. Old:

```
├── devops/
│   └── db-data/              # PostgreSQL data volume (gitignored)
```

New:

```
├── devops/                   # Production Docker config
│   ├── docker-compose.yml
│   ├── backend/Dockerfile
│   └── frontend/Dockerfile
```

- [ ] **Step 6: Update "Accessing the database" section**

Replace:

```
Connect directly to your cloud database using your preferred client (e.g., `psql`, DBeaver, pgAdmin). Connection details are in your `.env` file.
```

With:

```
The SQLite database file is at `backend/db/pyworkflow.db`. Open it with any SQLite client (e.g., `sqlite3`, DB Browser for SQLite, or the SQLite VS Code extension).
```

- [ ] **Step 7: Remove or update "Optional: Docker mode (reference)"**

Remove this section entirely:

```
### Optional: Docker mode (reference)

Docker Compose configurations are preserved as comments in `docker-compose.yml` for reference. Uncomment to use locally.
```

Replace with:

```
### Production Docker mode

Production Docker configuration lives in `devops/`. Start with:

```bash
docker compose -f devops/docker-compose.yml up -d
```

The SQLite database file is persisted via volume mount at `backend/db/`.
```

- [ ] **Step 8: Commit**

```bash
git add AGENTS.md
git commit -m "docs: update AGENTS.md for SQLite architecture"
```

---

### Task 16: Full verification

- [ ] **Step 1: Verify backend starts clean**

```bash
rm -f backend/db/pyworkflow.db
cd backend && uv sync
cd backend && timeout 10 uv run uvicorn main:app --host 0.0.0.0 --port 8080 &
sleep 3
curl http://localhost:8080/health
ls -la backend/db/pyworkflow.db
```

Expected: `{"status":"ok"}` and `pyworkflow.db` file exists.

- [ ] **Step 2: Verify scripts work**

```bash
bash scripts/status.sh
```

Expected: Shows SQLite in Database section, backend and frontend status.

- [ ] **Step 3: Verify start-all works**

```bash
bash scripts/start-all.sh &
sleep 8
curl http://localhost:8081/health
curl http://localhost:5173
bash scripts/stop-all.sh
```

Expected: Backend health returns OK, frontend returns HTML.

- [ ] **Step 4: Verify Docker compose builds**

```bash
docker compose -f devops/docker-compose.yml build
```

Expected: Both images build successfully.

- [ ] **Step 5: Verify no PostgreSQL/Alembic references remain**

```bash
grep -r "psycopg2\|alembic\|start-db\|docker compose exec\|docker compose restart postgres" --include="*.py" --include="*.toml" --include="*.txt" --include="*.md" --include="*.sh" --include="*.bat" --include="*.yml" --include="*.yaml" backend/ scripts/ devops/ .agents/ AGENTS.md 2>/dev/null || echo "No stale references found"
```

Expected: "No stale references found" (only hits in old specs/commits are OK).

- [ ] **Step 6: Commit any remaining changes**

```bash
git status
```

If clean, no commit needed.

---

### Summary

| Task | What | Files |
|------|------|-------|
| 1 | Database layer | Create `database.py`, `db/.gitkeep` |
| 2 | Dependencies | Modify `pyproject.toml`, `requirements.txt` |
| 3 | DB init wiring | Modify `main.py` |
| 4 | Backend env | Modify `backend/.env` |
| 5 | Gitignore | Modify `.gitignore` |
| 6 | Cleanup | Delete old Docker files |
| 7 | Start scripts | Delete `start-db.*`, modify `start-all.*` |
| 8 | Status scripts | Modify `status.*`, `start-backend.bat` |
| 9 | Root env | Modify `.env`, `.env.example` |
| 10 | Production DevOps | Create `devops/` structure |
| 11 | Init-project skill | Modify `SKILL.md` |
| 12 | Restart-site skill | Modify `SKILL.md` |
| 13 | MS-Microsoft skill | Modify `SKILL.md` |
| 14 | CI/CD | Create `.github/workflows/ci.yml` |
| 15 | AGENTS.md | Modify `AGENTS.md` |
| 16 | Verification | Run all checks |
