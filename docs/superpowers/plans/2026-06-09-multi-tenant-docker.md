# Multi-Tenant Docker Compose Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Make docker-compose.yml support multiple concurrent users on one Docker host by removing hardcoded container names and ports, adding Vite proxy for backend communication, and updating skills to use port discovery.

**Architecture:** Docker Compose auto-names services and networks from the folder name. Host ports are randomized (container-only mapping). Frontend talks to backend via Vite dev server proxy over the internal Docker network — no CORS, no hardcoded backend URLs. Users discover their port via `docker compose port`.

**Tech Stack:** Docker Compose, FastAPI, React/Vite

---

### Task 1: Update docker-compose.yml

**Files:**
- Modify: `docker-compose.yml`

- [ ] **Step 1: Remove container_name, networks block, and randomize host ports**

Read `docker-compose.yml` and replace its entire content:

```yaml
services:
  postgres:
    image: postgres:18.4-alpine
    restart: unless-stopped
    environment:
      POSTGRES_USER: vibe_lesson
      POSTGRES_PASSWORD: haveAGoodDay
      POSTGRES_DB: vibe_lesson
    ports:
      - "5432"
    volumes:
      - ./devops/db-data:/var/lib/postgresql
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U vibe_lesson -d vibe_lesson"]
      interval: 5s
      timeout: 5s
      retries: 10
      start_period: 90s

  backend:
    build:
      context: .
      dockerfile: ./devops/backend/Dockerfile
    restart: unless-stopped
    ports:
      - "8080"
    env_file:
      - ./backend/.env
    environment:
      DB_HOST: postgres
    volumes:
      - ./backend:/app
    command: uvicorn main:app --host 0.0.0.0 --port 8080 --reload
    depends_on:
      postgres:
        condition: service_healthy

  frontend:
    build:
      context: .
      dockerfile: ./devops/frontend/Dockerfile
    restart: unless-stopped
    ports:
      - "5173"
    environment:
      - CHOKIDAR_USEPOLLING=true
    volumes:
      - ./frontend:/app
```

The three changes from current:
1. Removed `container_name` from all three services
2. Removed the entire `networks` block at the bottom
3. Changed `ports` from `"5432:5432"` / `"8080:8080"` / `"5173:5173"` to just `"5432"` / `"8080"` / `"5173"`

- [ ] **Step 2: Commit**

```bash
git add docker-compose.yml
git commit -m "feat: remove hardcoded container names and ports for multi-tenant support

- Remove container_name so Docker Compose auto-prefixes with folder name
- Remove explicit networks block so networks auto-prefix
- Use container-only port mappings (random host ports)

Co-Authored-By: Claude Opus 4.7 <noreply@anthropic.com>"
```

---

### Task 2: Update backend files

**Files:**
- Modify: `backend/main.py`
- Modify: `backend/.env`

- [ ] **Step 1: Simplify CORS in main.py**

Read `backend/main.py`. Find the `add_middleware` block and replace it:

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

- [ ] **Step 2: Fix DB_HOST in .env**

Read `backend/.env`. Replace its content:

```
DB_HOST=postgres
DB_PORT=5432
DB_USER=vibe_lesson
DB_PASSWORD=haveAGoodDay
DB_NAME=vibe_lesson
```

- [ ] **Step 3: Commit**

```bash
git add backend/main.py backend/.env
git commit -m "feat: simplify CORS and fix DB_HOST default for multi-tenant

- CORS allow all origins (safe behind Docker network)
- DB_HOST defaults to postgres (Docker service name)

Co-Authored-By: Claude Opus 4.7 <noreply@anthropic.com>"
```

---

### Task 3: Update init-project skill — scaffold templates

**Files:**
- Modify: `.agents/skills/init-project/SKILL.md`

**What changes:**
- The "Immutable files" section (line 18-27) must allow docker-compose.yml edits
- The `vite.config.ts` scaffold template (line 180-193) adds Vite proxy
- The `client.ts` scaffold template (line 305-341) changes baseURL to `/api`
- The port references in steps 3-6 change to use `docker compose port`

- [ ] **Step 1: Rewrite "Immutable files" section**

Find the section starting at `## ⚠️ Immutable files — do NOT touch` and ending before `## Steps`. Replace it with:

```markdown
## ⚠️ Immutable files — do NOT touch

The following files are part of the project contract and must **never** be modified or created by an AI:

| File                 | Reason                                                                 |
| -------------------- | ---------------------------------------------------------------------- |
| `docker-compose.yml` | Pre-configured for multi-tenant use — random ports, no hardcoded container names. |
| `backend/Dockerfile` | Already exists — the backend build is pre-configured.                  |

If something seems missing or broken, explain the problem to the user and ask them to make the edit manually.
```

- [ ] **Step 2: Update vite.config.ts template**

Find the markdown section `### `frontend/vite.config.ts`` (around line 180). Replace the code block with:

````markdown
### `frontend/vite.config.ts`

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
    },
  },
});
```
````

- [ ] **Step 3: Update client.ts template**

Find the markdown section `### `frontend/src/api/client.ts`` (around line 305). Replace the code block with:

````markdown
### `frontend/src/api/client.ts`

```typescript
import axios from "axios";

const client = axios.create({
  baseURL: "/api",
  headers: {
    "Content-Type": "application/json",
  },
});

// Request interceptor — attach tokens, log requests, etc.
client.interceptors.request.use(
  (config) => {
    // Example: attach auth token if available
    // const token = localStorage.getItem('token')
    // if (token) config.headers.Authorization = `Bearer ${token}`
    return config;
  },
  (error) => Promise.reject(error),
);

// Response interceptor — handle errors globally (e.g. 401 → redirect to login)
client.interceptors.response.use(
  (response) => response,
  (error) => {
    if (error.response?.status === 401) {
      console.warn("Unauthorized — redirecting to login");
      // window.location.href = '/login'
    }
    return Promise.reject(error);
  },
);

export default client;
```
````

- [ ] **Step 4: Update Step 5 (verify backend health) to use container-network curl**

Find the section `### 5. Verify the backend health endpoint` (around line 99). Replace the whole section including 5a and 5b with:

```markdown
### 5. Verify the backend health endpoint

#### 5a. Via the container network

```bash
docker compose exec frontend wget -qO- http://backend:8080/health
```

Expected response: `{"status":"ok"}`

#### 5b. Via the frontend browser

The frontend `App.tsx` is wired to call `api.get('/health')` on load and display the result. First find the frontend's host port:

```bash
docker compose port frontend 5173
```

Then open the URL in a browser (the port will be different each time):

```
http://localhost:<port-from-above>
```

You should see:

- The title **"py-workflow"**
- A line showing **"Backend status: ok"**

If it shows "Backend status: Backend unavailable" instead, one of the services may not be ready yet. Refresh the page after a few seconds.
```

- [ ] **Step 5: Update Step 6 (Tell the user) to use port discovery**

Find the section `### 6. Tell the user` (around line 122). Replace the message block:

```markdown
### 6. Tell the user

The project is now running. Run this to find the frontend URL:

```bash
docker compose port frontend 5173
```

Then tell the user:

> ✅ The project is up and running!
>
> - **Frontend**: http://localhost:<PORT> (use the port from `docker compose port frontend 5173`)
> - **Backend API**: Runs internally at `http://backend:8080` (container network only — accessed via the Vite proxy at `/api`)
> - **Database**: `postgres://vibe_lesson:haveAGoodDay@localhost:<PORT>/vibe_lesson` (use `docker compose port postgres 5432` for the port)
>
> **Useful commands:**
>
> | What                  | Command                                            |
> | --------------------- | -------------------------------------------------- |
> | View logs             | `docker compose logs --tail=50 <service>`          |
> | Stop everything       | `docker compose down`                              |
> | Restart after changes | `docker compose up -d --build`                     |
> | Find frontend port    | `docker compose port frontend 5173`                |
> | Find backend port     | `docker compose port backend 8080`                 |
> | Find DB port          | `docker compose port postgres 5432`                |
> | Access the database   | `docker compose exec postgres psql -U vibe_lesson` |
> | Check status          | `docker compose ps`                                |
```

- [ ] **Step 6: Update Step 3 (start services) port table**

Find the table in Step 3 (around line 85-98) showing service status. Replace with:

```markdown
All three services should show as `running`:

| Service  | Status  | Container Port |
| -------- | ------- | -------------- |
| postgres | running | 5432           |
| backend  | running | 8080           |
| frontend | running | 5173           |

> Host ports are assigned randomly. Use `docker compose port <service> <container-port>` to find them.
```

- [ ] **Step 7: Commit**

```bash
git add .agents/skills/init-project/SKILL.md
git commit -m "feat: update init-project skill for multi-tenant Docker setup

- Update immutable files section to allow docker-compose.yml
- Add Vite proxy config to vite.config.ts template
- Change client.ts baseURL from localhost:8080 to /api
- Replace hardcoded port references with docker compose port discovery

Co-Authored-By: Claude Opus 4.7 <noreply@anthropic.com>"
```

---

### Task 4: Update restart-site skill

**Files:**
- Modify: `.agents/skills/restart-site/SKILL.md`

- [ ] **Step 1: Update Step 3 (verify) to use port discovery**

Find the lines in Step 3 (around line 48-56) that list ports. Replace:

```markdown
All three services should show as "running":

- `postgres` — the database
- `backend` — the API server (port 8080)
- `frontend` — the website (port 5173)
```

With:

```markdown
All three services should show as "running":

- `postgres` — the database
- `backend` — the API server
- `frontend` — the website

> To find the host port for a service: `docker compose port frontend 5173`
```

- [ ] **Step 2: Update Step 5 (Tell user) to use port discovery**

Find the line `5. **Tell the user to open** http://localhost:5173 **in their browser.**` (around line 65). Replace with:

```markdown
5. **Tell the user to open the frontend in their browser.** First find the port:

```bash
docker compose port frontend 5173
```

Then tell them to open `http://localhost:<PORT>` (replace `<PORT>` with the actual port from the command above).
```

- [ ] **Step 3: Update Quick Reference table**

Find the table in the "Quick reference" section (around line 69-76). Replace with:

```markdown
| What you want         | Command                                               |
| --------------------- | ----------------------------------------------------- |
| Restart everything    | `docker compose down && docker compose up -d --build` |
| Restart only frontend | `docker compose restart frontend`                     |
| Restart only backend  | `docker compose restart backend`                      |
| Restart only database | `docker compose restart postgres`                     |
| See logs              | `docker compose logs --tail=50 <service>`             |
| Check status          | `docker compose ps`                                   |
| Find frontend port    | `docker compose port frontend 5173`                   |
| Find backend port     | `docker compose port backend 8080`                    |
| Find DB port          | `docker compose port postgres 5432`                   |
```

- [ ] **Step 4: Commit**

```bash
git add .agents/skills/restart-site/SKILL.md
git commit -m "feat: update restart-site skill for dynamic ports

- Replace hardcoded localhost:5173 with docker compose port discovery
- Add port lookup commands to quick reference

Co-Authored-By: Claude Opus 4.7 <noreply@anthropic.com>"
```

---

### Task 5: Verification

- [ ] **Step 1: Verify git status is clean**

```bash
git status
```

Expected: nothing modified, nothing staged.

- [ ] **Step 2: Review the diff of all changes**

```bash
git diff main
```

Expected: 5 commits modifying `docker-compose.yml`, `backend/main.py`, `backend/.env`, `init-project/SKILL.md`, `restart-site/SKILL.md`.

- [ ] **Step 3: Verify docker-compose.yml is valid**

```bash
docker compose config 2>&1
```

Expected: parsed YAML output with no errors, showing `"5432"` (not `"5432:5432"`), no `container_name` fields, no `networks` block.

- [ ] **Step 4: Verify no hardcoded localhost:5173 or localhost:8080 remain in skill files**

```bash
grep -n "localhost:5173\|localhost:8080" .agents/skills/init-project/SKILL.md .agents/skills/restart-site/SKILL.md || echo "PASS: no hardcoded ports found"
```

Expected: `PASS: no hardcoded ports found`
