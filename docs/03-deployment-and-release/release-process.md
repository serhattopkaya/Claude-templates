# Release Process

> **[POLICY]** All production releases must follow this process.

---

## Versioning — Semantic Versioning (SemVer)

All services and applications follow [Semantic Versioning 2.0.0](https://semver.org/):

```
MAJOR.MINOR.PATCH
  │      │     └── Backwards-compatible bug fixes
  │      └──────── New backwards-compatible features
  └─────────────── Breaking changes (incompatible API changes)
```

| Change type | Version bump | Example |
|---|---|---|
| Bug fix, security patch | PATCH | `1.2.3` → `1.2.4` |
| New feature, non-breaking | MINOR | `1.2.3` → `1.3.0` |
| Breaking API change | MAJOR | `1.2.3` → `2.0.0` |

---

## Release Tags

**[POLICY]** Releases are tagged on `main` using Git tags:

```bash
# Final release
git tag v1.3.0
git push origin v1.3.0

# Release candidate (for pre-production validation)
git tag v1.3.0-rc.1
git push origin v1.3.0-rc.1
```

Tags are created after the Staging deployment is validated, and before the Production deployment is approved.

---

## Docker Image Tagging

**[POLICY]** Docker images are tagged with the Git commit SHA:

```
{registry}/{service-name}:{git-sha}
```

Example: `myregistry.azurecr.io/user-service:a1b2c3d`

Additionally, stable release tags are applied:
- `myregistry.azurecr.io/user-service:v1.3.0` (SemVer tag)
- `myregistry.azurecr.io/user-service:latest` (only for development/staging; avoid in production)

**[POLICY]** Never overwrite an existing image tag. Each build produces a unique SHA-tagged image.

---

## Release Gates

A release must pass all gates before proceeding to the next stage:

```
Feature Branch ──► main (PR merged)
                     │
                     ▼
               ┌─────────────┐
               │  CI Pipeline │  Build + Test + Lint + Security Scan
               └──────┬──────┘
                      │ Pass
                      ▼
               ┌─────────────┐
               │   Staging   │  Auto-deploy + Smoke tests + E2E tests
               └──────┬──────┘
                      │ Pass
                      ▼
               ┌─────────────┐
               │  Prod Gate  │  Manual approval + Release notes
               └──────┬──────┘
                      │ Approved
                      ▼
               ┌─────────────┐
               │ Production  │  Deploy + Monitor
               └─────────────┘
```

### Gate Criteria

| Gate | Criteria | Failure action |
|---|---|---|
| Build | Compiles without error | Block pipeline |
| Tests | All unit + integration tests pass | Block pipeline |
| Coverage | ≥ 80% line coverage | Block pipeline |
| Lint | Zero lint errors | Block pipeline |
| Security scan | No high/critical vulnerabilities | Block pipeline |
| Staging smoke tests | Key health checks pass | Block promotion |
| Staging E2E | Tier 1 journeys pass | Block promotion |
| Prod approval | Engineering Lead + optionally QA sign-off | Block deployment |

---

## Release Notes

**[POLICY]** Every production release requires release notes. These are added to the Azure DevOps release before approval:

**Minimum content:**
- Version number and date
- Summary of changes (features, fixes, breaking changes)
- Link to merged PRs / tickets
- Known issues or caveats
- Rollback instructions

**Template:**
```markdown
## Release v1.3.0 — 2026-03-24

### What's changed
- feat(orders): add bulk order creation endpoint (ABC-234)
- fix(auth): fix token refresh race condition (ABC-456)
- chore: upgrade to .NET 8.0.3

### Breaking changes
None.

### Rollback
To roll back: redeploy image `myregistry.azurecr.io/user-service:v1.2.5`
```

---

## Hotfix Release Process

For critical production issues:

1. Branch from `main`: `hotfix/INC-789-description`
2. Apply minimal targeted fix
3. PR with `[HOTFIX]` prefix — expedited review (target 2 hours)
4. Merge to `main` → CI runs → auto-deploys to Staging
5. Staging validation (manual smoke test — 15 minutes)
6. **Fast-track approval** in Azure DevOps Production environment
7. Deploy to Production
8. Apply PATCH version tag: `v1.2.4`
9. Post-incident review scheduled within 5 business days

---

## Rollback Procedure

If a production deployment causes issues, roll back by redeploying the previous image:

```bash
# Azure Container Apps
az containerapp update \
  --name <app-name> \
  --resource-group <rg> \
  --image <registry>/<service>:<previous-git-sha>

# On-Prem Docker Compose
IMAGE_TAG=<previous-git-sha> docker compose up -d
```

**[POLICY]** If a production issue is detected within 30 minutes of deployment, initiate rollback immediately without waiting for root cause analysis. Investigate after the service is stable.
