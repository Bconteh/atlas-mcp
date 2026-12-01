---
name: runtime-config-for-containers
description: Keep Atlas MCP runtime configuration portable across IDE, Docker, and AKS.
---

# Runtime Config For Containers

Use this skill when changes are needed to make runtime behavior portable between local IDE, Docker, and AKS.

## What to move from code/docs into this skill

- Environment-variable contract for backend and frontend.
- CORS and host/port guidance for non-localhost deployment.
- API base URL and ingress routing expectations.
- Example config mapping strategy for `dev`, `uit`, and `prod`.

## Backend config contract

Primary keys used by `mcp-server/src/config.py`:
- `APP_ENV`
- `HOST`
- `PORT`
- `CORS_ORIGINS`
- `ATLAS_API_BASE_URL`
- `ATLAS_API_KEY`
- `ATLAS_USE_MOCK`
- `LLM_API_KEY`
- `LLM_API_BASE_URL`
- `LLM_MODEL`

## Frontend config contract

Primary key used by `client-ui/src/services/api.ts`:
- `VITE_API_BASE_URL`

## Rules

- Do not hardcode `localhost` for production paths.
- Keep environment defaults for local development, but allow full override via env vars.
- Document config once in skill docs, then link from README and deployment docs.
- Prefer runtime injection for sensitive config.

## Validation checklist

- Backend starts with env-only config in container.
- Frontend points to backend through injected `VITE_API_BASE_URL`.
- Same images run in local Docker and AKS with different env values.

