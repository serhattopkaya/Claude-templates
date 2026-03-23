# Logging Standards

> **[POLICY]** All services must emit structured JSON logs to stdout/stderr.

---

## Principles

1. **Structured over plain text.** Log as machine-readable JSON so logs can be searched, filtered, and aggregated by the log platform.
2. **Stdout/stderr only.** Never write to files directly from the application — the container runtime handles log collection.
3. **No PII in logs.** Email addresses, passwords, credit card numbers, and other personal data must never appear in logs. **[POLICY]**
4. **Correlation IDs.** Every log entry from a request must include a trace/correlation ID to enable request-level log aggregation.
5. **Log at the right level.** Too verbose → noise; too sparse → blind spots.

---

## Log Levels

| Level | When to use | Example |
|---|---|---|
| `TRACE` | Extremely detailed diagnostic; dev-only | Step-by-step execution flow |
| `DEBUG` | Diagnostic info useful during development | Variable values, query results |
| `INFO` | Significant application events | Request received, order created |
| `WARNING` | Something unexpected but handled | Retry attempt, deprecated API used |
| `ERROR` | Error requiring attention; operation failed | Exception caught, external service down |
| `CRITICAL` / `FATAL` | System-level failure; service may not continue | Cannot connect to database at startup |

**Level configuration by environment:**

| Environment | Minimum level |
|---|---|
| Development (local) | `DEBUG` |
| Staging | `INFO` |
| Production | `INFO` (raise to `WARNING` for noisy services) |

---

## Required Log Fields

**[POLICY]** Every log entry must include:

| Field | Description | Example |
|---|---|---|
| `timestamp` | ISO 8601 UTC timestamp | `2026-03-23T14:30:00.000Z` |
| `level` | Log level | `INFO` |
| `service` | Service name | `user-service` |
| `traceId` | OpenTelemetry trace ID | `3d4e5f6a7b8c9d0e` |
| `spanId` | OpenTelemetry span ID | `1a2b3c4d` |
| `message` | Human-readable log message | `User created successfully` |

Additional context fields are encouraged (but never PII).

---

## C# — Serilog

### Setup

```csharp
// Program.cs
builder.Host.UseSerilog((context, services, configuration) =>
{
    configuration
        .MinimumLevel.Is(context.Configuration.GetValue<LogEventLevel>("Logging:MinimumLevel"))
        .MinimumLevel.Override("Microsoft", LogEventLevel.Warning)
        .MinimumLevel.Override("System", LogEventLevel.Warning)
        .Enrich.FromLogContext()
        .Enrich.WithProperty("Service", "user-service")
        .Enrich.WithProperty("Environment", context.HostingEnvironment.EnvironmentName)
        .WriteTo.Console(new JsonFormatter());  // JSON to stdout
});
```

### Usage

```csharp
// Correct — structured, named parameters
_logger.LogInformation(
    "Order created: {OrderId} for customer {CustomerId} with total {Total}",
    order.Id, order.CustomerId, order.Total);

_logger.LogError(ex,
    "Failed to process payment for order {OrderId}. Attempt {Attempt}",
    orderId, attempt);

// Wrong — string interpolation loses structure
_logger.LogInformation($"Order {order.Id} created");  // AVOID

// Adding request context (middleware)
using (LogContext.PushProperty("UserId", currentUser.Id))
using (LogContext.PushProperty("RequestId", HttpContext.TraceIdentifier))
{
    // all logs within this scope include UserId and RequestId
}
```

### NuGet packages

```xml
<PackageReference Include="Serilog.AspNetCore" Version="8.*" />
<PackageReference Include="Serilog.Formatting.Compact" Version="2.*" />
```

---

## Python — structlog

### Setup

```python
# my_service/logging_config.py
import structlog
import logging

def configure_logging(environment: str) -> None:
    level = logging.DEBUG if environment == "development" else logging.INFO

    structlog.configure(
        processors=[
            structlog.contextvars.merge_contextvars,
            structlog.stdlib.add_log_level,
            structlog.stdlib.add_logger_name,
            structlog.processors.TimeStamper(fmt="iso"),
            structlog.processors.StackInfoRenderer(),
            structlog.processors.format_exc_info,
            structlog.processors.JSONRenderer(),  # JSON to stdout
        ],
        wrapper_class=structlog.make_filtering_bound_logger(level),
        logger_factory=structlog.PrintLoggerFactory(),
    )
```

### Usage

```python
import structlog

logger = structlog.get_logger(__name__)

# Correct — structured key-value pairs
logger.info("order_created", order_id=str(order.id), customer_id=str(order.customer_id), total=float(order.total))
logger.error("payment_failed", order_id=str(order_id), attempt=attempt, exc_info=True)

# Add request-scoped context (FastAPI middleware)
@app.middleware("http")
async def logging_middleware(request: Request, call_next):
    structlog.contextvars.clear_contextvars()
    structlog.contextvars.bind_contextvars(
        request_id=request.headers.get("x-request-id", str(uuid.uuid4())),
        path=request.url.path,
        method=request.method,
    )
    response = await call_next(request)
    return response
```

### Dependencies

```toml
# pyproject.toml
[project]
dependencies = [
  "structlog>=24.0",
]
```

---

## Angular — Client-Side Logging

**[POLICY]** `console.log/debug` calls must not appear in production builds.

Use Angular's environment flag to suppress logs:

```typescript
// core/services/logger.service.ts
import { Injectable } from '@angular/core';
import { environment } from '../../../environments/environment';

@Injectable({ providedIn: 'root' })
export class LoggerService {
  info(message: string, context?: object): void {
    if (!environment.production) {
      console.info(message, context);
    }
  }

  error(message: string, error?: Error): void {
    // Always log errors — both locally and to App Insights
    if (!environment.production) {
      console.error(message, error);
    }
    this.trackError(error ?? new Error(message));
  }

  private trackError(error: Error): void {
    // Forward to Application Insights
    window['appInsights']?.trackException({ exception: error });
  }
}
```

**Configure Application Insights in Angular:**

```typescript
// app.module.ts
import { ApplicationinsightsAngularpluginErrorService } from '@microsoft/applicationinsights-angularplugin-js';
import { ApplicationInsights } from '@microsoft/applicationinsights-web';

const appInsights = new ApplicationInsights({
  config: {
    connectionString: environment.appInsightsConnectionString,
    enableAutoRouteTracking: true,
  },
});
appInsights.loadAppInsights();
```

---

## Log Platform Configuration

### Azure (Cloud) — Azure Monitor / Log Analytics

Logs are collected automatically from Azure Container Apps stdout/stderr into Log Analytics. Query with KQL:

```kusto
ContainerAppConsoleLogs_CL
| where TimeGenerated > ago(1h)
| where ContainerName_s == "user-service"
| where Level_s == "ERROR"
| project TimeGenerated, Message_s, TraceId_s
| order by TimeGenerated desc
```

### On-Prem — Grafana Loki via Promtail

Deploy Promtail as a sidecar or on the Docker host to ship container logs to Loki:

```yaml
# promtail-config.yaml
server:
  http_listen_port: 9080

clients:
  - url: http://loki:3100/loki/api/v1/push

scrape_configs:
  - job_name: docker
    docker_sd_configs:
      - host: unix:///var/run/docker.sock
    relabel_configs:
      - source_labels: ['__meta_docker_container_name']
        target_label: container
      - source_labels: ['__meta_docker_container_label_com_docker_compose_service']
        target_label: service
    pipeline_stages:
      - json:
          expressions:
            level: level
            traceId: traceId
      - labels:
          level:
          traceId:
```
