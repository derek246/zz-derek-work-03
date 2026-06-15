# Local Runtime Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use `superpowers:subagent-driven-development` (recommended) or `superpowers:executing-plans` to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Move frontend/backend from Docker to local host execution, keeping DB in Docker. Create cross-platform startup scripts. Update 4 skills to reference scripts instead of Docker commands.

**Architecture:** New `scripts/` directory with .bat/.sh script pairs for all operations. Skills delegate to scripts by name. backend adopts `uv` (pyproject.toml). Ports remain configurable via root `.env`. Docker backend/frontend stay as optional fallback.

**Tech Stack:** Python (FastAPI, uv), Node.js (Vite, React), PostgreSQL (Docker), Bash, Batch

---

### Task 1: Create `scripts/start-db.bat` and `scripts/start-db.sh`

**Files:**
- Create: `scripts/start-db.bat`
- Create: `scripts/start-db.sh`

- [ ] **Step 1: Create `scripts/start-db.bat`**

```bat
@echo off
echo ========================================
echo   Starting PostgreSQL (Docker)
echo ========================================

echo.
echo [1/2] Checking Docker...
docker info >nul 2>&1
if %ERRORLEVEL% NEQ 0 (
    echo ERROR: Docker is not running. Please start Docker Desktop.
    exit /b 1
)
echo Docker is running.

echo.
echo [2/2] Starting PostgreSQL container...
docker compose up -d postgres
if %ERRORLEVEL% NEQ 0 (
    echo ERROR: Failed to start PostgreSQL.
    exit /b 1
)

echo Waiting for PostgreSQL to be ready...
:wait_db
docker compose exec -T postgres pg_isready -U vibe_lesson >nul 2>&1
if %ERRORLEVEL% NEQ 0 (
    timeout /t 2 >nul
    goto wait_db
)

echo PostgreSQL is ready.
```

- [ ] **Step 2: Create `scripts/start-db.sh`**

```sh
#!/usr/bin/env bash
set -e

echo "========================================"
echo "  Starting PostgreSQL (Docker)"
echo "========================================"
echo ""

echo "[1/2] Checking Docker..."
docker info > /dev/null 2>&1 || {
    echo "ERROR: Docker is not running. Please start Docker Desktop."
    exit 1
}
echo "Docker is running."

echo ""
echo "[2/2] Starting PostgreSQL container..."
docker compose up -d postgres

echo "Waiting for PostgreSQL to be ready..."
until docker compose exec -T postgres pg_isready -U vibe_lesson > /dev/null 2>&1; do
    sleep 2
done

echo "PostgreSQL is ready."
```

- [ ] **Step 3: Make the .sh file executable**

```bash
chmod +x scripts/start-db.sh
```

- [ ] **Step 4: Commit**

```bash
git add scripts/start-db.bat scripts/start-db.sh
git commit -m "feat: add start-db scripts for local PostgreSQL via Docker"
```

---

### Task 2: Create `scripts/start-backend.bat` and `scripts/start-backend.sh`

**Files:**
- Create: `scripts/start-backend.bat`
- Create: `scripts/start-backend.sh`

- [ ] **Step 1: Create `scripts/start-backend.bat`**

```bat
@echo off
setlocal enabledelayedexpansion

echo ========================================
echo   Starting Backend (FastAPI)
echo ========================================

echo.
echo [1/4] Checking uv...
uv --version >nul 2>&1
if %ERRORLEVEL% NEQ 0 (
    echo uv is not installed. Installing via pip...
    pip install uv
    if %ERRORLEVEL% NEQ 0 (
        echo ERROR: Failed to install uv. Please install it manually: pip install uv
        exit /b 1
    )
)
echo uv is ready.

echo.
echo [2/4] Loading config from .env...
set "BACKEND_PORT=8080"
set "DB_PORT=5432"
if exist "..\.env" (
    for /f "usebackq tokens=1,2 delims==" %%a in ("..\.env") do (
        if "%%a"=="BACKEND_PORT" set "BACKEND_PORT=%%b"
        if "%%a"=="DB_PORT" set "DB_PORT=%%b"
    )
)
echo Backend port: %BACKEND_PORT%
echo DB port: %DB_PORT%

echo.
echo [3/4] Installing Python dependencies...
cd /d "%~dp0..\backend"
uv sync
if %ERRORLEVEL% NEQ 0 (
    echo ERROR: Failed to install dependencies.
    exit /b 1
)

echo.
echo [4/4] Starting FastAPI on port %BACKEND_PORT%...
echo Open http://localhost:%BACKEND_PORT%/health to verify.
echo Press Ctrl+C to stop.
uv run uvicorn main:app --host 0.0.0.0 --port %BACKEND_PORT% --reload
```

- [ ] **Step 2: Create `scripts/start-backend.sh`**

```sh
#!/usr/bin/env bash
set -e

SCRIPT_DIR="$(cd "$(dirname "$0")" && pwd)"
ROOT_DIR="$(dirname "$SCRIPT_DIR")"

echo "========================================"
echo "  Starting Backend (FastAPI)"
echo "========================================"
echo ""

echo "[1/4] Checking uv..."
if ! command -v uv &> /dev/null; then
    echo "uv is not installed. Installing via pip..."
    pip install uv || {
        echo "ERROR: Failed to install uv. Install it manually: pip install uv"
        exit 1
    }
fi
echo "uv is ready."

echo ""
echo "[2/4] Loading config from .env..."
BACKEND_PORT="${BACKEND_PORT:-8080}"
if [ -f "$ROOT_DIR/.env" ]; then
    set -a
    source "$ROOT_DIR/.env"
    set +a
fi
BACKEND_PORT="${BACKEND_PORT:-8080}"
echo "Backend port: $BACKEND_PORT"

echo ""
echo "[3/4] Installing Python dependencies..."
cd "$ROOT_DIR/backend"
uv sync

echo ""
echo "[4/4] Starting FastAPI on port $BACKEND_PORT..."
echo "Open http://localhost:$BACKEND_PORT/health to verify."
echo "Press Ctrl+C to stop."
uv run uvicorn main:app --host 0.0.0.0 --port "$BACKEND_PORT" --reload
```

- [ ] **Step 3: Make the .sh file executable**

```bash
chmod +x scripts/start-backend.sh
```

- [ ] **Step 4: Commit**

```bash
git add scripts/start-backend.bat scripts/start-backend.sh
git commit -m "feat: add start-backend scripts with uv support"
```

---

### Task 3: Create `scripts/start-frontend.bat` and `scripts/start-frontend.sh`

**Files:**
- Create: `scripts/start-frontend.bat`
- Create: `scripts/start-frontend.sh`

- [ ] **Step 1: Create `scripts/start-frontend.bat`**

```bat
@echo off
setlocal enabledelayedexpansion

echo ========================================
echo   Starting Frontend (Vite + React)
echo ========================================

echo.
echo [1/4] Checking Node.js...
node --version >nul 2>&1
if %ERRORLEVEL% NEQ 0 (
    echo ERROR: Node.js is not installed. Please install Node.js 20+ from https://nodejs.org
    exit /b 1
)
for /f "tokens=1 delims=." %%v in ('node -v 2^>^&1') do set "NODE_VER=%%v"
echo Node.js is ready.

echo.
echo [2/4] Loading config from .env...
set "FRONTEND_PORT=5173"
set "BACKEND_PORT=8080"
if exist "..\.env" (
    for /f "usebackq tokens=1,2 delims==" %%a in ("..\.env") do (
        if "%%a"=="FRONTEND_PORT" set "FRONTEND_PORT=%%b"
        if "%%a"=="BACKEND_PORT" set "BACKEND_PORT=%%b"
    )
)
echo Frontend port: %FRONTEND_PORT%
echo Backend port: %BACKEND_PORT%

echo.
echo [3/4] Installing Node dependencies...
cd /d "%~dp0..\frontend"
npm install
if %ERRORLEVEL% NEQ 0 (
    echo ERROR: Failed to install frontend dependencies.
    exit /b 1
)

echo.
echo [4/4] Starting Vite dev server on port %FRONTEND_PORT%...
set "VITE_BACKEND_URL=http://localhost:%BACKEND_PORT%"
echo VITE_BACKEND_URL=%VITE_BACKEND_URL%
echo Open http://localhost:%FRONTEND_PORT% in your browser.
echo Press Ctrl+C to stop.
npx vite --port %FRONTEND_PORT% --host
```

- [ ] **Step 2: Create `scripts/start-frontend.sh`**

```sh
#!/usr/bin/env bash
set -e

SCRIPT_DIR="$(cd "$(dirname "$0")" && pwd)"
ROOT_DIR="$(dirname "$SCRIPT_DIR")"

echo "========================================"
echo "  Starting Frontend (Vite + React)"
echo "========================================"
echo ""

echo "[1/4] Checking Node.js..."
if ! command -v node &> /dev/null; then
    echo "ERROR: Node.js is not installed. Please install Node.js 20+ from https://nodejs.org"
    exit 1
fi
echo "Node.js is ready."

echo ""
echo "[2/4] Loading config from .env..."
FRONTEND_PORT="${FRONTEND_PORT:-5173}"
BACKEND_PORT="${BACKEND_PORT:-8080}"
if [ -f "$ROOT_DIR/.env" ]; then
    set -a
    source "$ROOT_DIR/.env"
    set +a
fi
FRONTEND_PORT="${FRONTEND_PORT:-5173}"
BACKEND_PORT="${BACKEND_PORT:-8080}"
echo "Frontend port: $FRONTEND_PORT"
echo "Backend port: $BACKEND_PORT"

echo ""
echo "[3/4] Installing Node dependencies..."
cd "$ROOT_DIR/frontend"
npm install

echo ""
echo "[4/4] Starting Vite dev server on port $FRONTEND_PORT..."
export VITE_BACKEND_URL="http://localhost:$BACKEND_PORT"
echo "VITE_BACKEND_URL=$VITE_BACKEND_URL"
echo "Open http://localhost:$FRONTEND_PORT in your browser."
echo "Press Ctrl+C to stop."
npx vite --port "$FRONTEND_PORT" --host
```

- [ ] **Step 3: Make the .sh file executable**

```bash
chmod +x scripts/start-frontend.sh
```

- [ ] **Step 4: Commit**

```bash
git add scripts/start-frontend.bat scripts/start-frontend.sh
git commit -m "feat: add start-frontend scripts with VITE_BACKEND_URL"
```

---

### Task 4: Create `scripts/start-all.bat` and `scripts/start-all.sh`

**Files:**
- Create: `scripts/start-all.bat`
- Create: `scripts/start-all.sh`

- [ ] **Step 1: Create `scripts/start-all.bat`**

```bat
@echo off
setlocal

set "SCRIPT_DIR=%~dp0"

echo ========================================
echo   Starting All Services
echo ========================================
echo.

echo >>> Starting Database...
call "%SCRIPT_DIR%start-db.bat"
if %ERRORLEVEL% NEQ 0 (
    echo ERROR: Database failed to start. Aborting.
    exit /b 1
)

echo.
echo >>> Starting Backend...
start "py-workflow-backend" cmd /c "%SCRIPT_DIR%start-backend.bat"

echo Waiting for backend to be ready...
:wait_backend
set "BACKEND_PORT=8080"
if exist "%SCRIPT_DIR%..\.env" (
    for /f "usebackq tokens=1,2 delims==" %%a in ("%SCRIPT_DIR%..\.env") do (
        if "%%a"=="BACKEND_PORT" set "BACKEND_PORT=%%b"
    )
)
curl -s http://localhost:%BACKEND_PORT%/health >nul 2>&1
if %ERRORLEVEL% NEQ 0 (
    timeout /t 2 >nul
    goto wait_backend
)
echo Backend is ready.

echo.
echo >>> Starting Frontend...
start "py-workflow-frontend" cmd /c "%SCRIPT_DIR%start-frontend.bat"

echo.
echo ========================================
echo   All services started!
echo   Frontend: http://localhost:5173
echo   Backend:  http://localhost:8080/health
echo ========================================
```

- [ ] **Step 2: Create `scripts/start-all.sh`**

```sh
#!/usr/bin/env bash
set -e

SCRIPT_DIR="$(cd "$(dirname "$0")" && pwd)"
ROOT_DIR="$(dirname "$SCRIPT_DIR")"

echo "========================================"
echo "  Starting All Services"
echo "========================================"
echo ""

echo ">>> Starting Database..."
bash "$SCRIPT_DIR/start-db.sh"

echo ""
echo ">>> Starting Backend..."
bash "$SCRIPT_DIR/start-backend.sh" &
BACKEND_PID=$!

# Wait for backend health check
source "$ROOT_DIR/.env" 2>/dev/null || true
BACKEND_PORT="${BACKEND_PORT:-8080}"
echo "Waiting for backend to be ready..."
until curl -s "http://localhost:$BACKEND_PORT/health" > /dev/null 2>&1; do
    sleep 2
done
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

- [ ] **Step 3: Make the .sh file executable**

```bash
chmod +x scripts/start-all.sh
```

- [ ] **Step 4: Commit**

```bash
git add scripts/start-all.bat scripts/start-all.sh
git commit -m "feat: add start-all scripts for one-click startup"
```

---

### Task 5: Create `scripts/stop-all.bat` and `scripts/stop-all.sh`

**Files:**
- Create: `scripts/stop-all.bat`
- Create: `scripts/stop-all.sh`

- [ ] **Step 1: Create `scripts/stop-all.bat`**

```bat
@echo off
echo ========================================
echo   Stopping All Services
echo ========================================
echo.

echo Stopping frontend and backend processes...
taskkill /fi "WINDOWTITLE eq py-workflow-backend*" /f >nul 2>&1
taskkill /fi "WINDOWTITLE eq py-workflow-frontend*" /f >nul 2>&1

echo Stopping PostgreSQL container...
docker compose down

echo All services stopped.
```

- [ ] **Step 2: Create `scripts/stop-all.sh`**

```sh
#!/usr/bin/env bash
set -e

echo "========================================"
echo "  Stopping All Services"
echo "========================================"
echo ""

echo "Stopping frontend and backend processes..."
pkill -f "uvicorn main:app" 2>/dev/null || true
pkill -f "vite" 2>/dev/null || true

echo "Stopping PostgreSQL container..."
docker compose down

echo "All services stopped."
```

- [ ] **Step 3: Make the .sh file executable**

```bash
chmod +x scripts/stop-all.sh
```

- [ ] **Step 4: Commit**

```bash
git add scripts/stop-all.bat scripts/stop-all.sh
git commit -m "feat: add stop-all scripts"
```

---

### Task 6: Create `scripts/status.bat` and `scripts/status.sh`

**Files:**
- Create: `scripts/status.bat`
- Create: `scripts/status.sh`

- [ ] **Step 1: Create `scripts/status.bat`**

```bat
@echo off
setlocal enabledelayedexpansion

set "FRONTEND_PORT=5173"
set "BACKEND_PORT=8080"
set "DB_PORT=5432"
if exist "%~dp0..\.env" (
    for /f "usebackq tokens=1,2 delims==" %%a in ("%~dp0..\.env") do (
        if "%%a"=="FRONTEND_PORT" set "FRONTEND_PORT=%%b"
        if "%%a"=="BACKEND_PORT" set "BACKEND_PORT=%%b"
        if "%%a"=="DB_PORT" set "DB_PORT=%%b"
    )
)

echo ========================================
echo   Service Status
echo ========================================
echo.

echo --- PostgreSQL (port %DB_PORT%) ---
docker compose ps postgres 2>nul | findstr "running" >nul
if %ERRORLEVEL% EQU 0 (
    echo Status: RUNNING
) else (
    echo Status: STOPPED
)

echo.
echo --- Backend (port %BACKEND_PORT%) ---
curl -s -o nul -w "%%{http_code}" http://localhost:%BACKEND_PORT%/health 2>nul | findstr "200" >nul
if %ERRORLEVEL% EQU 0 (
    echo Status: RUNNING ^(health OK^)
) else (
    echo Status: STOPPED or not responding
)

echo.
echo --- Frontend (port %FRONTEND_PORT%) ---
curl -s -o nul -w "%%{http_code}" http://localhost:%FRONTEND_PORT% 2>nul | findstr "200" >nul
if %ERRORLEVEL% EQU 0 (
    echo Status: RUNNING
) else (
    echo Status: STOPPED or not responding
)
```

- [ ] **Step 2: Create `scripts/status.sh`**

```sh
#!/usr/bin/env bash

SCRIPT_DIR="$(cd "$(dirname "$0")" && pwd)"
ROOT_DIR="$(dirname "$SCRIPT_DIR")"

FRONTEND_PORT=5173
BACKEND_PORT=8080
DB_PORT=5432
if [ -f "$ROOT_DIR/.env" ]; then
    set -a
    source "$ROOT_DIR/.env"
    set +a
fi

echo "========================================"
echo "  Service Status"
echo "========================================"
echo ""

echo "--- PostgreSQL (port ${DB_PORT}) ---"
if docker compose ps postgres 2>/dev/null | grep -q "running"; then
    echo "Status: RUNNING"
else
    echo "Status: STOPPED"
fi

echo ""
echo "--- Backend (port ${BACKEND_PORT}) ---"
HTTP_CODE=$(curl -s -o /dev/null -w "%{http_code}" "http://localhost:${BACKEND_PORT}/health" 2>/dev/null || echo "000")
if [ "$HTTP_CODE" = "200" ]; then
    echo "Status: RUNNING (health OK)"
else
    echo "Status: STOPPED or not responding"
fi

echo ""
echo "--- Frontend (port ${FRONTEND_PORT}) ---"
HTTP_CODE=$(curl -s -o /dev/null -w "%{http_code}" "http://localhost:${FRONTEND_PORT}" 2>/dev/null || echo "000")
if [ "$HTTP_CODE" = "200" ]; then
    echo "Status: RUNNING"
else
    echo "Status: STOPPED or not responding"
fi
```

- [ ] **Step 3: Make the .sh file executable**

```bash
chmod +x scripts/status.sh
```

- [ ] **Step 4: Commit**

```bash
git add scripts/status.bat scripts/status.sh
git commit -m "feat: add status scripts for service health checks"
```

---

### Task 7: Create `backend/pyproject.toml` and update `backend/.env`

**Files:**
- Create: `backend/pyproject.toml`
- Modify: `backend/.env:1-5`

- [ ] **Step 1: Create `backend/pyproject.toml`**

```toml
[project]
name = "py-workflow-system"
version = "0.1.0"
description = "Vibe coding lesson starter project"
requires-python = ">=3.11"
dependencies = [
    "fastapi>=0.115.0",
    "uvicorn[standard]>=0.30.0",
    "sqlalchemy>=2.0.0",
    "psycopg2-binary>=2.9.0",
    "alembic>=1.13.0",
    "pydantic>=2.0.0",
    "python-dotenv>=1.0.0",
]

[build-system]
requires = ["hatchling"]
build-backend = "hatchling.build"
```

- [ ] **Step 2: Update `backend/.env` — change DB_HOST from `postgres` to `localhost`**

```env
DB_HOST=localhost
DB_PORT=5432
DB_USER=vibe_lesson
DB_PASSWORD=haveAGoodDay
DB_NAME=vibe_lesson
```

- [ ] **Step 3: Commit**

```bash
git add backend/pyproject.toml backend/.env
git commit -m "feat: add pyproject.toml for uv, switch DB_HOST to localhost"
```

---

### Task 8: Update `init-project` skill

**Files:**
- Modify: `.agents/skills/init-project/SKILL.md`

Changes to the skill file:

- [ ] **Step 1: Update "Immutable files" table** — add `scripts/` as allowed, remove Docker-only language

In the immutable files section, the table stays but update the description to reflect scripts/ is now AI-managed.

Replace the immutable files section:
```
## ⚠️ Immutable files — do NOT touch

The following files are part of the project contract and must **never** be modified or created by an AI:

| File                 | Reason |
| -------------------- | ------ |
| `docker-compose.yml` | Pre-configured with configurable ports via root `.env`. Optional Docker backend/frontend available but default is local. |
| `devops/backend/Dockerfile` | Already exists — the backend Docker build is pre-configured. |
| `devops/frontend/Dockerfile` | Already exists — the frontend Docker build is pre-configured. |

If something seems missing or broken, explain the problem to the user and ask them to make the edit manually.
```

- [ ] **Step 2: Replace Step 1 (frontend scaffold)** — update `vite.config.ts` template to use `loadEnv`

The vite.config.ts in the frontend scaffold reference changes from:
```typescript
import { defineConfig } from "vite";
import react from "@vitejs/plugin-react";

export default defineConfig({
  plugins: [react()],
  server: {
    host: true,
    port: 5173,
    proxy: {
      "/api": {
        target: "http://backend:8080",
        changeOrigin: true,
        rewrite: (path) => path.replace(/^\/api/, ""),
      },
      "/auth": {
        target: "http://backend:8080",
        changeOrigin: true,
      },
    },
  },
});
```

To:
```typescript
import { defineConfig, loadEnv } from "vite";
import react from "@vitejs/plugin-react";

export default defineConfig(({ mode }) => {
  const env = loadEnv(mode, process.cwd(), "");
  const backendUrl = env.VITE_BACKEND_URL || "http://localhost:8080";

  return {
    plugins: [react()],
    server: {
      host: true,
      proxy: {
        "/api": {
          target: backendUrl,
          changeOrigin: true,
          rewrite: (path) => path.replace(/^\/api/, ""),
        },
        "/auth": {
          target: backendUrl,
          changeOrigin: true,
        },
      },
    },
  };
});
```

- [ ] **Step 3: Update the note under Step 1** — remove "No need to run npm install on host"

Replace:
```
> **Do NOT modify `docker-compose.yml` or `backend/Dockerfile`.** They already exist and are pre-configured.
>
> No need to run `npx create-vite` or `npm install` on the host — Docker Compose handles `npm install` inside the frontend container automatically.
```

With:
```
> **Do NOT modify `docker-compose.yml`, `devops/backend/Dockerfile`, or `devops/frontend/Dockerfile`.** They already exist and are pre-configured for the optional Docker mode.
>
> The frontend and backend now run locally on the host. `npm install` and `uv sync` are handled by the `scripts/start-*` scripts.
```

- [ ] **Step 4: Insert new Step 2 — Prerequisite checks**

After Step 1, insert:

```
### 2. Check prerequisites

Before starting services, verify the required tools are installed. Run each check and report results:

**Docker** (for PostgreSQL):
```bash
docker info > /dev/null 2>&1 && echo "Docker: OK" || echo "Docker: NOT RUNNING — please start Docker Desktop"
```

**Node.js** (for frontend):
```bash
node --version > /dev/null 2>&1 && echo "Node.js: $(node --version)" || echo "Node.js: NOT INSTALLED — install from https://nodejs.org (v20+)"
```

**uv** (for Python/backend):
```bash
uv --version > /dev/null 2>&1 && echo "uv: $(uv --version)" || echo "uv: NOT INSTALLED — run: pip install uv"
```

If any check fails, tell the user which tool is missing and how to install it. Do not proceed until all checks pass.
```

Renumber existing steps 2–7 → 3–8.

- [ ] **Step 5: Update backend files reference** — add `pyproject.toml` to the table, update `backend/.env` template

In the Backend basic files reference section, add `pyproject.toml`:

```
### 4. Setup the backend basic files

Verify that the following backend files exist. If any are missing, create them using the `write_to_file` tool:

| File | Purpose |
| ---- | ------- |
| `backend/main.py` | FastAPI application entry point |
| `backend/.env` | Database connection configuration |
| `backend/pyproject.toml` | Python project config (uv) |
| `backend/requirements.txt` | Python dependencies (Docker compatibility) |
```

Add `pyproject.toml` reference content:

```
### `backend/pyproject.toml`

```toml
[project]
name = "py-workflow-system"
version = "0.1.0"
description = "Vibe coding lesson starter project"
requires-python = ">=3.11"
dependencies = [
    "fastapi>=0.115.0",
    "uvicorn[standard]>=0.30.0",
    "sqlalchemy>=2.0.0",
    "psycopg2-binary>=2.9.0",
    "alembic>=1.13.0",
    "pydantic>=2.0.0",
    "python-dotenv>=1.0.0",
]

[build-system]
requires = ["hatchling"]
build-backend = "hatchling.build"
```
```

Update `backend/.env` template to use `DB_HOST=localhost`:
```
DB_HOST=localhost
DB_PORT=5432
DB_USER=vibe_lesson
DB_PASSWORD=haveAGoodDay
DB_NAME=vibe_lesson
```

- [ ] **Step 6: Replace old Steps 4–7** with scripts-based startup

Replace the Docker Compose steps (old 4, 5, 6, 7):

```
### 5. Create startup scripts

Check if the `scripts/` directory exists. If not, create it and all script files.

The `scripts/` directory should contain:

| Script | Purpose |
| ------ | ------- |
| `start-db.bat` / `.sh` | Start PostgreSQL via Docker |
| `start-backend.bat` / `.sh` | Install Python deps (uv) + start FastAPI |
| `start-frontend.bat` / `.sh` | Install Node deps (npm) + start Vite |
| `start-all.bat` / `.sh` | Start all three services in order |
| `stop-all.bat` / `.sh` | Stop all services |
| `status.bat` / `.sh` | Check health of all services |

The script contents are maintained in the `scripts/` directory in the repo. Check if they already exist before creating.

### 6. Start services

Tell the user to run the startup scripts:

**Windows:**
```bat
scripts\start-all.bat
```

**macOS/Linux:**
```bash
bash scripts/start-all.sh
```

Or start services individually:
```bash
bash scripts/start-db.sh       # PostgreSQL only
bash scripts/start-backend.sh  # FastAPI only
bash scripts/start-frontend.sh # Vite only
```

### 7. Verify services

After ~30 seconds, check status:
```bash
bash scripts/status.sh
```

Or manually verify:
```bash
curl http://localhost:8080/health     # Backend → {"status":"ok"}
curl http://localhost:5173            # Frontend → HTML page
```

### 8. Tell the user

The project is now running. Tell the user:

> ✅ The project is up and running!
>
> - **Frontend**: http://localhost:5173 (configurable via `FRONTEND_PORT` in `.env`)
> - **Backend API**: http://localhost:8080 (configurable via `BACKEND_PORT` in `.env`)
> - **Database**: `postgres://vibe_lesson:haveAGoodDay@localhost:5432/vibe_lesson` (configurable via `DB_PORT` in `.env`)
>
> **Useful commands:**
>
> | What | Windows | macOS/Linux |
> | ---- | ------- | ----------- |
> | Start all | `scripts\start-all.bat` | `bash scripts/start-all.sh` |
> | Stop all | `scripts\stop-all.bat` | `bash scripts/stop-all.sh` |
> | Check status | `scripts\status.bat` | `bash scripts/status.sh` |
> | Access database | `docker compose exec postgres psql -U vibe_lesson` | same |
>
> **Optional:** You can still use full Docker mode with `docker compose up -d`.
```

- [ ] **Step 7: Update the description in the YAML frontmatter**

Change:
```yaml
description: Set up the full development environment from scratch — Docker Compose services, frontend scaffold, backend config.
```

To:
```yaml
description: Set up the full development environment from scratch — local services, scripts, frontend scaffold, backend config. Docker used for PostgreSQL only (optional full-Docker fallback).
```

- [ ] **Step 8: Commit**

```bash
git add .agents/skills/init-project/SKILL.md
git commit -m "feat: update init-project skill for local runtime with scripts"
```

---

### Task 9: Update `restart-site` skill

**Files:**
- Modify: `.agents/skills/restart-site/SKILL.md`

- [ ] **Step 1: Rewrite the skill** — replace all Docker commands with script references

The skill description and steps change to use scripts. Full rewrite:

```
---
name: restart-site
description: Restart the development environment when the site won't load or is unresponsive. Use when user reports the site is down, not loading, blank page, connection refused, or any loading problem.
---

# Restart Site

## When to use

The user reports a problem loading the site, such as:

- "The site won't load"
- "I'm getting a blank page"
- "Connection refused"
- "The frontend/backend is down"

## Steps

### 0. Check if the frontend scaffold exists

If `frontend/` directory or `frontend/package.json` does **not** exist, use the `init-project` skill instead:

```
use_skill: init-project
```

### 1. Check service status

Run the status script:

**Windows:**
```bat
scripts\status.bat
```

**macOS/Linux:**
```bash
bash scripts/status.sh
```

### 2. Restart everything

**Windows:**
```bat
scripts\stop-all.bat
scripts\start-all.bat
```

**macOS/Linux:**
```bash
bash scripts/stop-all.sh
bash scripts/start-all.sh
```

### 3. Restart individual services

If only one service needs restart:

**Backend only:**
- Stop: `pkill -f "uvicorn main:app"` (macOS/Linux) or `taskkill /fi "WINDOWTITLE eq py-workflow-backend*" /f` (Windows)
- Start: `bash scripts/start-backend.sh` or `scripts\start-backend.bat`

**Frontend only:**
- Stop: `pkill -f "vite"` (macOS/Linux) or `taskkill /fi "WINDOWTITLE eq py-workflow-frontend*" /f` (Windows)
- Start: `bash scripts/start-frontend.sh` or `scripts\start-frontend.bat`

**Database only:**
```bash
docker compose restart postgres
```

### 4. Verify

```bash
bash scripts/status.sh
```

Or manually:
```bash
curl http://localhost:8080/health     # Backend should return {"status":"ok"}
curl http://localhost:5173            # Frontend should return HTML
```

### 5. Tell the user

Report which services are running and on which ports. If ports were customized in `.env`, read them from there.

## Quick reference

| What you want | Command |
| ------------- | ------- |
| Restart everything | `bash scripts/stop-all.sh && bash scripts/start-all.sh` |
| Restart only frontend | `pkill -f vite && bash scripts/start-frontend.sh` |
| Restart only backend | `pkill -f "uvicorn main" && bash scripts/start-backend.sh` |
| Restart only database | `docker compose restart postgres` |
| Check status | `bash scripts/status.sh` |
| Find ports | Read from `.env` file |
```

- [ ] **Step 2: Commit**

```bash
git add .agents/skills/restart-site/SKILL.md
git commit -m "feat: update restart-site skill for local runtime with scripts"
```

---

### Task 10: Update `ms-email` skill

**Files:**
- Modify: `.agents/skills/ms-email/SKILL.md`

- [ ] **Step 1: Update the "Testing" section** — replace Docker commands

Replace the Testing section:

```
## Testing

1. Restart backend: `bash scripts/stop-all.sh && bash scripts/start-all.sh` (or restart backend only)
2. Check logs in the backend terminal window
3. Send a test email via the API (see curl example above)
4. Or run a quick Python test locally:
   ```bash
   cd backend && uv run python -c "
   from services.email import EmailMessage, send_email
   send_email(EmailMessage(
       to=['vibe.coder@asiaalliedgroup.com'],
       subject='Test from Vibe Coder',
       html_body='<h1>Test</h1><p>Email system works!</p>',
   ))
   print('Email sent successfully')
   "
   ```
```

Replace the Debugging table entry:
```
| SMTP not in container network | Running on host instead of inside container | Always run inside `docker compose exec backend` |
```
With:
```
| Connection refused | Backend not running | Start backend: `bash scripts/start-backend.sh` |
```

Update Quick Reference:
```
| Test send (inline) | `cd backend && uv run python -c "..."` |
```

- [ ] **Step 2: Update the curl example note**

In the curl example, the port note references "configurable via `BACKEND_PORT`" — keep as-is since `localhost:8080` is correct for local.

- [ ] **Step 3: Commit**

```bash
git add .agents/skills/ms-email/SKILL.md
git commit -m "feat: update ms-email skill for local runtime"
```

---

### Task 11: Update `ms-microsoft` skill

**Files:**
- Modify: `.agents/skills/ms-microsoft/SKILL.md`

- [ ] **Step 1: Replace Alembic commands** — change `docker compose exec backend alembic ...` to local

In the Alembic migration step:
```bash
# Before:
docker compose exec backend alembic revision --autogenerate -m "add_microsoft_id_to_users"

# After:
cd backend && uv run alembic revision --autogenerate -m "add_microsoft_id_to_users"
```

- [ ] **Step 2: Replace the Testing section**

```
## Testing

1. Apply the migration: `cd backend && uv run alembic upgrade head`
2. Restart: `bash scripts/stop-all.sh && bash scripts/start-all.sh`
3. Open `http://localhost:5173` (default; configurable via `FRONTEND_PORT` in root `.env`)
4. Click **"Sign in with Microsoft"**
5. Sign in with your Microsoft account
6. Navigate to the **OneDrive** page from the sidebar
7. Browse folders and download files
```

- [ ] **Step 3: Update Quick Reference table**

```
| Run migration | `cd backend && uv run alembic upgrade head` |
| Generate migration | `cd backend && uv run alembic revision --autogenerate -m "..."` |
```

- [ ] **Step 4: Update the proxy note**

The section that says "The Vite dev server proxies `/auth/*` requests to `http://backend:8080` (the backend container)" — change to mention local backend instead of container:

```
> The Vite dev server proxies `/auth/*` requests to the backend URL configured via `VITE_BACKEND_URL` (defaults to `http://localhost:8080`). This means the browser always talks to a single origin — no CORS, no hardcoded ports.
```

- [ ] **Step 5: Commit**

```bash
git add .agents/skills/ms-microsoft/SKILL.md
git commit -m "feat: update ms-microsoft skill for local runtime"
```

---

### Task 12: Update `AGENTS.md`

**Files:**
- Modify: `AGENTS.md`

- [ ] **Step 1: Update immutable files section** — add devops/ Dockerfiles

Replace the immutable files table:
```
| `docker-compose.yml` | Orchestration layer. PostgreSQL runs in Docker. Frontend/backend Docker containers are optional. |
| `devops/backend/Dockerfile` | Backend Docker build — pre-configured for optional Docker mode. |
| `devops/frontend/Dockerfile` | Frontend Docker build — pre-configured for optional Docker mode. |
```

- [ ] **Step 2: Update Architecture section** — reflect local-first setup

Replace the architecture diagram and description:

```
## Architecture

The system runs with **PostgreSQL in Docker** and **frontend/backend locally on the host**:

```
┌──────────┐  /api + /auth  ┌──────────┐    :5432    ┌──────────┐
│  Browser │ ──(Vite proxy)─►│  Backend  │ ─────────► │ Postgres │
│  :5173   │ ◄────────────── │  :8080    │ ◄───────── │ (Docker) │
└──────────┘      HTTP      └──────────┘     SQL     └──────────┘
```

> Ports shown are defaults. All configurable via `FRONTEND_PORT`, `BACKEND_PORT`, `DB_PORT` in root `.env`.
> Docker-based frontend/backend are available as an **optional fallback** via `docker compose up -d`.
```

- [ ] **Step 3: Update services description**

```
1. **postgres** — PostgreSQL 18.4 Alpine in Docker. Health-checked. Exposed on port 5432 (default; configurable via `DB_PORT`).

2. **backend** — Python FastAPI server running locally. Uses `uv` for dependency management (`pyproject.toml`). Reads config from `backend/.env`. Default port 8080 (configurable via `BACKEND_PORT`).

3. **frontend** — React + TypeScript app with Vite, running locally. Reads `VITE_BACKEND_URL` from environment (set by `scripts/start-frontend`). Default port 5173 (configurable via `FRONTEND_PORT`).
```

- [ ] **Step 4: Update Developer machine requirements**

```
### Developer machine requirements

- **Docker** with Docker Compose plugin (for PostgreSQL only)
- **Python 3.11+** with **uv** (`pip install uv`)
- **Node.js 20+**
- A code editor
```

- [ ] **Step 5: Update Common workflows section**

```
### Starting the development environment

**Windows:**
```bat
scripts\start-all.bat
```

**macOS/Linux:**
```bash
bash scripts/start-all.sh
```

### Restarting everything

**Windows:**
```bat
scripts\stop-all.bat
scripts\start-all.bat
```

**macOS/Linux:**
```bash
bash scripts/stop-all.sh
bash scripts/start-all.sh
```

### Checking service status

```bash
bash scripts/status.sh
```

### Accessing the database

```bash
docker compose exec postgres psql -U vibe_lesson -d vibe_lesson
```

### Optional: Full Docker mode

```bash
docker compose up -d   # All 3 services in Docker
```
```

- [ ] **Step 6: Commit**

```bash
git add AGENTS.md
git commit -m "docs: update AGENTS.md for local-first runtime architecture"
```

---

## Verification

1. Run `bash scripts/start-db.sh` — PostgreSQL starts in Docker, pg_isready passes
2. Run `bash scripts/start-backend.sh` — `uv sync` installs deps, FastAPI starts, `/health` returns `{"status":"ok"}`
3. Run `bash scripts/start-frontend.sh` — `npm install`, Vite starts, page loads
4. Run `bash scripts/start-all.sh` — all three start in sequence
5. Run `bash scripts/status.sh` — all three show RUNNING
6. Run `bash scripts/stop-all.sh` — all processes stopped, containers down
7. Change ports in `.env` (e.g., `BACKEND_PORT=9090`) — verify services use new ports
8. Test `docker compose up -d` still works for full-Docker fallback
