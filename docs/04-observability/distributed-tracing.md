# Distributed Tracing

> **[POLICY]** All services must implement distributed tracing using OpenTelemetry.

---

## Why Distributed Tracing?

In a microservices architecture, a single user request may span multiple services. Distributed tracing connects log entries and metrics across service boundaries into a unified view of the request lifecycle, making it possible to:

- Pinpoint which service introduced latency
- See the full call chain for a failed request
- Measure downstream dependency performance

---

## Standard: OpenTelemetry (OTel)

We use **OpenTelemetry** as the single instrumentation standard. It is vendor-neutral and exports to both our observability platforms:

| Platform | OTel Exporter |
|---|---|
| Azure Application Insights | OTLP → Azure Monitor Exporter |
| Grafana Tempo (on-prem) | OTLP → Tempo |

---

## C# (.NET) — OpenTelemetry

### NuGet Packages

```xml
<PackageReference Include="OpenTelemetry.Extensions.Hosting" Version="1.*" />
<PackageReference Include="OpenTelemetry.Instrumentation.AspNetCore" Version="1.*" />
<PackageReference Include="OpenTelemetry.Instrumentation.Http" Version="1.*" />
<PackageReference Include="OpenTelemetry.Instrumentation.SqlClient" Version="1.*" />
<PackageReference Include="OpenTelemetry.Exporter.OpenTelemetryProtocol" Version="1.*" />
<!-- Azure: -->
<PackageReference Include="Azure.Monitor.OpenTelemetry.AspNetCore" Version="1.*" />
```

### Configuration

```csharp
// Program.cs
builder.Services.AddOpenTelemetry()
    .ConfigureResource(resource => resource
        .AddService(
            serviceName: "user-service",
            serviceVersion: Assembly.GetExecutingAssembly().GetName().Version?.ToString()))
    .WithTracing(tracing => tracing
        .AddAspNetCoreInstrumentation(opts =>
        {
            opts.RecordException = true;
        })
        .AddHttpClientInstrumentation()
        .AddSqlClientInstrumentation(opts =>
        {
            opts.SetDbStatementForText = false;  // don't log SQL text (may contain PII)
        })
        .AddOtlpExporter(opts =>
        {
            opts.Endpoint = new Uri(builder.Configuration["Otel:Endpoint"]!);
        }))
    .WithMetrics(metrics => metrics
        .AddAspNetCoreInstrumentation()
        .AddHttpClientInstrumentation()
        .AddPrometheusExporter());  // for on-prem /metrics endpoint

// Azure: replace OTLP exporter with Azure Monitor
// .UseAzureMonitor(opts => { opts.ConnectionString = "..."; })
```

### Custom Spans

```csharp
using var activity = ActivitySource.StartActivity("ProcessPayment");
activity?.SetTag("order.id", orderId.ToString());
activity?.SetTag("payment.method", paymentMethod);
try
{
    var result = await _paymentGateway.ChargeAsync(amount, cancellationToken);
    activity?.SetTag("payment.transaction_id", result.TransactionId);
    return result;
}
catch (Exception ex)
{
    activity?.SetStatus(ActivityStatusCode.Error, ex.Message);
    throw;
}
```

---

## Python — OpenTelemetry

### Packages

```toml
# pyproject.toml
[project]
dependencies = [
  "opentelemetry-sdk>=1.20",
  "opentelemetry-instrumentation-fastapi>=0.40",
  "opentelemetry-instrumentation-httpx>=0.40",
  "opentelemetry-instrumentation-sqlalchemy>=0.40",
  "opentelemetry-exporter-otlp-proto-grpc>=1.20",
]
```

### Configuration

```python
# my_service/telemetry.py
from opentelemetry import trace
from opentelemetry.sdk.trace import TracerProvider
from opentelemetry.sdk.trace.export import BatchSpanProcessor
from opentelemetry.sdk.resources import Resource
from opentelemetry.exporter.otlp.proto.grpc.trace_exporter import OTLPSpanExporter
from opentelemetry.instrumentation.fastapi import FastAPIInstrumentor
from opentelemetry.instrumentation.httpx import HTTPXClientInstrumentor
from opentelemetry.instrumentation.sqlalchemy import SQLAlchemyInstrumentor

def configure_telemetry(service_name: str, otlp_endpoint: str) -> None:
    resource = Resource.create({"service.name": service_name})

    provider = TracerProvider(resource=resource)
    provider.add_span_processor(
        BatchSpanProcessor(OTLPSpanExporter(endpoint=otlp_endpoint))
    )
    trace.set_tracer_provider(provider)

    FastAPIInstrumentor.instrument()
    HTTPXClientInstrumentor().instrument()
    SQLAlchemyInstrumentor().instrument(enable_commenter=False)

# main.py
configure_telemetry(
    service_name="user-service",
    otlp_endpoint=settings.otel_endpoint,
)
```

### Custom Spans

```python
from opentelemetry import trace

tracer = trace.get_tracer(__name__)

async def process_payment(order_id: uuid.UUID, amount: Decimal) -> PaymentResult:
    with tracer.start_as_current_span("process_payment") as span:
        span.set_attribute("order.id", str(order_id))
        span.set_attribute("payment.amount", float(amount))
        try:
            result = await payment_gateway.charge(amount)
            span.set_attribute("payment.transaction_id", result.transaction_id)
            return result
        except PaymentError as e:
            span.record_exception(e)
            span.set_status(trace.StatusCode.ERROR, str(e))
            raise
```

---

## Angular — Trace Context Propagation

Angular services must propagate the `traceparent` W3C header on all outbound HTTP calls:

```typescript
// core/interceptors/trace-propagation.interceptor.ts
import { Injectable } from '@angular/core';
import { HttpInterceptor, HttpRequest, HttpHandler } from '@angular/common/http';

@Injectable()
export class TracePropagationInterceptor implements HttpInterceptor {
  intercept(req: HttpRequest<unknown>, next: HttpHandler) {
    const traceId = this.generateTraceId();
    const spanId = this.generateSpanId();
    const traceparent = `00-${traceId}-${spanId}-01`;

    const cloned = req.clone({
      setHeaders: { traceparent },
    });
    return next.handle(cloned);
  }

  private generateTraceId(): string {
    return Array.from(crypto.getRandomValues(new Uint8Array(16)))
      .map(b => b.toString(16).padStart(2, '0')).join('');
  }

  private generateSpanId(): string {
    return Array.from(crypto.getRandomValues(new Uint8Array(8)))
      .map(b => b.toString(16).padStart(2, '0')).join('');
  }
}
```

If using Application Insights in Angular, the SDK automatically propagates `traceparent`.

---

## Correlation ID

**[POLICY]** All inter-service HTTP calls must carry an `X-Correlation-ID` header.

This ID is either generated at the entry point (API Gateway / frontend) or passed through from the upstream caller. It ties together all logs for a single business operation even across trace boundaries.

```csharp
// C# middleware — generate or propagate correlation ID
app.Use(async (context, next) =>
{
    var correlationId = context.Request.Headers["X-Correlation-ID"].FirstOrDefault()
                        ?? Guid.NewGuid().ToString();
    context.Response.Headers["X-Correlation-ID"] = correlationId;
    using (LogContext.PushProperty("CorrelationId", correlationId))
    {
        await next();
    }
});
```

---

## Trace Export Configuration

### Azure (Cloud)

```yaml
# Azure Container App environment variables
OTEL_EXPORTER_OTLP_ENDPOINT: "https://dc.applicationinsights.azure.com/v2/track"
OTEL_SERVICE_NAME: "user-service"
APPLICATIONINSIGHTS_CONNECTION_STRING: "<from Key Vault>"
```

### On-Prem (Grafana Tempo)

```yaml
# docker-compose.yml — OTel Collector (optional, or direct to Tempo)
services:
  otel-collector:
    image: otel/opentelemetry-collector-contrib:latest
    command: ["--config=/etc/otel-collector-config.yml"]
    volumes:
      - ./otel-collector-config.yml:/etc/otel-collector-config.yml

  tempo:
    image: grafana/tempo:latest
    ports:
      - "4317:4317"  # OTLP gRPC

# Application environment variable
OTEL_EXPORTER_OTLP_ENDPOINT: "http://otel-collector:4317"
```

---

## Grafana Data Source — Trace + Log Correlation

In Grafana, link Tempo traces to Loki logs using the `traceId` field:

1. In Loki data source settings, add a "Derived Fields" entry:
   - Name: `traceId`
   - Regex: `"traceId":"(\w+)"`
   - Internal link → Tempo data source
2. Now clicking a log entry opens the corresponding trace.
