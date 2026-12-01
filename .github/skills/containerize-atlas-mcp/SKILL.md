---
name: containerize-atlas-mcp
description: Dockerize Atlas MCP services so they run the same in local, CI, and AKS.
---

# Containerize Atlas MCP

Use this skill when the user asks to containerize the project or remove IDE-only assumptions.

## Scope

- Backend: `mcp-server` (FastAPI + MCP SSE)
- Frontend: `client-ui` (Vite build, static hosting)
- Optional: `client-llm` CLI image for automation jobs

## Rules

- Prefer environment variables over hardcoded localhost values.
- Keep one process per container.
- Use multi-stage builds where possible.
- Add health checks and non-root users in runtime images.
- Keep secrets out of images; inject with runtime config.

## Required project checks

1. Verify backend host/port are configurable via env (`host`, `port` already exist in `mcp-server/src/config.py`).
2. Verify frontend API target is configurable (`VITE_API_BASE_URL` already exists in `client-ui/src/services/api.ts`).
3. Ensure CORS is env-driven (`cors_origins` in `mcp-server/src/config.py`).
4. Avoid references that only work from IDE tooling or localhost.

## Expected outputs

- `mcp-server/Dockerfile`
- `client-ui/Dockerfile`
- `docker-compose.yml`
- `.dockerignore` files (service-level or repo-level)
- README updates with container-first run instructions

## Container-first defaults

- Backend bind: `0.0.0.0`
- Backend port: `8000`
- Frontend serves built assets and proxies `/api` to backend service DNS in compose/K8s
- Runtime config injected through env vars, ConfigMaps, and Secrets

## Validation checklist

- Build backend and frontend images successfully.
- Start all services with docker compose.
- Verify `/api/health` from frontend and backend container.
- Verify MCP endpoint reachable at `/mcp/sse` through backend service.

