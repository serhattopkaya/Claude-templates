# Promotion Workflow

> **[POLICY]** Code is promoted through environments exclusively via the CI/CD pipeline. No manual deployments.

---

## Promotion Flow

```
Developer Workstation
        │
        │ git push → PR opened
        ▼
    ┌─────────────────────────────┐
    │  CI Pipeline (PR check)      │
    │  • Build                     │
    │  • Lint                      │
    │  • Unit tests                │
    │  • Integration tests         │
    │  • Security scan             │
    └──────────────┬──────────────┘
                   │ All gates pass
                   │ PR approved & merged to main
                   ▼
    ┌─────────────────────────────┐
    │  CI Pipeline (main branch)   │
    │  • Build + test (same as PR) │
    │  • Docker image built        │
    │  • Image pushed to ACR       │
    └──────────────┬──────────────┘
                   │ Success
                   ▼
    ┌─────────────────────────────┐
    │  CD Pipeline — Staging       │
    │  • Deploy to Staging         │
    │  • Health check              │
    │  • Smoke tests (automated)   │
    │  • E2E tests (Cypress)       │
    └──────────────┬──────────────┘
                   │ All tests pass
                   │ Team validates if needed
                   ▼
    ┌─────────────────────────────┐
    │  Manual Approval Gate        │
    │  • Engineering Lead approves │
    │  • Release notes attached    │
    └──────────────┬──────────────┘
                   │ Approved
                   ▼
    ┌─────────────────────────────┐
    │  CD Pipeline — Production    │
    │  • Deploy to Production      │
    │  • Health check              │
    │  • Monitor for 30 min        │
    └─────────────────────────────┘
```

---

## Local → Staging

**Trigger:** Merge to `main`

**Process:**
1. Developer raises PR from feature branch → `main`
2. CI pipeline runs all checks (must pass)
3. PR reviewed and approved
4. PR squash-merged to `main`
5. CD pipeline automatically deploys to Staging
6. Automated smoke tests and E2E tests run
7. Deployment marked successful if all tests pass

**SLA:** Staging deployment within 15 minutes of merge to `main`.

**If Staging deploy fails:**
- CD pipeline marks the run failed
- Team is notified via Teams/email
- The broken commit must be fixed or reverted; a new merge triggers re-deployment

---

## Staging → Production

**Trigger:** Manual approval in Azure DevOps

**Process:**
1. After Staging is stable and validated, an Engineering Lead approves the production stage
2. The approver adds release notes in the approval comment (or links to a release document)
3. CD pipeline deploys the **same Docker image** that was running in Staging to Production
4. Health checks run post-deployment
5. Team monitors for 30 minutes via Azure App Insights / Grafana dashboards

**Rules:**
- **[POLICY]** The same image that was in Staging is deployed to Production. No rebuilds for production.
- **[POLICY]** Production approval must come from a designated approver (Engineering Lead or Release Manager).
- Approval timeout: 24 hours. If not approved, the pipeline expires and requires a new deployment.
- Deployments are preferably scheduled outside peak usage hours for large changes.

---

## Hotfix Path

For critical production issues (P1 incidents):

```
hotfix/<ticket-id>-description
        │
        │ PR to main (expedited review — target < 2 hours)
        ▼
     main
        │
        │ CI runs automatically
        ▼
    Staging (auto-deploy)
        │
        │ Manual validation (15 min)
        ▼
  Fast-track Approval
        │
        │ Expedited approval (from on-call lead)
        ▼
   Production
        │
        │ Tag release: v1.x.y+1
        ▼
  Post-incident review scheduled
```

The hotfix path bypasses normal scheduling but **does not bypass** CI gates or the approval gate. All automated checks still run. **[POLICY]**

---

## Rollback

If a production deployment causes issues:

**Immediate rollback (< 30 min since deploy):**
1. Engineering Lead or on-call engineer triggers a rollback
2. Redeploy the **previous image tag** through the pipeline (or via `az containerapp update` for Azure; `docker compose up` with previous tag for on-prem)
3. Confirm health checks pass
4. Notify the team of the rollback

**Planned rollback (after investigation):**
1. Identify the last known-good commit/image tag
2. Raise a `fix/` PR with the fix, or revert the problematic PR
3. Follow normal promotion workflow with expedited review

**[POLICY]** The 3 most recent deployed image tags are always retained in the registry to enable rollback.

---

## Database Migration Policy

Database schema changes require special care during promotion:

**Rule: migrations must be backwards-compatible.** The old application version must be able to run against the new schema, and the new version against the old schema. This enables zero-downtime deployments.

**Expand-Contract pattern:**

| Step | Action | Notes |
|---|---|---|
| 1 | Add new column as nullable | Old app ignores new column; new app writes to it |
| 2 | Deploy new application code | Both old and new can coexist |
| 3 | Backfill data in new column | Background job or migration |
| 4 | Make column non-nullable (separate migration) | Only after all rows populated |
| 5 | Remove old column (separate PR) | Only after old app no longer references it |

**[POLICY]** Destructive migrations (dropping columns/tables) require a separate deployment after confirming the application no longer references them.

---

## Deployment Record

**[POLICY]** Every production deployment is recorded with:
- Timestamp
- Image tag / commit SHA deployed
- Who approved
- Release notes link
- Outcome (success / rolled back)

This record is maintained in Azure DevOps deployment history and is used for:
- Audit and compliance
- Incident investigation
- Capacity planning
