# Environment Definitions

> **[POLICY]** Environments are kept strictly separated. Code flows only forward through environments; never sideways or backwards.

---

## Local Development

**Purpose:** Individual developer workstations for writing and testing code.

| Attribute | Value |
|---|---|
| Managed by | Developer |
| Data | Synthetic/seeded test data only |
| PII | Prohibited |
| Deployment method | `docker compose up` or `dotnet run` / `ng serve` locally |
| Secrets | `.env` file (not committed) |

**Rules:**
- No production data on developer machines. **[POLICY]**
- Each developer runs their own local database (Testcontainers, Docker Compose, or local install).
- Local config uses `appsettings.Development.json` (C#), `.env` (Python), `environment.ts` (Angular).
- External service dependencies can be replaced with mocks (WireMock, responses, HttpClientTestingModule).

---

## Staging

**Purpose:** Pre-production environment. Mirrors production as closely as possible. Used for final validation before production release.

| Attribute | Value |
|---|---|
| Hosted on | Azure Container Apps (cloud) + Docker Compose (on-prem mirror) |
| Auto-deploy | Yes — every merge to `main` triggers auto-deploy |
| Data | Anonymised copy of production data, refreshed weekly |
| PII | Prohibited (data must be anonymised) |
| Access | Developers, QA, Engineering Lead |
| External integrations | Test/sandbox accounts (not production) |
| Monitoring | Azure App Insights + Grafana (same as production) |

**Rules:**
- Infrastructure config mirrors production (same resource sizes, same secrets structure). **[POLICY]**
- Staging uses the same Docker images as production — built once, deployed to both.
- Feature flags can differ from production.
- E2E tests run automatically after each Staging deployment.
- Staging is treated as a dress rehearsal for production; any issue here represents a production risk.

**Staging URL pattern:** `https://{service}.staging.example.com`

---

## Production

**Purpose:** Live environment serving real users.

| Attribute | Value |
|---|---|
| Hosted on | Azure Container Apps (cloud) + Docker Compose (on-prem) |
| Auto-deploy | No — requires manual approval in Azure DevOps |
| Data | Real production data |
| PII | Yes — data protection controls apply |
| Access | DevOps engineers, on-call engineers only |
| Change window | Any time (with approval), except major changes avoid peak hours |

**Rules:**
- **[POLICY]** No manual changes to production infrastructure. All changes via pipeline.
- **[POLICY]** No developer has direct database access in production without a formal change request.
- Deployments require release notes documenting what changed.
- Production database changes (migrations) must be backwards-compatible.
- Production incidents trigger a post-incident review.
- Debug logging is disabled in production. **[POLICY]**

**Production URL pattern:** `https://{service}.example.com`

---

## Environment Differences

| Configuration | Local | Staging | Production |
|---|---|---|---|
| Log level | DEBUG | INFO | INFO |
| Detailed error responses | Yes | No | No **[POLICY]** |
| Debug endpoints (Swagger UI) | Yes | Yes | No **[POLICY]** |
| External service integrations | Mocked/sandbox | Sandbox | Real |
| Feature flags | Developer-controlled | Team-controlled | Business-controlled |
| Performance | Not representative | Near-representative | Production |
| TLS | Optional (http://localhost) | Required | Required |

---

## Data Protection

**[POLICY]** Real customer data must never be used in Local or Staging environments.

To refresh Staging data from production:
1. Export production database snapshot
2. Run anonymisation script:
   - Replace all email addresses with `test-{uuid}@example.com`
   - Replace all names with generated fake data
   - Redact or hash all PII fields (phone numbers, addresses, payment data)
   - Retain business-relevant data (order amounts, timestamps, status codes)
3. Import anonymised snapshot to Staging

Document and test the anonymisation script as part of the data management runbook.
