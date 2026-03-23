# Azure DevOps Pipelines

> **[POLICY]** All CI/CD pipelines are defined as YAML in source control. No classic (GUI-only) pipelines for new projects.

---

## Pipeline-as-Code Principles

- All pipeline definitions live in the repository under `azure-pipelines/`
- Pipeline templates are shared across services from a central templates repository
- Secrets are stored in Azure DevOps Variable Groups — never in YAML files **[POLICY]**
- All pipeline changes go through PR review like application code

---

## Directory Structure

```
azure-pipelines/
├── ci.yml               # CI pipeline — runs on every PR and branch push
├── cd.yml               # CD pipeline — runs on merge to main
└── templates/           # Reusable pipeline step templates
    ├── build-dotnet.yml
    ├── build-angular.yml
    ├── build-python.yml
    ├── docker-build-push.yml
    └── deploy-container-app.yml
```

---

## CI Pipeline Structure

The CI pipeline runs on every push to any branch and every PR:

```yaml
# azure-pipelines/ci.yml
trigger:
  branches:
    include:
      - '*'
  paths:
    exclude:
      - 'docs/**'
      - '*.md'

pr:
  branches:
    include:
      - main

pool:
  vmImage: ubuntu-latest

variables:
  - group: ci-common-vars        # Non-secret CI variables
  - name: DOTNET_VERSION
    value: '8.x'
  - name: NODE_VERSION
    value: '20.x'

stages:
  - stage: Build
    displayName: Build & Test
    jobs:
      - job: BuildTest
        displayName: Build, Lint, Test
        steps:
          # .NET service
          - task: UseDotNet@2
            displayName: Install .NET SDK
            inputs:
              version: $(DOTNET_VERSION)
          - script: dotnet restore
            displayName: Restore packages
          - script: dotnet build --no-restore -c Release
            displayName: Build
          - script: |
              dotnet test --no-build -c Release \
                --collect:"XPlat Code Coverage" \
                --results-directory $(Agent.TempDirectory)/TestResults \
                -- DataCollectionRunSettings.DataCollectors.DataCollector.Configuration.Format=cobertura
            displayName: Run unit tests
          - task: PublishCodeCoverageResults@2
            displayName: Publish coverage
            inputs:
              summaryFileLocation: '$(Agent.TempDirectory)/TestResults/**/coverage.cobertura.xml'
              failIfCoverageEmpty: true
          - task: PublishTestResults@2
            condition: always()
            inputs:
              testResultsFormat: VSTest
              testResultsFiles: '$(Agent.TempDirectory)/TestResults/**/*.trx'

  - stage: SecurityScan
    displayName: Security Scan
    dependsOn: Build
    jobs:
      - job: DependencyCheck
        displayName: OWASP Dependency Check
        steps:
          - task: dependency-check-build-task@6
            inputs:
              projectName: '$(Build.Repository.Name)'
              scanPath: '$(Build.SourcesDirectory)'
              format: 'JUNIT'
              failOnCVSS: '7'   # Fail on High/Critical

      - job: SecretScan
        displayName: Secret Detection (gitleaks)
        steps:
          - script: |
              docker run --rm -v "$(Build.SourcesDirectory):/repo" \
                zricethezav/gitleaks:latest detect --source /repo --exit-code 1
            displayName: Scan for secrets

  - stage: DockerBuild
    displayName: Build Docker Image
    dependsOn:
      - Build
      - SecurityScan
    condition: succeeded()
    jobs:
      - job: Docker
        steps:
          - task: Docker@2
            displayName: Build image
            inputs:
              command: build
              dockerfile: Dockerfile
              buildContext: $(Build.SourcesDirectory)
              tags: |
                $(Build.SourceVersion)
                $(Build.BuildId)
          - task: Docker@2
            displayName: Push to ACR
            condition: eq(variables['Build.SourceBranch'], 'refs/heads/main')
            inputs:
              command: push
              containerRegistry: acr-service-connection
              repository: $(SERVICE_NAME)
              tags: |
                $(Build.SourceVersion)
```

---

## CD Pipeline Structure

The CD pipeline runs after a successful CI build on `main`:

```yaml
# azure-pipelines/cd.yml
trigger: none   # triggered by CI pipeline completion

resources:
  pipelines:
    - pipeline: ci
      source: '$(Build.Repository.Name)-CI'
      trigger:
        branches:
          include:
            - main

pool:
  vmImage: ubuntu-latest

variables:
  - group: cd-staging-vars
  - group: cd-prod-vars

stages:
  - stage: DeployStaging
    displayName: Deploy to Staging
    variables:
      - group: staging-secrets
    jobs:
      - deployment: StagingDeploy
        displayName: Deploy to Staging
        environment: staging          # Azure DevOps Environment for tracking
        strategy:
          runOnce:
            deploy:
              steps:
                - task: AzureCLI@2
                  displayName: Deploy to Azure Container Apps (Staging)
                  inputs:
                    azureSubscription: azure-staging-service-connection
                    scriptType: bash
                    scriptLocation: inlineScript
                    inlineScript: |
                      az containerapp update \
                        --name $(SERVICE_NAME) \
                        --resource-group $(RG_STAGING) \
                        --image $(ACR_LOGIN_SERVER)/$(SERVICE_NAME):$(resources.pipeline.ci.runID)
                - script: |
                    echo "Waiting for deployment..."
                    sleep 30
                    STATUS=$(curl -sf https://$(STAGING_HOST)/health/ready || echo "FAILED")
                    if [ "$STATUS" = "FAILED" ]; then exit 1; fi
                  displayName: Smoke test — health check

  - stage: DeployProduction
    displayName: Deploy to Production
    dependsOn: DeployStaging
    condition: succeeded()
    variables:
      - group: prod-secrets
    jobs:
      - deployment: ProdDeploy
        displayName: Deploy to Production
        environment: production        # ← Approval gate configured here in Azure DevOps UI
        strategy:
          runOnce:
            deploy:
              steps:
                - task: AzureCLI@2
                  displayName: Deploy to Azure Container Apps (Production)
                  inputs:
                    azureSubscription: azure-prod-service-connection
                    scriptType: bash
                    scriptLocation: inlineScript
                    inlineScript: |
                      az containerapp update \
                        --name $(SERVICE_NAME) \
                        --resource-group $(RG_PROD) \
                        --image $(ACR_LOGIN_SERVER)/$(SERVICE_NAME):$(resources.pipeline.ci.runID)
                - script: |
                    sleep 60
                    curl -sf https://$(PROD_HOST)/health/ready
                  displayName: Smoke test — health check
```

---

## Variable Groups

**[POLICY]** All secrets are stored in Azure DevOps Variable Groups (linked to Azure Key Vault where possible):

| Group name | Contents | Used by |
|---|---|---|
| `ci-common-vars` | Non-secret CI settings (image names, .NET version) | CI |
| `staging-secrets` | Staging DB URLs, API keys (marked secret) | CD Staging |
| `prod-secrets` | Production secrets (marked secret, Key Vault linked) | CD Prod |

```
Azure DevOps Library
└── Variable Groups
    ├── ci-common-vars
    │   ├── SERVICE_NAME = user-service
    │   └── ACR_LOGIN_SERVER = mycompany.azurecr.io
    ├── staging-secrets  (Key Vault linked)
    │   ├── DB_CONNECTION_STRING  ← from Key Vault
    │   └── APPINSIGHTS_KEY       ← from Key Vault
    └── prod-secrets  (Key Vault linked)
        ├── DB_CONNECTION_STRING  ← from Key Vault
        └── APPINSIGHTS_KEY       ← from Key Vault
```

---

## Approval Gates

**[POLICY]** Production deployments require manual approval:

1. In Azure DevOps, navigate to **Pipelines → Environments → production**
2. Add an **Approval** check
3. Configure required approvers (Engineering Lead or Release Manager)
4. Set timeout (e.g., 24 hours — pipeline fails if not approved)

Optional additional checks:
- **Branch control:** only deploy from `main`
- **Business hours gate:** restrict deployments to working hours (prevents after-hours prod deploys)

---

## Pipeline Notifications

Configure pipeline notifications in Azure DevOps:

- PR pipeline failure → notify PR author (Teams / email)
- CD Staging failure → notify team channel
- CD Production success/failure → notify release channel + on-call

---

## On-Premises Deployment via Pipeline

For on-prem Docker deployments, the pipeline SSH-es into the target server:

```yaml
- task: SSH@0
  displayName: Deploy to on-prem Docker host
  inputs:
    sshEndpoint: onprem-docker-service-connection
    runOptions: inline
    inline: |
      export IMAGE_TAG=$(resources.pipeline.ci.runID)
      cd /opt/myapp
      docker compose -f docker-compose.yml -f docker-compose.prod.yml pull
      docker compose -f docker-compose.yml -f docker-compose.prod.yml up -d --no-deps $(SERVICE_NAME)
      sleep 30
      curl -sf http://localhost:8080/health/ready
```
