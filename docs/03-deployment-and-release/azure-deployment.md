# Azure Deployment

> This document covers deploying services to Microsoft Azure using Azure Container Apps and Azure Container Registry.

---

## Architecture Overview

```
Azure Container Registry (ACR)
         │
         │ (pull image)
         ▼
Azure Container Apps Environment
  ├── user-service (Container App)
  ├── order-service (Container App)
  └── angular-frontend (Static Web App or Container App)
         │
         ▼
Azure Application Insights (monitoring)
Azure Key Vault (secrets)
Azure Service Bus (messaging)
```

---

## Azure Container Registry (ACR)

**[POLICY]** All Docker images are stored in Azure Container Registry.

### Image Naming Convention

```
{acr-login-server}/{service-name}:{git-sha}
```

Examples:
```
mycompany.azurecr.io/user-service:a1b2c3d4e5f6
mycompany.azurecr.io/order-service:v1.3.0
mycompany.azurecr.io/frontend:a1b2c3d4e5f6
```

### Authentication

Services access ACR using **Managed Identity** — no ACR credentials in application code or environment variables. **[POLICY]**

```bash
# Grant ACR pull permission to Container App's managed identity
az role assignment create \
  --assignee <managed-identity-principal-id> \
  --role AcrPull \
  --scope /subscriptions/<sub-id>/resourceGroups/<rg>/providers/Microsoft.ContainerRegistry/registries/<acr-name>
```

---

## Azure Container Apps

### Deployment Command

```bash
# Deploy or update a Container App
az containerapp update \
  --name <app-name> \
  --resource-group <resource-group> \
  --image mycompany.azurecr.io/<service>:<git-sha> \
  --set-env-vars \
    ASPNETCORE_ENVIRONMENT=Production \
    ApplicationInsights__ConnectionString=secretref:ai-connection-string
```

### Container App Configuration Standards

**[POLICY]** Each Container App must define:

```yaml
# container-app.yaml (checked into source control)
properties:
  configuration:
    secrets:
      - name: ai-connection-string
        keyVaultUrl: https://myvault.vault.azure.net/secrets/ai-connection-string
        identity: system
    ingress:
      external: false  # internal by default; expose only what needs external access
      targetPort: 8080
      transport: http
  template:
    containers:
      - name: user-service
        image: mycompany.azurecr.io/user-service:latest  # overridden by pipeline
        resources:
          cpu: 0.5
          memory: 1Gi
        probes:
          - type: Liveness
            httpGet:
              path: /health/live
              port: 8080
            initialDelaySeconds: 10
            periodSeconds: 30
          - type: Readiness
            httpGet:
              path: /health/ready
              port: 8080
            initialDelaySeconds: 5
            periodSeconds: 10
    scale:
      minReplicas: 1
      maxReplicas: 10
      rules:
        - name: http-scale
          http:
            metadata:
              concurrentRequests: "50"
```

### Health Check Endpoints

**[POLICY]** All services must expose:

| Endpoint | Purpose |
|---|---|
| `GET /health/live` | Liveness — is the process running? |
| `GET /health/ready` | Readiness — is the service ready to receive traffic? |

```csharp
// C# — ASP.NET Core health checks
builder.Services.AddHealthChecks()
    .AddDbContextCheck<AppDbContext>("database")
    .AddUrlGroup(new Uri("https://external-dep.example.com/health"), "external-dep");

app.MapHealthChecks("/health/live", new HealthCheckOptions { Predicate = _ => false });
app.MapHealthChecks("/health/ready");
```

---

## Secrets Management in Azure

**[POLICY]** All secrets are stored in Azure Key Vault. Services access them via Managed Identity.

```csharp
// C# — Load Key Vault secrets at startup
builder.Configuration.AddAzureKeyVault(
    new Uri($"https://{builder.Configuration["KeyVaultName"]}.vault.azure.net/"),
    new DefaultAzureCredential());
```

```python
# Python — Load from Key Vault
from azure.keyvault.secrets import SecretClient
from azure.identity import DefaultAzureCredential

client = SecretClient(vault_url="https://myvault.vault.azure.net/", credential=DefaultAzureCredential())
secret = client.get_secret("database-connection-string").value
```

---

## Infrastructure as Code

**[GUIDELINE]** Use **Azure Bicep** for Azure infrastructure definitions. All infrastructure is version-controlled in a dedicated `infra/` directory.

```
infra/
├── main.bicep
├── modules/
│   ├── container-app.bicep
│   ├── container-registry.bicep
│   ├── key-vault.bicep
│   └── app-insights.bicep
└── environments/
    ├── staging.bicepparam
    └── prod.bicepparam
```

Deploy via Azure DevOps:

```bash
az deployment group create \
  --resource-group <rg> \
  --template-file infra/main.bicep \
  --parameters infra/environments/prod.bicepparam
```

---

## Zero-Downtime Deployments

Azure Container Apps performs rolling updates by default — new revision is brought up before old one is terminated. Ensure:

1. Health check endpoints are implemented (see above)
2. Application handles graceful shutdown (`SIGTERM`)
3. Database migrations are backwards-compatible (old and new code can run simultaneously during rollout)

```csharp
// C# — Graceful shutdown
builder.Services.AddHostedService<GracefulShutdownService>();
// Or use built-in cancellation token propagation
```

---

## Azure DevOps Service Connection

The Azure DevOps pipeline authenticates to Azure using a **Service Connection** with the `Contributor` role on the target resource group.

**[POLICY]** Service connections use **Workload Identity Federation** (OpenID Connect), not service principal secrets. This eliminates the need to manage and rotate client secrets.
