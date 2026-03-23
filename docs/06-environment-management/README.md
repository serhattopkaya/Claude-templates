# Section 06: Environment Management

This section defines the structure of our deployment environments, how application configuration is managed, and how code is promoted from development to production.

## Documents

| Document | Purpose |
|---|---|
| [Environment Definitions](./environment-definitions.md) | Dev / Staging / Prod rules and expectations |
| [Configuration Management](./configuration-management.md) | App settings, env vars, feature flags |
| [Promotion Workflow](./promotion-workflow.md) | How code moves between environments |

## Environment Overview

```
Developer Workstation (Local)
         │
         │ PR to main
         ▼
    Dev (Shared)          ← optional; some teams skip this
         │
         │ auto-deploy on merge to main
         ▼
      Staging             ← mirror of Production
         │
         │ manual approval
         ▼
     Production
```

## Environment Rules Summary

| Environment | Auto-deploy? | PII/Real data? | Access |
|---|---|---|---|
| Local | n/a | No | Developer |
| Staging | Yes (on merge to main) | Anonymised | Developers + QA |
| Production | No (manual approval) | Yes | DevOps + on-call |
