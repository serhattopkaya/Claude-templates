# On-Premises Docker Deployment

> This document covers deploying services to on-premises infrastructure using Docker and Docker Compose.

---

## Architecture Overview

```
Private Container Registry (Harbor / ACR mirror)
         │
         │ (pull image)
         ▼
On-Prem Docker Host(s)
  └── Docker Compose Stack
        ├── user-service
        ├── order-service
        ├── angular-frontend (nginx)
        ├── postgres
        ├── redis
        ├── prometheus
        └── grafana
         │
         ▼
Grafana + Prometheus (monitoring)
```

---

## Private Container Registry

**[POLICY]** On-premises deployments pull images from a private registry. Never pull from public Docker Hub in production.

Options:
- **Harbor** (recommended open-source registry with vulnerability scanning)
- **Azure Container Registry** with a private endpoint or mirror

### Image Promotion Flow

```
Azure DevOps Pipeline (build)
    │
    ├──► Push to ACR (Azure)        {acr}.azurecr.io/{service}:{sha}
    │
    └──► Push to On-Prem Registry   harbor.internal/{project}/{service}:{sha}
         (via pipeline after build)
```

---

## Docker Compose Standards

### File Organisation

```
deployment/
├── docker-compose.yml           # Base — common service definitions
├── docker-compose.staging.yml   # Staging overrides
├── docker-compose.prod.yml      # Production overrides
├── .env.example                 # Template — committed to source control
└── .env                         # Actual values — NEVER committed (in .gitignore)
```

### Base Compose File

```yaml
# docker-compose.yml
version: "3.9"

services:
  user-service:
    image: harbor.internal/myproject/user-service:${IMAGE_TAG}
    restart: unless-stopped
    environment:
      - ASPNETCORE_ENVIRONMENT=${APP_ENV}
      - ConnectionStrings__Default=${DB_CONNECTION_STRING}
    secrets:
      - db_password
    ports:
      - "8080"   # internal only; exposed via reverse proxy
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8080/health/live"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 30s
    networks:
      - internal
    deploy:
      resources:
        limits:
          cpus: "1.0"
          memory: 512M

  nginx:
    image: nginx:1.27-alpine
    restart: unless-stopped
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./nginx/nginx.conf:/etc/nginx/nginx.conf:ro
      - ./nginx/ssl:/etc/nginx/ssl:ro
    networks:
      - internal

secrets:
  db_password:
    file: ./secrets/db_password.txt   # managed outside of compose file

networks:
  internal:
    driver: bridge
```

### Production Overrides

```yaml
# docker-compose.prod.yml
version: "3.9"

services:
  user-service:
    deploy:
      replicas: 2
      update_config:
        parallelism: 1
        delay: 10s
        failure_action: rollback
      restart_policy:
        condition: on-failure
        max_attempts: 3
```

---

## Dockerfile Standards

**[POLICY]** All Dockerfiles must follow these rules:

### Example — C# Service

```dockerfile
# syntax=docker/dockerfile:1
FROM mcr.microsoft.com/dotnet/aspnet:8.0-alpine AS base
WORKDIR /app
EXPOSE 8080

# Build stage
FROM mcr.microsoft.com/dotnet/sdk:8.0-alpine AS build
WORKDIR /src
COPY ["MyService.API/MyService.API.csproj", "MyService.API/"]
COPY ["MyService.Application/MyService.Application.csproj", "MyService.Application/"]
RUN dotnet restore "MyService.API/MyService.API.csproj"
COPY . .
RUN dotnet publish "MyService.API/MyService.API.csproj" -c Release -o /app/publish

# Final stage
FROM base AS final
# Non-root user — required [POLICY]
RUN addgroup -S appgroup && adduser -S appuser -G appgroup
USER appuser
COPY --from=build /app/publish .
ENTRYPOINT ["dotnet", "MyService.API.dll"]
```

### Example — Python Service

```dockerfile
# syntax=docker/dockerfile:1
FROM python:3.11-slim AS base
WORKDIR /app
ENV PYTHONDONTWRITEBYTECODE=1 PYTHONUNBUFFERED=1

FROM base AS build
COPY pyproject.toml uv.lock ./
RUN pip install uv && uv sync --frozen --no-dev

FROM base AS final
# Non-root user — required [POLICY]
RUN groupadd -r appgroup && useradd -r -g appgroup appuser
USER appuser
COPY --from=build /app/.venv /app/.venv
COPY src/ ./src/
ENV PATH="/app/.venv/bin:$PATH"
CMD ["uvicorn", "my_service.main:app", "--host", "0.0.0.0", "--port", "8080"]
```

**Dockerfile rules:**
- Use official, minimal base images (Alpine, slim, distroless). **[POLICY]**
- Multi-stage builds for all compiled languages. **[POLICY]**
- Run as a non-root user. **[POLICY]**
- No secrets in Dockerfile instructions or image layers. **[POLICY]**
- Pin base image versions; do not use `:latest` in production Dockerfiles. **[POLICY]**
- Include `HEALTHCHECK` instruction.

---

## Deployment Procedure

### Standard Deployment

```bash
# 1. Set image tag to deploy
export IMAGE_TAG=a1b2c3d4e5f6  # Git SHA from pipeline

# 2. Pull new images
docker compose -f docker-compose.yml -f docker-compose.prod.yml pull

# 3. Apply rolling update (one service at a time)
docker compose -f docker-compose.yml -f docker-compose.prod.yml up -d --no-deps user-service

# 4. Verify health
docker compose ps
curl http://localhost:8080/health/ready

# 5. Check logs
docker compose logs --tail=50 user-service
```

### Full Stack Deploy (Staging)

```bash
IMAGE_TAG=${GIT_SHA} docker compose -f docker-compose.yml -f docker-compose.staging.yml up -d
```

---

## Rollback Procedure

```bash
# Revert to previous known-good image
export IMAGE_TAG=<previous-git-sha>

docker compose -f docker-compose.yml -f docker-compose.prod.yml pull
docker compose -f docker-compose.yml -f docker-compose.prod.yml up -d --no-deps <service-name>

# Verify recovery
docker compose ps
curl http://localhost:8080/health/ready
```

**[POLICY]** Keep the 3 most recent image tags available in the registry for rollback purposes.

---

## Log Management

Containers write to stdout/stderr only. Docker forwards logs to the host's log driver.

Configure Docker daemon to use `json-file` with rotation:

```json
// /etc/docker/daemon.json
{
  "log-driver": "json-file",
  "log-opts": {
    "max-size": "100m",
    "max-file": "3"
  }
}
```

For centralised log aggregation, deploy Promtail (Grafana Loki agent) alongside the application stack. See [Logging Standards](../04-observability/logging-standards.md).
