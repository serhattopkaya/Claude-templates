# Section 03: Deployment & Release

This section covers how software is versioned, released, and deployed to Azure and on-premises Docker environments using Azure DevOps pipelines.

## Documents

| Document | Purpose |
|---|---|
| [Release Process](./release-process.md) | Versioning, release gates, approval workflow |
| [Azure Deployment](./azure-deployment.md) | Azure Container Apps, ACR, zero-downtime deployments |
| [On-Prem Docker Deployment](./onprem-docker-deployment.md) | Docker Compose, private registry, rollback |
| [Azure DevOps Pipelines](./azure-devops-pipelines.md) | Pipeline structure, multi-stage YAML, variable groups |

## Deployment Targets

| Target | Platform | Trigger |
|---|---|---|
| Staging | Azure Container Apps | Auto — merge to `main` |
| Production (Cloud) | Azure Container Apps | Manual approval in Azure DevOps |
| Production (On-Prem) | Docker Compose | Manual approval in Azure DevOps |

## Deployment Philosophy

- **Every deployment is a pipeline run.** No manual `az` CLI or `docker` commands in production. **[POLICY]**
- **Infrastructure is version-controlled.** Bicep/Terraform for Azure; Docker Compose files in Git.
- **Images are immutable.** Tagged by Git SHA. Never overwrite an existing image tag. **[POLICY]**
- **Rollback is a forward action.** Deploy the previous known-good image tag.
