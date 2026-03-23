# Monitoring & Alerting

> **[POLICY]** All production services must have monitoring and alerting configured before going live.

---

## Two-Platform Strategy

| Deployment | Metrics Platform | Dashboards | Alerts |
|---|---|---|---|
| Azure (cloud) | Azure Monitor + Application Insights | Azure Monitor Workbooks | Azure Monitor Alerts |
| On-Prem (Docker) | Prometheus | Grafana | Alertmanager |

Both platforms use **OpenTelemetry** for instrumentation — see [Distributed Tracing](./distributed-tracing.md).

---

## Azure Application Insights (Cloud)

### What It Covers

- **APM:** Request rate, response time, failure rate, dependency calls
- **Live Metrics:** Real-time view of requests, exceptions, CPU/memory
- **Availability Tests:** Ping-based uptime checks from multiple Azure regions
- **Application Map:** Visualise service dependencies automatically
- **Log Analytics:** KQL-based log search and correlation

### Integration — C# (.NET)

```xml
<PackageReference Include="Microsoft.ApplicationInsights.AspNetCore" Version="2.*" />
```

```csharp
// Program.cs
builder.Services.AddApplicationInsightsTelemetry(options =>
{
    options.ConnectionString = builder.Configuration["ApplicationInsights:ConnectionString"];
});

// Enable dependency tracking (SQL, HTTP calls, etc.)
builder.Services.AddApplicationInsightsTelemetryWorkerService();
```

### Integration — Python

```bash
pip install azure-monitor-opentelemetry
```

```python
# main.py
from azure.monitor.opentelemetry import configure_azure_monitor

configure_azure_monitor(
    connection_string=settings.app_insights_connection_string,
    service_name="my-python-service",
)
```

### Integration — Angular

```bash
npm install @microsoft/applicationinsights-web @microsoft/applicationinsights-angularplugin-js
```

See [Logging Standards](./logging-standards.md) for Angular App Insights setup.

### Availability Tests

**[POLICY]** Each externally-accessible service must have an Azure Availability Test:

```bicep
// Standard ping test — checks HTTPS endpoint every 5 minutes from 5 regions
resource availabilityTest 'microsoft.insights/webtests@2022-06-15' = {
  name: '${serviceName}-availability'
  location: location
  tags: { 'hidden-link:${appInsightsId}': 'Resource' }
  properties: {
    Kind: 'ping'
    Locations: [
      { Id: 'emea-nl-ams-azr' }
      { Id: 'emea-gb-db3-azr' }
      { Id: 'emea-fr-pra-azr' }
    ]
    Request: { RequestUrl: 'https://${serviceHost}/health/ready' }
    RetryEnabled: true
    Frequency: 300
    Timeout: 30
  }
}
```

---

## Prometheus + Grafana (On-Prem)

### Metrics Endpoint

**[POLICY]** Every on-prem service must expose a `/metrics` endpoint in Prometheus format.

**C# — prometheus-net:**

```xml
<PackageReference Include="prometheus-net.AspNetCore" Version="8.*" />
```

```csharp
// Program.cs
app.UseRouting();
app.UseHttpMetrics();  // auto-tracks request rate, latency, status codes
app.MapMetrics("/metrics");
```

**Python — prometheus_client:**

```bash
pip install prometheus-client prometheus-fastapi-instrumentator
```

```python
from prometheus_fastapi_instrumentator import Instrumentator

app = FastAPI()
Instrumentator().instrument(app).expose(app, endpoint="/metrics")
```

### Prometheus Scrape Config

```yaml
# prometheus.yml
global:
  scrape_interval: 15s
  evaluation_interval: 15s

scrape_configs:
  - job_name: 'user-service'
    static_configs:
      - targets: ['user-service:8080']
    metrics_path: '/metrics'

  - job_name: 'order-service'
    static_configs:
      - targets: ['order-service:8080']
```

---

## Standard Dashboards

### RED Dashboard (per service)

Every service has a Grafana dashboard with:

| Panel | Query | Alert threshold |
|---|---|---|
| Request Rate (RPS) | `rate(http_requests_total[5m])` | — |
| Error Rate (%) | `rate(http_requests_total{status=~"5.."}[5m]) / rate(http_requests_total[5m]) * 100` | > 1% for 5 min |
| P95 Latency (ms) | `histogram_quantile(0.95, rate(http_request_duration_seconds_bucket[5m])) * 1000` | > 2000ms for 5 min |
| P99 Latency (ms) | `histogram_quantile(0.99, ...)` | > 5000ms for 5 min |

### USE Dashboard (infrastructure)

| Panel | Query |
|---|---|
| CPU Utilisation | `rate(container_cpu_usage_seconds_total[5m])` |
| Memory Usage | `container_memory_usage_bytes` |
| Restart Count | `kube_pod_container_status_restarts_total` |

---

## Alert Rules

**[POLICY]** All alerts must have a linked runbook in their annotation.

### Severity Levels

| Severity | Response time | Example condition |
|---|---|---|
| **P1 — Critical** | Immediate (< 15 min) | Service down, error rate > 10% |
| **P2 — High** | < 1 hour | Error rate > 2%, latency > 5s |
| **P3 — Medium** | Next business day | Latency degradation, cert expiry in 14 days |
| **P4 — Low** | Sprint backlog | Informational trends |

### Example Alert Rules (Prometheus / Alertmanager)

```yaml
# alert-rules.yml
groups:
  - name: service-health
    rules:
      - alert: HighErrorRate
        expr: |
          rate(http_requests_total{status=~"5.."}[5m])
          / rate(http_requests_total[5m]) > 0.01
        for: 5m
        labels:
          severity: high
        annotations:
          summary: "High error rate on {{ $labels.job }}"
          description: "Error rate is {{ $value | humanizePercentage }} over the last 5 minutes"
          runbook_url: "https://wiki.internal/runbooks/high-error-rate"

      - alert: HighP95Latency
        expr: |
          histogram_quantile(0.95,
            rate(http_request_duration_seconds_bucket[5m])
          ) > 2
        for: 5m
        labels:
          severity: high
        annotations:
          summary: "High P95 latency on {{ $labels.job }}"
          runbook_url: "https://wiki.internal/runbooks/high-latency"

      - alert: ServiceDown
        expr: up == 0
        for: 1m
        labels:
          severity: critical
        annotations:
          summary: "{{ $labels.job }} is down"
          runbook_url: "https://wiki.internal/runbooks/service-down"
```

### Azure Monitor Alert Rules

```bicep
// Azure Monitor metric alert
resource errorRateAlert 'microsoft.insights/metricalerts@2018-03-01' = {
  name: '${serviceName}-error-rate-alert'
  properties: {
    severity: 2
    enabled: true
    evaluationFrequency: 'PT1M'
    windowSize: 'PT5M'
    criteria: {
      'odata.type': 'Microsoft.Azure.Monitor.SingleResourceMultipleMetricCriteria'
      allOf: [{
        name: 'FailedRequests'
        metricName: 'requests/failed'
        operator: 'GreaterThan'
        threshold: 5
        timeAggregation: 'Count'
      }]
    }
    actions: [{
      actionGroupId: alertActionGroupId
    }]
  }
}
```

---

## Runbooks

Every alert must link to a runbook that answers:

1. **What is this alert?** — Plain English description of the condition
2. **What is the impact?** — Who/what is affected
3. **How to investigate** — Step-by-step diagnostic commands (log queries, dashboard links)
4. **Common causes** — Historical incident patterns
5. **How to resolve** — Mitigation steps (restart, scale up, rollback, etc.)
6. **Escalation path** — Who to contact if standard resolution fails

Store runbooks in your internal wiki, linked from alert annotations.
