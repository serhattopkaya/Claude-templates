# Container Security

> **[POLICY]** All Docker images must meet the hardening requirements in this document before deployment to production.

---

## Image Hardening Requirements

### 1. Non-Root User **[POLICY]**

Containers must never run as `root`:

```dockerfile
# Correct — create and use a non-root user
RUN groupadd -r appgroup && useradd -r -g appgroup appuser
USER appuser

# Alpine Linux
RUN addgroup -S appgroup && adduser -S appuser -G appgroup
USER appuser
```

Verify at runtime:
```bash
docker run --rm myimage whoami  # must NOT print "root"
```

### 2. Minimal Base Images **[POLICY]**

Use the smallest appropriate base image to reduce attack surface:

| Stack | Recommended base | Avoid |
|---|---|---|
| C# .NET | `mcr.microsoft.com/dotnet/aspnet:8.0-alpine` | `mcr.microsoft.com/dotnet/aspnet:8.0` (larger) |
| Python | `python:3.11-slim` | `python:3.11` (full Debian) |
| Frontend (nginx) | `nginx:1.27-alpine` | `nginx:latest` |

Never use `:latest` as the base image tag in production Dockerfiles. **[POLICY]**

### 3. Pin Base Image Versions **[POLICY]**

```dockerfile
# Correct — pinned version
FROM mcr.microsoft.com/dotnet/aspnet:8.0.3-alpine3.19

# Wrong — floating tag
FROM mcr.microsoft.com/dotnet/aspnet:latest  # FORBIDDEN in production
```

Automate base image updates with Dependabot or Renovate.

### 4. Multi-Stage Builds **[POLICY]**

Build tools and compilers must not exist in the final image:

```dockerfile
# Build stage contains SDK, compilers
FROM mcr.microsoft.com/dotnet/sdk:8.0-alpine AS build
RUN dotnet publish -c Release -o /app/publish

# Final stage has only runtime
FROM mcr.microsoft.com/dotnet/aspnet:8.0-alpine AS final
COPY --from=build /app/publish .
```

### 5. No Secrets in Image Layers **[POLICY]**

```dockerfile
# Wrong — secret baked into image layer (visible in docker history)
ENV API_KEY=abc123  # FORBIDDEN

# Correct — pass at runtime via environment variable or secret
# (not in Dockerfile)
```

### 6. Read-Only Filesystem **[GUIDELINE]**

Where possible, run containers with a read-only root filesystem:

```yaml
# docker-compose.yml
services:
  user-service:
    read_only: true
    tmpfs:
      - /tmp        # Allow writes only to specific tmp directories
      - /app/logs   # If local log files are needed
```

### 7. Drop Linux Capabilities **[GUIDELINE]**

```yaml
# docker-compose.yml
services:
  user-service:
    cap_drop:
      - ALL
    cap_add:
      - NET_BIND_SERVICE  # only if the service binds to ports < 1024
    security_opt:
      - no-new-privileges:true
```

---

## Image Vulnerability Scanning

**[POLICY]** All Docker images are scanned for vulnerabilities before deployment.

### In CI with Trivy

```yaml
# azure-pipelines/ci.yml
- job: ImageScan
  steps:
    - script: |
        docker build -t $(SERVICE_NAME):scan .
        docker run --rm \
          -v /var/run/docker.sock:/var/run/docker.sock \
          -v $(Agent.TempDirectory):/output \
          aquasec/trivy:latest image \
          --exit-code 1 \
          --severity HIGH,CRITICAL \
          --format template \
          --template "@contrib/junit.tpl" \
          --output /output/trivy-results.xml \
          $(SERVICE_NAME):scan
      displayName: Scan image with Trivy
    - task: PublishTestResults@2
      inputs:
        testResultsFiles: '$(Agent.TempDirectory)/trivy-results.xml'
      condition: always()
```

Failure threshold: **High** and **Critical** CVEs block the pipeline.

### Continuous Scanning (Azure)

Enable **Microsoft Defender for Containers** on your Azure Container Registry. It automatically scans images on push and running containers continuously.

### Continuous Scanning (On-Prem)

Use **Harbor** as the private registry — it includes Trivy-based scanning built-in, and can block image pulls if vulnerabilities exceed configured severity thresholds.

---

## Docker Daemon Security (On-Prem)

Configure `/etc/docker/daemon.json` on all Docker hosts:

```json
{
  "icc": false,              // Disable inter-container communication by default
  "no-new-privileges": true, // Prevent privilege escalation
  "userns-remap": "default", // User namespace remapping (isolates container root)
  "log-driver": "json-file",
  "log-opts": {
    "max-size": "100m",
    "max-file": "3"
  }
}
```

### Docker Host Security

- **[POLICY]** Docker hosts are not general-purpose servers — only Docker runs on them.
- OS-level firewall: expose only required ports (HTTP/HTTPS to reverse proxy; SSH from bastion only).
- Root SSH access disabled; use a dedicated deploy user with sudo limited to Docker commands.
- Regular OS patching scheduled monthly.

---

## Network Security

**[POLICY]** Containers communicate on isolated Docker networks — not the host network:

```yaml
# docker-compose.yml
services:
  user-service:
    networks:
      - internal    # internal service-to-service communication
    ports: []       # no direct host port mapping

  nginx:
    networks:
      - internal
      - public      # only the proxy is on the public network
    ports:
      - "443:443"

networks:
  internal:
    driver: bridge
    internal: true  # no external access
  public:
    driver: bridge
```

---

## Image Registry Access

- **[POLICY]** Only the CI/CD pipeline service principal can push to the production registry.
- Developers can pull from staging registries only.
- Registry authentication uses short-lived tokens (Managed Identity for Azure; robot accounts with limited TTL for Harbor).
