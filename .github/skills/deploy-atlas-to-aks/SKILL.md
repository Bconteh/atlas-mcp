---
name: deploy-atlas-to-aks
description: Deploy Atlas MCP containers to AKS using Kubernetes manifests or Helm with secure runtime config.
---

# Deploy Atlas MCP To AKS

Use this skill when the user asks for AKS deployment, Kubernetes manifests, Helm charts, or CI/CD deployment flows.

## Scope

- AKS deployment for backend and frontend containers
- Networking, probes, autoscaling, and secret management
- Environment profiles (`dev`, `uit`, `prod`) through K8s config

## Rules

- Keep manifests environment-agnostic and override with values files.
- Use `ConfigMap` for non-secret config and `Secret` for API keys/tokens.
- Add `readinessProbe` and `livenessProbe` for each deployment.
- Add resource requests/limits for predictable scheduling.
- Use Ingress for external traffic; keep ClusterIP services internal.

## Expected outputs

- `k8s/base/` or `helm/atlas-mcp/` structure
- Backend deployment/service manifests
- Frontend deployment/service manifests
- Ingress manifest
- ConfigMap + Secret templates
- Optional HPA manifest
- Deployment runbook section in `README.md`

## AKS-focused deployment checklist

1. Container registry path set (ACR or other OCI registry).
2. Image tags pinned (no `latest` in production manifests).
3. Backend env vars mapped from ConfigMap/Secret.
4. Frontend API URL mapped to ingress or internal service.
5. CORS allow-list set to real frontend hostnames.
6. Health probes target `/api/health` for backend.
7. TLS configured for ingress hostname.

## Validation checklist

- `kubectl apply` or Helm install completes.
- Pods become Ready with zero CrashLoopBackOff.
- Ingress route serves frontend.
- Frontend can call backend `/api/*` and stream endpoint.
- MCP SSE endpoint available through intended route.

