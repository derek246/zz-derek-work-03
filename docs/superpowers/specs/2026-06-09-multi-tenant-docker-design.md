# Multi-Tenant Docker Compose Design

## Problem

The project is a vibe coding lesson starter repo used by multiple learners on a single Docker Desktop host (AVD). The current `docker-compose.yml` has hardcoded values that cause collisions:

- `container_name` (e.g., `vibe_lesson_postgres_oswald`) conflicts across users
- Host port mappings (`5173:5173`, `8080:8080`, `5432:5432`) conflict
- Network name (`vibe_lesson_network_oswald`) conflicts
- Frontend, backend, and skills all embed hardcoded ports

## Design

### Approach: Docker random host ports + Vite proxy

Each user renames their project folder before starting. Docker Compose derives the project name from the folder name, auto-prefixing all service and network names. Host ports are randomized by Docker, and the frontend communicates with the backend via Vite's dev server proxy (container-network, no host port needed).

### docker-compose.yml changes

- Remove `container_name` from all 3 services — Docker auto-names `<folder>_<service>_1`
- Remove explicit `networks` block — auto-generated `<folder>_default`
- Change port mappings from `"HOST:CONTAINER"` to `"CONTAINER"` only — Docker assigns random host ports

Container-to-container communication is unchanged: `backend:8080`, `postgres:5432`.

### Frontend changes

**`frontend/vite.config.ts`** — add proxy to route `/api/*` to the backend container:

```ts
proxy: {
  "/api": {
    target: "http://backend:8080",
    changeOrigin: true,
    rewrite: (path) => path.replace(/^\/api/, ""),
  },
}
```

**`frontend/src/api/client.ts`** — `baseURL` changed from `http://localhost:8080` to `/api`. Browser calls stay same-origin, no CORS needed.

**`frontend/src/App.tsx`** — no change needed. `api.get('/health')` resolves to `/api/health` → proxy → `backend:8080/health`.

### Backend changes

**`backend/main.py`** — CORS simplified to `allow_origins=["*"]` (safe behind Docker network in dev).

**`backend/.env`** — `DB_HOST` corrected from `localhost` to `postgres` to match the Docker service name.

### Skills changes

**`init-project` skill:**
- Remove "immutable files" prohibition on `docker-compose.yml`
- Replace hardcoded port references (`localhost:8080`, `localhost:5173`) with `docker compose port` discovery
- Update frontend scaffold reference files to match new proxy design

**`restart-site` skill:**
- Replace hardcoded port references with `docker compose port` discovery
- Tell user to run `docker compose port frontend 5173` for their URL

### Port discovery pattern

Both skills use:
```bash
docker compose port frontend 5173
# Output: 0.0.0.0:49152  (random host port)
```

### Testing

- Start from a clean clone, rename folder, run `docker compose up -d`
- Verify no container name conflicts when two users start from different folders
- Verify `docker compose port frontend 5173` returns a valid port
- Verify `curl http://localhost:<port>` serves the frontend
- Verify `curl http://localhost:<port>/api/health` returns `{"status":"ok"}`
