# Software Development Guidelines & Policies

> **Version:** 1.0.0 | **Last Reviewed:** 2026-03 | **Owner:** Engineering Leadership

This document set defines the mandatory policies and recommended guidelines for all software development activities at this organisation. It covers the full lifecycle from writing code to running services in production.

---

## Who This Applies To

All engineers, contractors, and technical leads working on company software systems. Compliance with sections marked **[POLICY]** is mandatory. Sections marked **[GUIDELINE]** are strongly recommended and require justification to deviate from.

---

## Technology Stack

| Layer | Technology |
|---|---|
| Frontend | Angular (TypeScript) |
| Backend | C# (.NET 8+) |
| Backend | Python 3.11+ |
| Containerisation | Docker |
| Cloud | Microsoft Azure |
| CI/CD | Azure DevOps |
| Source Control | Git (GitHub Flow) |

---

## Document Map

| # | Section | Key Documents |
|---|---|---|
| 01 | [Development Standards](./01-development-standards/README.md) | Coding conventions, branching, code review |
| 02 | [Testing Standards](./02-testing-standards/README.md) | Unit, integration, E2E testing |
| 03 | [Deployment & Release](./03-deployment-and-release/README.md) | Release process, Azure, on-prem Docker, pipelines |
| 04 | [Observability](./04-observability/README.md) | Logging, monitoring, alerting, tracing |
| 05 | [Security](./05-security/README.md) | Secure coding, secrets, containers, access control |
| 06 | [Environment Management](./06-environment-management/README.md) | Dev/Staging/Prod, config, promotion workflow |

### Quick Reference by Technology

| I am working on... | Read these documents |
|---|---|
| Angular frontend | [Angular Standards](./01-development-standards/coding-standards-angular.md), [E2E Testing](./02-testing-standards/e2e-testing.md) |
| C# (.NET) service | [C# Standards](./01-development-standards/coding-standards-csharp.md), [Unit Testing](./02-testing-standards/unit-testing.md) |
| Python service | [Python Standards](./01-development-standards/coding-standards-python.md), [Unit Testing](./02-testing-standards/unit-testing.md) |
| Deploying to Azure | [Azure Deployment](./03-deployment-and-release/azure-deployment.md), [Pipelines](./03-deployment-and-release/azure-devops-pipelines.md) |
| Deploying on-prem | [Docker On-Prem](./03-deployment-and-release/onprem-docker-deployment.md) |
| Setting up monitoring | [Monitoring & Alerting](./04-observability/monitoring-and-alerting.md), [Logging Standards](./04-observability/logging-standards.md) |
| Handling secrets | [Secrets Management](./05-security/secrets-management.md) |

---

## Policy vs. Guideline

- **[POLICY]** — Mandatory. Non-compliance requires written approval from Engineering Lead and must be tracked as technical debt.
- **[GUIDELINE]** — Strongly recommended best practice. Deviations should be documented in the relevant ADR (Architecture Decision Record).

---

## How to Propose Changes

1. Create a branch: `docs/short-description`
2. Make your changes to the relevant markdown file(s)
3. Open a Pull Request against `main`
4. Require at least one Engineering Lead approval
5. Changes take effect on merge

---

## Onboarding Checklist

New engineers should read the following on their first week:

- [ ] This README
- [ ] [Branching Strategy](./01-development-standards/branching-strategy.md)
- [ ] [Code Review Process](./01-development-standards/code-review-process.md)
- [ ] [Testing Strategy Overview](./02-testing-standards/testing-strategy-overview.md)
- [ ] [Secrets Management](./05-security/secrets-management.md)
- [ ] [Environment Definitions](./06-environment-management/environment-definitions.md)
- [ ] Your stack's coding standards (Angular / C# / Python)

---

## Glossary

| Term | Definition |
|---|---|
| Main | The primary Git branch; always in a deployable state |
| Feature branch | Short-lived branch for a single ticket or change |
| PR | Pull Request — the mechanism for merging code into main |
| CI | Continuous Integration — automated build and test on every push |
| CD | Continuous Delivery/Deployment — automated deployment pipeline |
| ACR | Azure Container Registry |
| AKS | Azure Kubernetes Service |
| App Insights | Azure Application Insights — cloud APM tool |
| SemVer | Semantic Versioning (MAJOR.MINOR.PATCH) |
| OWASP | Open Web Application Security Project |
| OTLP | OpenTelemetry Protocol |
| RED | Rate, Errors, Duration — standard service metrics |
| USE | Utilisation, Saturation, Errors — standard resource metrics |
