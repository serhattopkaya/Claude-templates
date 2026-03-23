# Secrets Management

> **[POLICY]** Secrets must never appear in source code, Dockerfiles, pipeline YAML, or log output.

---

## What is a Secret?

A secret is any value that grants access to a system or protects data:

- Passwords and connection strings
- API keys and tokens
- TLS certificates and private keys
- Encryption keys
- OAuth client secrets
- SSH private keys

---

## Golden Rule

**No secret ever touches source control.** Not in `.env` files, not in comments, not in test fixtures. **[POLICY]**

If a secret is ever accidentally committed:
1. Assume it is compromised immediately
2. Rotate the secret before removing it from history
3. Use `git-filter-repo` or BFG Repo Cleaner to purge the history
4. Notify the Security team

---

## Secret Detection in CI

**[POLICY]** Every CI pipeline run includes a secret detection scan using **gitleaks**:

```yaml
# azure-pipelines/ci.yml
- job: SecretScan
  steps:
    - script: |
        docker run --rm -v "$(Build.SourcesDirectory):/repo" \
          zricethezav/gitleaks:latest detect \
          --source /repo \
          --exit-code 1 \
          --verbose
      displayName: Scan for secrets (gitleaks)
```

Also install gitleaks as a **pre-commit hook** locally:

```bash
# Install via Homebrew / package manager
brew install gitleaks

# Add to .pre-commit-config.yaml
repos:
  - repo: https://github.com/gitleaks/gitleaks
    rev: v8.18.0
    hooks:
      - id: gitleaks
```

---

## Azure — Azure Key Vault

**[POLICY]** All secrets for Azure-deployed services are stored in Azure Key Vault.

### Access Pattern

Services access Key Vault using **Managed Identity** — no client secrets required. **[POLICY]**

```
Azure Container App (Managed Identity)
        │
        │ role: Key Vault Secrets User
        ▼
Azure Key Vault
  └── Secrets
      ├── database-connection-string
      ├── redis-connection-string
      └── external-api-key
```

### C# Integration

```csharp
// Program.cs — load secrets from Key Vault at startup
builder.Configuration.AddAzureKeyVault(
    new Uri($"https://{kvName}.vault.azure.net/"),
    new DefaultAzureCredential());

// Access like any other config
var connStr = builder.Configuration["database-connection-string"];
```

### Python Integration

```python
# settings.py — load from Key Vault via DefaultAzureCredential
from azure.keyvault.secrets import SecretClient
from azure.identity import DefaultAzureCredential
from pydantic_settings import BaseSettings

class Settings(BaseSettings):
    key_vault_name: str

    @property
    def database_url(self) -> str:
        client = SecretClient(
            vault_url=f"https://{self.key_vault_name}.vault.azure.net/",
            credential=DefaultAzureCredential()
        )
        return client.get_secret("database-connection-string").value
```

### Key Vault Access Policies

- Services get **Key Vault Secrets User** role (read-only). **[POLICY]**
- Developers get **Key Vault Secrets Officer** role in dev/staging only.
- No human accounts have Key Vault access in production — only Managed Identities.

---

## On-Premises — Docker Secrets

For on-premises Docker Compose deployments, use Docker secrets:

```yaml
# docker-compose.yml
services:
  user-service:
    environment:
      DB_PASSWORD_FILE: /run/secrets/db_password
    secrets:
      - db_password

secrets:
  db_password:
    file: ./secrets/db_password.txt  # file on Docker host, outside repo
```

The application reads the secret from the file path:

```csharp
// C# — read Docker secret from file
var dbPassword = File.ReadAllText("/run/secrets/db_password").Trim();
```

```python
# Python — read Docker secret from file
def read_secret(secret_name: str) -> str:
    with open(f"/run/secrets/{secret_name}") as f:
        return f.read().strip()
```

**Secret files on the Docker host:**
- Stored in `/opt/secrets/` with `chmod 600` and owned by `root`
- Managed by the operations team; rotated manually or via tooling
- Never committed to source control
- Consider HashiCorp Vault for more sophisticated on-prem secret management

---

## Azure DevOps — Pipeline Secrets

**[POLICY]** Pipeline secrets are stored in Azure DevOps Variable Groups, marked as **secret** (padlock icon). They are never echoed in pipeline logs.

```yaml
# azure-pipelines/cd.yml
variables:
  - group: prod-secrets  # contains DATABASE_URL (secret), API_KEY (secret)

steps:
  - script: echo "Secret value is $(DATABASE_URL)"
    # OUTPUT: Secret value is ***   ← Azure DevOps masks secret values
```

**Best practice:** Link Variable Groups directly to Azure Key Vault — Azure DevOps fetches the value at pipeline runtime without storing it in DevOps itself.

```
Azure DevOps Variable Group "prod-secrets"
        │ (Key Vault Linked)
        ▼
Azure Key Vault → database-connection-string
```

---

## Local Development

For local development, use `.env` files (never committed):

```bash
# .env.example — COMMITTED to source control (no real values)
DATABASE_URL=postgresql://localhost:5432/mydb
REDIS_URL=redis://localhost:6379
API_KEY=your-api-key-here

# .env — NOT committed (in .gitignore)
DATABASE_URL=postgresql://localhost:5432/devdb
REDIS_URL=redis://localhost:6379
API_KEY=dev_abc123_replace_me
```

```
# .gitignore
.env
.env.local
*.env
secrets/
```

---

## Secret Rotation Policy

**[POLICY]** Secrets must be rotated on this schedule:

| Secret type | Rotation frequency |
|---|---|
| Database passwords | Every 90 days |
| External API keys | Every 30 days |
| TLS certificates | Before expiry (automate with Let's Encrypt / Azure Key Vault auto-rotation) |
| Service principal secrets | Every 90 days (prefer Managed Identity to eliminate rotation) |
| CI/CD service connection credentials | Every 90 days |

Use Azure Key Vault rotation policies and Event Grid triggers for automated rotation where possible.
