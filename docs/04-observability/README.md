# Section 04: Observability

Observability is the ability to understand the internal state of a system from its external outputs. This section defines standards for the three pillars of observability: **Logs**, **Metrics**, and **Traces**.

## Documents

| Document | Purpose |
|---|---|
| [Logging Standards](./logging-standards.md) | Structured logging per stack, log levels, fields |
| [Monitoring & Alerting](./monitoring-and-alerting.md) | Azure App Insights (cloud) + Grafana/Prometheus (on-prem) |
| [Distributed Tracing](./distributed-tracing.md) | OpenTelemetry, trace propagation, correlation IDs |

## Tooling by Deployment Target

| Target | Logs | Metrics | Traces |
|---|---|---|---|
| Azure (cloud) | Azure Monitor / Log Analytics | Azure Monitor Metrics + App Insights | Azure Monitor (via OpenTelemetry) |
| On-Prem (Docker) | Grafana Loki (via Promtail) | Prometheus | Grafana Tempo |
| Both | OpenTelemetry SDK (instrumentation) | OpenTelemetry SDK (instrumentation) | OpenTelemetry SDK (instrumentation) |

## Non-Negotiables

- **[POLICY]** All services emit structured JSON logs to stdout.
- **[POLICY]** All services expose a `/metrics` Prometheus endpoint.
- **[POLICY]** All services instrument with OpenTelemetry for distributed tracing.
- **[POLICY]** Sensitive data (PII, credentials) must never appear in logs, metrics, or traces.
- **[POLICY]** Every production alert must have a linked runbook.
