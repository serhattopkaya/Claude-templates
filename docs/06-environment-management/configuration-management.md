# Configuration Management

> **[POLICY]** Application configuration is environment-specific, version-controlled (structure, not secrets), and never hardcoded.

---

## Principles

1. **12-Factor App:** Configuration that varies between environments comes from the environment, not the codebase.
2. **Structure in code, values in environment.** Configuration keys are defined in code; values come from env vars, Key Vault, or config files that are not committed.
3. **No secrets in config files.** Config files hold non-sensitive settings only. Secrets come from Key Vault or Docker secrets.
4. **Environment-specific config is explicit.** It's clear which values change between environments.

---

## C# (.NET) — Configuration Layers

ASP.NET Core loads configuration in this order (later sources override earlier):

```
1. appsettings.json                 ← base config (committed)
2. appsettings.{Environment}.json   ← environment overrides (committed)
3. Environment variables             ← runtime values, secrets
4. Azure Key Vault                   ← secrets (production)
5. Command-line arguments            ← rarely used
```

### `appsettings.json` (base — committed)

```json
{
  "Logging": {
    "MinimumLevel": "Information"
  },
  "Features": {
    "EnableNewCheckout": false
  },
  "ExternalServices": {
    "PaymentGateway": {
      "BaseUrl": "https://api.payment-sandbox.example.com",
      "TimeoutSeconds": 30
    }
  }
}
```

### `appsettings.Development.json` (local dev — committed)

```json
{
  "Logging": {
    "MinimumLevel": "Debug"
  },
  "Features": {
    "EnableNewCheckout": true
  }
}
```

### `appsettings.Production.json` (production — committed, no secrets)

```json
{
  "Logging": {
    "MinimumLevel": "Information"
  },
  "ExternalServices": {
    "PaymentGateway": {
      "BaseUrl": "https://api.payment.example.com"
    }
  }
}
```

### Strongly-Typed Settings

```csharp
// Configuration model
public record ExternalServicesSettings
{
    public PaymentGatewaySettings PaymentGateway { get; init; } = default!;
}

public record PaymentGatewaySettings
{
    public string BaseUrl { get; init; } = string.Empty;
    public int TimeoutSeconds { get; init; } = 30;
    public string ApiKey { get; init; } = string.Empty;  // value from Key Vault
}

// Registration
builder.Services.Configure<ExternalServicesSettings>(
    builder.Configuration.GetSection("ExternalServices"));
```

---

## Python — Configuration Layers

Use `pydantic-settings` for type-safe configuration loaded from environment variables:

```python
# my_service/config.py
from pydantic import AnyHttpUrl
from pydantic_settings import BaseSettings, SettingsConfigDict

class Settings(BaseSettings):
    model_config = SettingsConfigDict(env_file=".env", env_file_encoding="utf-8")

    # App
    app_env: str = "development"
    debug: bool = False
    log_level: str = "INFO"

    # Database
    database_url: str  # required — no default

    # External services
    payment_gateway_url: AnyHttpUrl = "https://api.payment-sandbox.example.com"
    payment_gateway_timeout: int = 30
    payment_gateway_api_key: str  # required — loaded from env var / Key Vault

    # Feature flags
    enable_new_checkout: bool = False

# Single instance
settings = Settings()
```

Environment-specific values via `.env` files (local) or environment variables (Staging/Prod):

```bash
# .env.example (committed — shows required variables)
DATABASE_URL=postgresql+asyncpg://user:password@localhost:5432/mydb
PAYMENT_GATEWAY_API_KEY=your-api-key-here
APP_ENV=development
DEBUG=true
ENABLE_NEW_CHECKOUT=false
```

---

## Angular — Configuration Layers

Angular uses build-time `environment.ts` files for values known at build time, and a runtime `config.json` for values that change per environment:

```typescript
// src/environments/environment.ts (local dev — committed)
export const environment = {
  production: false,
  apiBaseUrl: 'http://localhost:5000',
  appInsightsConnectionString: '',
};

// src/environments/environment.prod.ts (production — committed, no secrets)
export const environment = {
  production: true,
  apiBaseUrl: '',  // loaded from config.json at runtime
  appInsightsConnectionString: '',  // loaded from config.json at runtime
};
```

### Runtime Config (for values that differ per deployment)

```typescript
// core/services/config.service.ts
@Injectable({ providedIn: 'root' })
export class ConfigService {
  private config: AppConfig = {} as AppConfig;

  load(): Promise<void> {
    return fetch('/assets/config.json')
      .then(r => r.json())
      .then(cfg => { this.config = cfg; });
  }

  get apiBaseUrl(): string { return this.config.apiBaseUrl; }
  get appInsightsConnectionString(): string { return this.config.appInsightsConnectionString; }
}

// Load config before app bootstrap
export function initializeApp(configService: ConfigService) {
  return () => configService.load();
}
```

The `/assets/config.json` file is **injected by the deployment pipeline**, not committed:

```json
// config.staging.json (generated in pipeline)
{
  "apiBaseUrl": "https://api.staging.example.com",
  "appInsightsConnectionString": "InstrumentationKey=..."
}
```

---

## Feature Flags

For controlling feature rollouts independently of deployments, use feature flags:

**Simple approach (environment variable / config):**
```csharp
// C#
if (_featureSettings.EnableNewCheckout)
    return await _newCheckoutService.ProcessAsync(order);
else
    return await _legacyCheckoutService.ProcessAsync(order);
```

**Advanced approach (Azure App Configuration with feature flags):**

For features that need to be toggled without redeployment:
- Use **Azure App Configuration** service
- Feature flags visible in Azure portal; toggled without redeployment
- SDK: `Microsoft.FeatureManagement.AspNetCore` (C#), `azure-appconfiguration` (Python)

---

## Environment Variable Naming

**[GUIDELINE]** Use `UPPER_SNAKE_CASE` for all environment variables:

```
DATABASE_URL
REDIS_CONNECTION_STRING
PAYMENT_GATEWAY_API_KEY
APP_ENV
LOG_LEVEL
FEATURE_ENABLE_NEW_CHECKOUT
```

For nested config (C# style), use double underscore for hierarchy:
```
ExternalServices__PaymentGateway__ApiKey
→ ExternalServices.PaymentGateway.ApiKey (in appsettings hierarchy)
```
